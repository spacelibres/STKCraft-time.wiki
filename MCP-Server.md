# MCP server

`stkcraft-mcp` exposes the crate's conversions to an agent through the Model
Context Protocol. It is a small stdio server: newline-delimited JSON-RPC 2.0
on stdin/stdout, logs on stderr.

Build and run:

```sh
cargo build --release --features mcp --bin stkcraft-mcp
```

```sh
cargo install stkcraft-time --features mcp --bin stkcraft-mcp
```

## Client configuration

```json
{
  "mcpServers": {
    "stkcraft-time": {
      "command": "/absolute/path/to/stkcraft-mcp",
      "args": []
    }
  }
}
```

During development, `cargo run --release` works as well:

```json
{
  "mcpServers": {
    "stkcraft-time": {
      "command": "cargo",
      "args": [
        "run", "--release", "--features", "mcp",
        "--bin", "stkcraft-mcp",
        "--manifest-path", "/absolute/path/to/STKCraft-time/Cargo.toml"
      ]
    }
  }
}
```

## Tools

| Tool | Arguments | Returns |
|---|---|---|
| `lsk_info` | optional `lsk_path` | coverage, entries, source, policy |
| `delta_at` | `year`, `month`, `day`, optional `lsk_path` | `TAI - UTC` for that UTC date |
| `utc_to_tai` | UTC fields, optional `calendar`, `lsk_path` | UTC and TAI |
| `tai_to_utc` | `tai_seconds` or `sec`+`nanos`, `calendar`, `lsk_path` | TAI and UTC |
| `utc_to_et` | UTC fields, `calendar`, `lsk_path` | UTC and ET |
| `et_to_utc` | `et`, `calendar`, `lsk_path` | ET and UTC |
| `tai_to_tt` | TAI, `lsk_path` | TT seconds past J2000 TT |
| `tai_to_gps` | TAI | GPS seconds past the GPS epoch |
| `gps_to_tai` | `gps_seconds` | TAI |
| `utc_to_ut1` | UTC, `eop_path`, optional `eop_series`, `observed_only` | UT1 seconds |
| `ut1_to_utc` | `ut1_seconds`, `eop_path`, ... | UTC |
| `sclk_to_et` | `sclk_path`, `spacecraft_id`, `ticks` or `clock_string`, optional `lsk_path` | ticks, optional fields, ET, TAI |
| `et_to_sclk` | `sclk_path`, `spacecraft_id`, `et` | ticks, optional fields and clock string |
| `format_utc` | UTC fields, `kind`, `precision`, `pattern`, `calendar`, `lsk_path` | formatted string |
| `etcal` | `et`, `precision` | SPICE calendar string |

Notes:

- `precision` is limited to `0..=9`; a larger value is rejected in the schema
  and in the execution layer.
- Where a tool accepts `lsk_path` (the table says so), omitting it uses the
  bundled `naif0012.tls`. GPS tools and `etcal` take no kernel.
- `tai_seconds` may be replaced by `sec` + `nanos`.
- `sclk_to_et` and `et_to_sclk` accept continuous ticks. `fields` and
  `clock_string` are `null` when the tick value is not integral.
- `format_utc` uses the leap-second table for rounding: `23:59:59.9999` with
  `precision: 3` returns `23:59:60.000` on a leap-second day. Only the final
  minute is affected.

## Example: `utc_to_et`

Request:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{
  "name":"utc_to_et",
  "arguments":{"year":2016,"month":12,"day":31,"hour":23,"minute":59,"second":60.5}
}}
```

Response (content is a JSON string inside `text`):

```json
{
  "et": 536500868.6839298,
  "utc": {
    "year": 2016, "month": 12, "day": 31,
    "hour": 23, "minute": 59, "second": 60.5,
    "iso8601": "2016-12-31T23:59:60.500000000Z"
  }
}
```

## Protocol behaviour

| Aspect | Behaviour |
|---|---|
| Protocol version | always advertises `2024-11-05` |
| Invalid request | JSON-RPC error `-32600` (including a missing `method`) |
| Unknown method | JSON-RPC error |
| Tool failure | result with `isError: true` and the error text |
| Message size | limited to 1 MiB |
| Panics | isolated per request with `catch_unwind`; the server stays up |
| Transport | newline-delimited messages, one per line |

The transport is deliberately minimal so it works behind any client that can
spawn a process.

## Security notes

- The server reads local paths supplied by the client. Treat `lsk_path`,
  `sclk_path` and `eop_path` as you would any other file argument.
- It performs no network I/O and opens no sockets.
- It writes protocol messages to stdout only; anything else goes to stderr.

## Full documentation

The repository guide is
[`docs/MCP.md`](https://github.com/spacelibres/STKCraft-time/blob/main/docs/MCP.md),
including complete schema listings and additional worked examples.
