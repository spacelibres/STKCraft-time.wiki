<p align="center">
  <img src="https://raw.githubusercontent.com/spacelibres/STKCraft_web/main/public/brand/albatross.svg" alt="STKCraft — Albatross" width="160">
</p>

<p align="center">
  <a href="https://crates.io/crates/stkcraft-time"><img src="https://img.shields.io/crates/v/stkcraft-time.svg" alt="crates.io version"></a>
  <a href="https://docs.rs/stkcraft-time"><img src="https://docs.rs/stkcraft-time/badge.svg" alt="docs.rs"></a>
  <a href="https://crates.io/crates/stkcraft-time"><img src="https://img.shields.io/crates/d/stkcraft-time.svg" alt="crates.io downloads"></a>
  <a href="https://github.com/spacelibres/STKCraft-time/releases"><img src="https://img.shields.io/github/v/release/spacelibres/STKCraft-time" alt="GitHub release"></a>
  <a href="https://github.com/spacelibres/STKCraft-time/actions/workflows/ci.yml"><img src="https://github.com/spacelibres/STKCraft-time/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/spacelibres/STKCraft-time/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/MSRV-1.75-blue.svg" alt="MSRV 1.75">
  <img src="https://img.shields.io/badge/no__std-supported-green.svg" alt="no_std supported">
</p>

# STKCraft-time

**Crate:** <https://crates.io/crates/stkcraft-time>
**API reference:** <https://docs.rs/stkcraft-time>
**Source:** <https://github.com/spacelibres/STKCraft-time>
**Releases:** <https://github.com/spacelibres/STKCraft-time/releases>

`stkcraft-time` is a clean-room Rust implementation of the time-scale model
documented by the NASA Navigation and Ancillary Information Facility (NAIF)
in the **SPICE Time Subsystem Required Reading**, driven by a **Leapseconds
Kernel (LSK)**.

It does not link CSPICE, does not port CSPICE source code, and does not
require an ephemeris kernel. UTC, TAI, TT, TDB/ET, GPS, UT1, TCG, TCB and
type-1 spacecraft clocks are computed from published definitions plus the
data files the caller supplies.

- Source: <https://github.com/spacelibres/STKCraft-time>
- API reference: <https://docs.rs/stkcraft-time>
- crates.io: <https://crates.io/crates/stkcraft-time>
- Releases: <https://github.com/spacelibres/STKCraft-time/releases>

## Install

From crates.io — <https://crates.io/crates/stkcraft-time>:

```toml
[dependencies]
stkcraft-time = "0.2.6"
```

```sh
cargo add stkcraft-time
```

`no_std` with `alloc`:

```toml
stkcraft-time = { version = "0.2.6", default-features = false }
```

Minimum supported Rust version: **1.75**. The library forbids `unsafe`.

## 30-second example

```rust
use stkcraft_time::calendar::Calendar;
use stkcraft_time::convert::{tai_to_et, tai_to_utc, utc_to_tai};
use stkcraft_time::{LeapSecondTable, UtcDateTime};

let lsk = LeapSecondTable::builtin()?;           // bundled naif0012.tls
let utc = UtcDateTime::new(2016, 12, 31, 23, 59, 60.5);

let tai = utc_to_tai(&utc, Calendar::Gregorian, &lsk)?;
let et = tai_to_et(tai, &lsk);
let back = tai_to_utc(tai, Calendar::Gregorian, &lsk)?;

assert!((et - 536_500_868.683_929_8).abs() < 1e-9);
assert_eq!(back.second, 60.5);
```

## What this library is, and is not

| It is | It is not |
|---|---|
| A time-scale converter driven by explicit kernels | An ephemeris engine |
| Bit-exact against CSPICE for documented cases | A CSPICE binding |
| `no_std`-capable with integer epoch arithmetic | A wrapper around `chrono`/`time` |
| Explicit about data coverage and model limits | A source of leap-second predictions |
| Verified against CSPICE, ERFA/SOFA and IERS data | A claim of unbounded physical accuracy |

Every number on these pages is either published by NAIF/IAU/IERS and cited,
or measured inside this repository with a command you can rerun. Nothing is
asserted that the underlying data does not support.

## Pages

| Page | Contents |
|---|---|
| [Time scales](Time-Scales) | Definitions, exact relations, origins, and which scale to use |
| [Leap seconds and the LSK](Leap-Seconds-and-LSK) | `TAI - UTC`, LSK parsing, policies, day lengths, pre-1972 UTC |
| [Kernels](Kernels) | LSK, SCLK and EOP: formats, parsed fields, validation |
| [Epoch and duration](Epoch-and-Duration) | Integer+nanosecond representation, checked arithmetic, series |
| [UT1 and EOP](UT1-and-EOP) | `UT1 - UTC`, leap-aware interpolation, range semantics, limits |
| [Spacecraft clocks](SCLK) | Type-1 ticks, offsets, piecewise-linear mapping, partitions |
| [Formatting](Formatting) | Precision, rounding and carry rules, calendars, `strftime` |
| [TDB models](TDB-Models) | NAIF ET, the compact approximation, IAU DTDB, and the `contract` types |
| [Verification](Verification) | Summary of every measured comparison, and what is not claimed |
| [Reproducing the comparisons](Reproducing-the-Comparisons) | Commands and raw output for each comparison |
| [no_std and embedded](no_std-and-Embedded) | Features, `libm`, tested targets, MSRV |
| [MCP server](MCP-Server) | Tools, JSON-RPC transport, limits, client setup |
| [API map](API-Map) | Modules and the function to call for each task |
| [Design and non-goals](Design-and-Non-Goals) | The rules the implementation must keep |
| [Building and releasing](Building-and-Releasing) | Toolchains, test matrix, release process |
| [Troubleshooting](Troubleshooting) | Error meanings and the usual causes |

## Language interfaces

The Python and JavaScript/WASM adapters call the same Rust core. See the
[language support matrix](https://github.com/spacelibres/STKCraft-time/blob/main/docs/BINDINGS.md)
for installation, method inventories, limitations and publication status.

## Status

- Latest release: **0.2.6** (crates.io and GitHub Releases).
- See [verification](Verification) and the repository for current test coverage.
- CI runs on Linux, macOS and Windows, plus MSRV 1.75, `wasm32-unknown-unknown`
  and `thumbv7em-none-eabi`.
- License: MIT.

## Getting help

Use the [issue tracker](https://github.com/spacelibres/STKCraft-time/issues).
Include the crate version, the enabled features, the kernel files in use
(LSK/SCLK/EOP names and dates), and the exact input that failed.

## Documentation portal

[Open the multilingual Time portal](https://spacelibres.github.io/STKCraft-time/). English scientific contracts remain authoritative; translations await native technical review.

[![Time portal](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-time/images/time-zh-dark.jpg)](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-time/images/time-zh-dark.jpg)

See [presentation scope](Presentation) and [Webhook operations](Webhooks).

## Right-to-left presentation

Local production-style capture of 0.2.6 in Hebrew. See [all 22 languages](Presentation#locale-coverage).

[![Right-to-left presentation](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-time/images/time-he.png)](https://raw.githubusercontent.com/wiki/spacelibres/STKCraft-time/images/time-he.png)
