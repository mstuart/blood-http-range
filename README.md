# blood-http-range

[![Blood checks](https://github.com/mstuart/blood-http-range/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-http-range/actions/workflows/check.yml)

Choose which bytes to send for an HTTP GET in Blood, or check a partial download before appending it to a file. Here, a request for bytes 0 through 4 selects `hello` and produces the `Content-Range` for a 206 response.

[Install](#install-in-an-application) · [Get started](docs/pages/start.md) · [Range guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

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

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. Run these commands from your application root. The `httprange` package has no dependencies and requests no capabilities.

```sh
blood pkg add https://github.com/mstuart/blood-http-range.git --name=httprange --rev=7f11464918b1f3b44555e43d113ee6f883fc6b3b
blood check --frozen
```

Save [`select_tests.blood`](examples/select_tests.blood) in your package's source directory. Change `namespace examples` to match your package name, then run `blood test --engine native --frozen`. Commit `package.blood` and `package.lock` together.

## Serve a byte range

First [check the ETag conditions](examples/conditional_tests.blood) for an existing representation. Return 412 for `.PreconditionFailed` or 304 for `.NotModified`. On `.Proceed`, pass a single `Range` value and the exact byte size to `select`. Use `""` for a missing field.

| Status | Response |
| --- | --- |
| `200` | Send the entire representation without `Content-Range`. This includes a missing or malformed range, an unsupported unit, or an unmet `If-Range` condition. |
| `206` | Send the selected bytes. For one span, use `plan.content_range()?`. For multiple spans, write a `multipart/byteranges` response with a `Content-Range` on each part. |
| `416` | No requested range selects a byte. Use `plan.content_range()?` to report the size, such as `bytes */10`. |

HTTP includes both endpoints. A `Span` excludes `end` so you can slice directly. Only 206 has spans. Selection sorts them, drops misses, and [merges overlaps and adjacent ranges](examples/multiple_tests.blood). Your server writes the response.

## Diagnose a range request

A [malformed range](examples/status_tests.blood) such as `bytes=9-5` selects 200. A valid `bytes=10-` on a 10-byte resource selects 416. Use `parse_range` when you need a syntax error instead of the full-response fallback.

Fields can be up to 16,384 bytes. The default limit of 16 members applies before merging. Excess members and invalid controls produce [errors](docs/pages/api.md#error). `If-Range` needs a matching strong ETag. A date or weak tag selects the full response.

## Resume a download

Store a strong ETag alongside the original bytes. Send `Range`, `If-Range`, and `Accept-Encoding: identity` for the same resource. Supply the received metadata and actual byte count to [`Resume.check`](examples/resume_tests.blood) before writing anything.

- `.Append(next)` permits appending a validated 206 body at the saved offset. Request more data from `next` if needed.
- `.Replace` means a complete 200 response replaces the file and its metadata.
- `.Complete` means a 416 confirmed the saved length and ETag. Keep the file and discard any error body.

On failure, preserve the local copy. The helper checks metadata and assumes the saved bytes are intact. See the [client example](examples/client_tests.blood) for duplicate fields, length checks, and encoding.

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=7` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify the package

Run these checks from the library root.

```sh
blood check --frozen --offline
blood lint --frozen
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the selection test in a fresh application, then tests all examples with Blood's [official HTTP package](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/package.blood). Allow Git access to fetch it. The client uses a stub. Blood describes its TLS and cryptography as early pre-alpha and unaudited. Keep them out of production.

## Build the documentation

Use Node.js 24 or later, npm, and Info-ZIP's `zip` command. From the repository root, run these commands and open `http://127.0.0.1:4182`.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

If you have Chromium installed, set `CHROMIUM_PATH` to its executable and skip the browser installation. `npm run check` runs Ultracite with Biome. `npm run build` writes the static site and source archive to `docs/dist/`.

## License

[MIT](LICENSE) © 2026 mstuart.
