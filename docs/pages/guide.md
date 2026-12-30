# Range guide

On the server, [check preconditions](#check-etag-conditions-first) before selecting bytes. On the client, [verify the response](#resume-a-download) before updating your file. Run the examples in the [starter project](start.md) or use `bash scripts/check-examples.sh` from the library root to include the HTTP client stub.

## Distinguish invalid syntax from a miss

A reversed pair of offsets makes the whole field invalid. The server can ignore it and send a full response. A range starting at the exact length of a file is valid but selects no bytes.

```blood
namespace examples

test "distinguish a malformed range from a miss" {
    let malformed = httprange.select("bytes=9-5", 10)?
    assert malformed.status == 200u16
    assert malformed.content_range()? == .None
    let miss = httprange.select("bytes=10-", 10)?
    assert miss.status == 416u16
    assert miss.content_range()? == .Some("bytes */10")
}
```

This assumes the request passes `If-Range`. A stale validator selects the full response even if the requested offset exceeds the current size.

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

Check the fully received response before writing. Reject duplicate fields and supply the actual body length, Content-Range, ETag, Content-Encoding, any declared Content-Length, and whether the response is multipart. The [client example](#reject-signed-malformed-and-overflowing-lengths-before-resuming) shows how to extract these values.

| Action          | What to do                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `.Append(next)` | Append the validated 206 body at the original offset. The new byte count is `next`. Request another range if bytes remain. |
| `.Replace`      | A 200 contains a complete representation. Replace the local copy and update its metadata.                                  |
| `.Complete`     | A 416 with the same strong ETag confirms that the local length equals the complete size. Discard any error body.           |

On an error, keep the original data unchanged. The helper rejects an append if the tag changed, the total is unknown, the offset or length disagrees, or the body is multipart or compressed. It checks response metadata and assumes the saved prefix is intact and belongs to this resource.

## Reject signed malformed and overflowing lengths before resuming

Use `bash scripts/check-examples.sh` from the library root for this example. The script includes Blood's `http` package and sets up its capability grants.

The stub returns six bytes starting at offset four. The client checks raw entries for duplicate fields and invalid UTF-8. It accepts only ASCII digits in `Content-Length` because `parse_u64` alone accepts a leading plus sign. Set `body_len` from the received bytes even when the header is present.

```blood
namespace examples

priv fn single(fields: http.ClientHeaders, name: str) -> Option<str> fails { httprange.Error } {
    let result: Option<str> = .None
    for field in fields.entries() {
        if !field.name.eq_ignore_ascii_case(name) { continue }
        if result is .Some(_) { fail .InvalidResponse }
        if field.value.len() > httprange.MAX_FIELD_BYTES { fail .FieldTooLong }
        let value = try { std.text.from_utf8_slice(field.value.view_of())? } catch { _ => fail .InvalidResponse }
        result = .Some(value)
    }
    result
}

// HTTP Content-Length is one or more decimal digits. The numeric parser
// also accepts a leading plus sign, so check the field grammar first.
priv fn content_length(value: str) -> u64 fails { httprange.Error } {
    if value.is_empty() { fail .InvalidResponse }
    let raw: [u8] = value
    for b in raw {
        if !std.text.is_ascii_digit(b) { fail .InvalidResponse }
    }
    try { std.text.parse_u64(value)? } catch { _ => fail .Overflow }
}

test "reject signed malformed and overflowing lengths before resuming" {
    assert content_length("006")? == 6
    assert content_length("18446744073709551615")? == std.u64.MAX
    for bad in ["", "+6", "-6", "6, 6", "6.0", "6\r", "６"] {
        assert (try content_length(bad)) is .Err(.InvalidResponse)
    }
    assert (try content_length("18446744073709551616")) is .Err(.Overflow)
}

test "check a resumed download through the Blood HTTP client" {
    provide { http.Client.Stub(http.ClientStubConfig.empty()) } {
        let saved = httprange.Resume { offset: 4, etag: "\"v2\"", size: .Some(10) }
        let fields = http.ClientHeaders.new()
        fields.set("Content-Range", "bytes 4-9/10")?
        fields.set("ETag", "\"v2\"")?
        fields.set("Content-Length", "6")?
        http.ClientStubCtrl.add_route(http.StubRoute.ok(
            .Get, .Target { target: "/file" }, 206u16,
            move fields, std.bytes.of_str("456789"),
        ))
        let req = http.ClientRequest.get("https://files.test/file")
            .with_header("Range", saved.range()?)?
            .with_header("If-Range", saved.etag)?
            .with_header("Accept-Encoding", "identity")?
        let res = http.Client.execute(req)?
        let content_type = single(res.headers, "Content-Type")? ?? ""
        let length: Option<u64> = .None
        if single(res.headers, "Content-Length")? is .Some(value) {
            length = .Some(content_length(value)?)
        }
        let response = httprange.Response {
            status: res.status,
            etag: single(res.headers, "ETag")?,
            content_range: single(res.headers, "Content-Range")?,
            content_length: length,
            content_encoding: single(res.headers, "Content-Encoding")?,
            multipart: std.text.ascii_lower_str(std.text.trim(content_type)).starts_with("multipart/"),
            body_len: res.body.len(),
        }
        assert saved.check(response)? == .Append(10)
    }
}
```

The expected result is `.Append(10)`. If the server sends compressed bytes despite `Accept-Encoding: identity`, `Resume.check` fails with `.UnexpectedEncoding`. Keep the original file and check the [response errors](api.md#error) before retrying.
