# blood-http-range

Select the bytes to send for an HTTP GET and check a partial download before appending it. The `httprange` package targets Blood 0.0.27 and needs no capabilities or external packages.

[Get started](docs/pages/start.md) · [Guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](examples/)

## Verify the package

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a native C compiler supported by Blood. Run these commands from the library root.

```sh
blood check --frozen --offline
blood lint
blood test --engine native --frozen --offline
```

## Install in an application

Use a Git checkout of the library. If you extracted a source archive, first create a Git repository in that directory.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-http-range 0.1.0"
```

From the application root, point `lib` at the checkout. Use an absolute path without spaces.

```sh
lib=/absolute/path/to/blood-http-range
blood pkg add "file://$lib" --name=httprange --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared project, replace the file URL with a Git URL available to all contributors and CI runners. The remote must contain the pinned commit. Commit `package.blood` and `package.lock` together.

## Serve a byte range

Save this test as `select_tests.blood` in the source directory of a package named `examples`. Adjust the namespace for another package. Run `blood test --engine native --frozen`.

```blood
namespace examples

test "serve the first five bytes" {
    let data: [u8] = "hello world"
    let plan = httprange.select("bytes=0-4", data.len())?
    assert plan.status == 206u16
    assert plan.content_range()? == .Some("bytes 0-4/11")
    let part = plan.ranges[0]
    assert std.bytes.eq(data[part.start..part.end], "hello")
}
```

Pass a single Range field value to `select`. Pass an empty string for a missing field. Use the byte size of the exact representation you will serve. Check the returned status before accessing the ranges.

| Status | What to send |
| --- | --- |
| 200 | Send the complete representation without Content-Range. The request may omit Range, use an unsupported unit, contain invalid syntax, or fail If-Range. |
| 206 | Send the selected bytes. For one span, use `plan.content_range()?`. For multiple spans, construct a `multipart/byteranges` body and set Content-Range on each part. |
| 416 | No requested range selects a byte. Send `plan.content_range()?` to report the complete size. |

Wire endpoints are inclusive. Each `Span` uses a half-open interval from `start` through `end - 1` for direct slicing. Only 206 has spans. A valid range covering the entire representation still selects 206.

## Combine requested intervals

Selection drops unsatisfiable members, sorts by starting position, and merges overlapping or adjacent intervals. This avoids sending duplicate bytes. The caller writes the response, including multipart boundaries and part headers.

```blood
namespace examples

test "merge overlaps and find the last two bytes" {
    let plan = httprange.select("bytes=-2, 2-5, 0-3, 40-", 12)?
    assert plan.status == 206u16
    assert plan.ranges.len() == 2u64
    assert plan.content_range()? == .None
    assert plan.ranges[0].content_range(plan.size)? == "bytes 0-5/12"
    assert plan.ranges[1].content_range(plan.size)? == "bytes 10-11/12"
}
```

For validation without a known size, `parse_range` preserves order and duplicates. It returns `Spec.Closed(first, last)`, `Spec.Open(first)`, or `Spec.Suffix(count)`. Use `spec.resolve(size)?` to resolve a member or `format_range(specs)?` to serialize the list.

Each field accepts at most 16,384 bytes. The default limit of 16 members applies before merging and can be set from 1 through 128. Control bytes other than horizontal tab and exceeded limits return errors. Empty members and inverted bounds invalidate the range set.

Strict parsing rejects integers beyond `u64`. Selection compares long decimal bounds before clamping them to the resource. An oversized first byte selects nothing, an oversized last byte reaches the end, and an oversized suffix covers every available byte.

## Check ETag conditions first

Call `check_etags` for a GET of an existing representation. Pass the current ETag, If-Match, and If-None-Match in that order. Use `.None` for absent values. The function evaluates If-Match with strong comparison before If-None-Match with weak comparison. The wildcard matches the existing resource even when it has no tag.

Respond with 412 for `.PreconditionFailed` or 304 for `.NotModified`. Continue to range selection only for `.Proceed`. Handle date preconditions separately.

```blood
namespace examples

test "send a full response for a stale download" {
    let current = "\"release-2\""
    let state = httprange.check_etags(.Some(current.clone()), .None, .Some("\"release-1\""))?
    assert state == .Proceed
    let plan = httprange.select("bytes=4-", 10, httprange.Options {
        etag: .Some(current),
        if_range: .Some("\"release-1\""),
    })?
    assert plan.status == 200u16
    assert plan.content_range()? == .None
}
```

If-Range requires an exact strong ETag match. A missing current validator, weak tag, malformed tag, or HTTP date in If-Range selects 200. This follows the conservative approach of [Blood’s HTTP server](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/server/static.blood), which supports a single range. A timestamp alone cannot establish that the representation stayed unchanged within a second.

## Resume a download

Save the original strong ETag with the identity-encoded bytes. Use the actual local byte count as `offset`. For the same resource and representation, send `saved.range()?` as Range, `saved.etag` as If-Range, and `identity` as Accept-Encoding.

```blood
namespace examples

test "validate a partial response before appending" {
    let saved = httprange.Resume { offset: 4, etag: "\"release-2\"", size: .Some(10) }
    assert saved.range()? == "bytes=4-"
    let response = httprange.Response {
        status: 206,
        etag: .Some("\"release-2\""),
        content_range: .Some("bytes 4-9/10"),
        content_length: .Some(6),
        body_len: 6,
    }
    assert saved.check(response)? == .Append(10)
}
```

Check the fully received response before writing. Reject duplicate fields and supply the actual body length, Content-Range, ETag, Content-Encoding, any declared Content-Length, and whether the response is multipart. The [client example](examples/client_tests.blood) shows how to extract these values.

| Action | What to do |
| --- | --- |
| `.Append(next)` | Append the validated 206 body at the original offset. The new byte count is `next`. Request another range if bytes remain. |
| `.Replace` | A 200 contains a complete representation. Replace the local copy and update its metadata. |
| `.Complete` | A 416 with the same strong ETag confirms that the local length equals the complete size. Discard any error body. |

On an error, keep the original data unchanged. The helper rejects an append if the tag changed, the total is unknown, the offset or length disagrees, or the body is multipart or compressed. It checks response metadata and assumes the saved prefix is intact and belongs to this resource.

## Run all examples

Run `bash scripts/check-examples.sh` from the library root. It tests a fresh consumer and then runs all five examples with Blood’s official HTTP package. Fetching the official dependencies requires access to the Blood repository. The client example uses a stub.

## Build the documentation

Use Node.js 24, npm, and Info-ZIP. From the repository root, run these commands and open [the local site](http://127.0.0.1:4182).

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

## License

[MIT](LICENSE) © 2026 mstuart.
