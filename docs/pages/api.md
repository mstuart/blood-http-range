# API reference

Use the `httprange` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

A field can contain up to 16,384 bytes. Set `max_ranges` from 1 to 128. The default is 16 members before sorting or merging. Positions use `u64`. The server handles only strong ETags for If-Range. A date falls back to the whole representation.

## Functions and methods

### ContentRange.span

Get a half-open slice or `.None` for an unsatisfied range. An inclusive last byte of `u64.MAX` fails with `Overflow` because its exclusive end cannot fit.

```text
pub fn ContentRange.span(range: ContentRange) -> Option<Span> fails { Error }
```

### EntityTag.format

Quote a strong or weak opaque tag, preserving literal backslashes. The prefix and quotes count toward the field limit. Invalid tag bytes fail validation.

```text
pub fn EntityTag.format(tag: EntityTag) -> str fails { Error }
```

### Selection.selected_bytes

Count representation bytes after merging overlaps. A 200 selects the whole file and a 416 selects zero. Multipart boundaries and error bodies are excluded, so do not use this as multipart Content-Length. Both selection methods validate the plan and enforce the 128-part cap.

```text
pub fn Selection.selected_bytes(selection: Selection) -> u64 fails { Error }
```

### Span.spec

Turn a nonempty slice into inclusive request bounds. Empty and reversed spans fail with `InvalidRange`.

```text
pub fn Span.spec(span: Span) -> Spec fails { Error }
```

### ContentRange.format

Format a single Content-Range and reject impossible endpoint combinations.

```text
pub fn ContentRange.format(range: ContentRange) -> str fails { Error }
```

### Resume.check

Check a response to the open-ended range request. Accept partial data only with a matching strong validator and exact, known byte boundaries. A 200 with the same strong tag must cover the saved prefix even if the total was unknown. A 416 can confirm completion only when the total equals the local length.

```text
pub fn Resume.check(resume: Resume, response: Response) -> Action fails { Error }
```

### Resume.range

Return `bytes=<offset>-`. Send `resume.etag` as `If-Range` and request identity encoding. This method validates the saved prefix metadata without accessing the file or network.

```text
pub fn Resume.range(resume: Resume) -> str fails { Error }
```

### Selection.content_range

Get the top-level Content-Range. For multipart 206, use each span's content_range(size) on its part and omit this field at the top level.

```text
pub fn Selection.content_range(selection: Selection) -> Option<str> fails { Error }
```

### Span.content_range

Format a single part's Content-Range, including both endpoints.

```text
pub fn Span.content_range(span: Span, size: u64) -> str fails { Error }
```

### Span.len

Return zero for an empty or reversed span built by hand.

```text
pub fn Span.len(span: Span) -> u64
```

### Spec.resolve

Resolve one specification against `size`. `.None` means it selects no bytes.

```text
pub fn Spec.resolve(spec: Spec, size: u64) -> Option<Span> fails { Error }
```

### check_etags

Evaluate ETag conditions for a GET of an existing representation, even if the server has no tag for it. If-Match uses strong comparison, then If-None-Match uses weak comparison. The wildcard matches the resource.

```text
pub fn check_etags(
    etag: Option<str>, if_match: Option<str> = .None, if_none_match: Option<str> = .None,
) -> Precondition fails { Error }
```

### format_range

Format a list of byte specifications in order, preserving duplicates.

```text
pub fn format_range(specs: [Spec], max_ranges: u64 = 16) -> str fails { Error }
```

### if_range_matches

Strong comparison only. Dates, malformed tags and weak tags never match.

```text
pub fn if_range_matches(value: str, etag: str) -> bool
```

### parse_content_range

Decode a Content-Range in bytes. Positions and lengths must fit u64.

```text
pub fn parse_content_range(value: str) -> ContentRange fails { Error }
```

### parse_etag

Parse exactly one entity tag, permitting outer spaces and horizontal tabs.

```text
pub fn parse_etag(value: str) -> EntityTag fails { Error }
```

### parse_range

Parse one bytes= field without a known resource size. Strictly require nonempty members and u64 endpoints. Preserve input order and duplicates.

```text
pub fn parse_range(value: str, max_ranges: u64 = 16) -> Vec<Spec> fails { Error }
```

### select

Select a response for an existing representation after other preconditions. Pass `""` for an absent `Range`. Malformed syntax, unknown units, or an unmet `If-Range` condition select 200. A valid set with no matching bytes selects 416. Otherwise the result is 206 with sorted, merged spans.

Unlike `parse_range`, `select` can compare endpoints above `u64` before limiting them to the representation. It checks the length and controls of supplied `Options` fields even for a full response.

```text
pub fn select(value: str, size: u64, options: Options = Options {}) -> Selection fails { Error }
```

## Types and errors

### Action

Replace the entire local copy, append at the requested offset and use the returned next offset, or keep the existing complete copy.

```text
pub enum Action {
    Replace,
    Append(u64),
    Complete,
}
```

### ContentRange

A satisfied range includes both endpoints. None means the complete length is unknown. An unsatisfied range always reports a known length.

```text
pub enum ContentRange {
    Bytes(u64, u64, Option<u64>),
    Unsatisfied(u64),
}
```

### EntityTag

A parsed ETag. The opaque portion excludes the double quotes. Backslashes inside a tag are ordinary bytes, never escape characters.

```text
pub struct EntityTag {
    pub weak: bool = false,
    pub opaque: str,
}
```

### Error

Errors omit field values, which can include sensitive validators. Keep the original file unchanged when a resume check fails.

| Failure                                       | What to check                                                                                              |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `FieldTooLong`, `InvalidControl`              | Check the field size. Reject DEL and ASCII controls other than horizontal tab.                             |
| `InvalidLimit`, `TooManyRanges`               | Check `max_ranges` and count the requested members before merging.                                         |
| `UnsupportedUnit`, `InvalidRange`, `Overflow` | Use the `bytes` unit, ordered endpoints, and integers that fit `u64` for strict parsing.                   |
| `InvalidTag`, `ValidatorMismatch`             | Check ETag syntax. A 206 or 416 must carry the same strong ETag as the saved prefix.                       |
| `InvalidResponse`                             | Check the status and `Content-Range` form. Resume requires a single part and a known total for 206 or 416. |
| `OffsetMismatch`, `LengthMismatch`            | Compare the saved offset, complete size, selected span, and actual and declared body lengths.              |
| `UnexpectedEncoding`                          | Request identity encoding and verify the returned `Content-Encoding`.                                      |

```text
pub enum Error {
    FieldTooLong,
    InvalidControl,
    InvalidLimit,
    TooManyRanges,
    UnsupportedUnit,
    InvalidRange,
    Overflow,
    InvalidTag,
    InvalidResponse,
    ValidatorMismatch,
    OffsetMismatch,
    LengthMismatch,
    UnexpectedEncoding,
}
```

### Options

Supply a single If-Range value and the current representation's ETag. The range count limit applies before selection, sorting or merging.

```text
pub struct Options {
    pub if_range: Option<str> = .None,
    pub etag: Option<str> = .None,
    pub max_ranges: u64 = 16,
}
```

### Precondition

GET preconditions to evaluate before considering Range or If-Range.

```text
pub enum Precondition {
    Proceed,
    NotModified,
    PreconditionFailed,
}
```

### Response

Metadata for one fully received response. Supply single field values after checking for duplicates. `body_len` counts actual bytes received. Set `multipart` from the response media type. The default `false` assumes a single part.

```text
pub struct Response {
    pub status: u16,
    pub body_len: u64,
    pub content_range: Option<str> = .None,
    pub etag: Option<str> = .None,
    pub content_length: Option<u64> = .None,
    pub content_encoding: Option<str> = .None,
    pub multipart: bool = false,
}
```

### Resume

A local prefix of an identity-encoded representation. Keep the original strong ETag alongside the bytes. Offset is the exact local byte count.

```text
pub struct Resume {
    pub offset: u64,
    pub etag: str,
    pub size: Option<u64> = .None,
}
```

### Selection

A plan for a GET. Only 206 has ranges. A 200 sends the full representation. A 416 contains no selected bytes and reports the complete length.

```text
pub struct Selection {
    pub status: u16,
    pub size: u64,
    pub ranges: Vec<Span> = [],
}
```

### Span

Half-open range for slicing, with end excluded.

```text
pub struct Span {
    pub start: u64,
    pub end: u64,
}
```

### Spec

Requested endpoints are inclusive. Open(n) goes from n to the end. Suffix(n) requests the final n bytes of the representation.

```text
pub enum Spec {
    Closed(u64, u64),
    Open(u64),
    Suffix(u64),
}
```

## Constants

### MAX_FIELD_BYTES

```text
pub const MAX_FIELD_BYTES: u64 = 16384
```

### MAX_RANGES

```text
pub const MAX_RANGES: u64 = 128
```
