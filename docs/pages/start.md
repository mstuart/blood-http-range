# Get started

Select the first five bytes of a response and format its `Content-Range`. The test uses an in-memory byte slice, so you can inspect the result without running a server.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. Git needs access to GitHub for the first install. The `httprange` package has no dependencies and requests no capabilities.

For a new project, run these commands in a directory outside any existing Blood workspace.

```sh
blood new examples --lib
cd examples
git init -q
```

From the directory containing `package.blood`, add the pinned revision. Commit the updated manifest and `package.lock` together.

```sh
blood pkg add https://github.com/mstuart/blood-http-range.git --name=httprange --rev=7f11464918b1f3b44555e43d113ee6f883fc6b3b
blood check --frozen
```

## Serve a byte range

Save this example as `select_tests.blood` next to `lib.blood`. For an existing project, use its source directory and change `namespace examples` to match the package name.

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

Run the tests from the project root.

```sh
blood test --engine native --frozen
```

The test checks status 206 and `bytes 0-4/11`. The final offset on the wire is 4. The slice ends at 5 because Blood excludes the upper bound.

## Choose a response

Pass one `Range` value to `select`, or `""` for a missing field. Use the byte length of the exact representation you plan to send. Check the status before indexing `ranges`.

| Status | Response                                                                                                                                                             |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `200`  | Send the entire representation without `Content-Range`. This includes a missing or malformed range, an unsupported unit, or an unmet `If-Range` condition.           |
| `206`  | Send the selected bytes. For one span, use `plan.content_range()?`. For multiple spans, write a `multipart/byteranges` response with a `Content-Range` on each part. |
| `416`  | No requested range selects a byte. Use `plan.content_range()?` to report the size, such as `bytes */10`.                                                             |

See [range selection](guide.md#combine-requested-intervals) for multiple spans and the [API reference](api.md) for limits and errors.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-http-range/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=7` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Verify your checkout

To run the library and client tests, extract the source archive and open its root directory.

<!-- download -->

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the selection test in a fresh application, then tests all examples with Blood's [official HTTP package](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/package.blood). Allow Git access to fetch it. The client uses a stub.
