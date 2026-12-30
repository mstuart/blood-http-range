# Get started

Handle HTTP byte ranges, conditional downloads and safe resume decisions in Blood.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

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

| Status | What to send                                                                                                                                                        |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 200    | Send the complete representation without Content-Range. The request may omit Range, use an unsupported unit, contain invalid syntax, or fail If-Range.              |
| 206    | Send the selected bytes. For one span, use `plan.content_range()?`. For multiple spans, construct a `multipart/byteranges` body and set Content-Range on each part. |
| 416    | No requested range selects a byte. Send `plan.content_range()?` to report the complete size.                                                                        |

Wire endpoints are inclusive. Each `Span` uses a half-open interval from `start` through `end - 1` for direct slicing. Only 206 has spans. A valid range covering the entire representation still selects 206.

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
