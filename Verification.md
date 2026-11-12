# Verification

Timekeeping has no absolute accuracy independent of a reference. This page
lists every comparison this project makes, what it measures, and the command
that reproduces it. Nothing here is an extrapolated claim.

## Summary

| Comparison | Reference | Result |
|---|---|---|
| UTC → ET, 82 vectors | CSPICE | max difference `1.1e-12 s` |
| Live WebGeocalc `TIME_CONVERSION` | WGC2 2.11.2 | max difference `2.847e-7 s` (its output rounding) |
| Kernel selection sweep | WGC2 with 3 LSKs | every comparable value to WGC2 rounding |
| SCLK ticks → ET, 64 samples | CSPICE `sct2e` | max difference `1.788e-7 s` |
| `UT1 - UTC` at 00:00 daily | IERS file | max difference `0 s` over 20 037 days |
| Leap-boundary noon vs day start | leap physics | `1.676e-3 s` (naive: `0.498 s`) |
| `FinalPreferred` vs astropy | astropy IERS | `1.1e-16 s` (ordinary days), `0 s` (leap days) |
| TT vs ERFA, 950 epochs 1972-2050 | ERFA/SOFA | `0 s` |
| TCG vs ERFA, same epochs | ERFA/SOFA | `2.384e-7 s` (`f64` limit) |
| TCB vs ERFA, same epochs | ERFA/SOFA | `2.384e-7 s` (`f64` limit) |
| IAU DTDB vs ERFA, 1218 samples 1950-2050 | ERFA/SOFA | `4.6e-18 s` |
| Compact TDB vs ERFA, daily 1950-2050 | ERFA/SOFA | `36.5e-6 s` residual |

`e-7 s` figures near `1e8`-`1e9` seconds are the spacing of an `f64` at that
magnitude, not model error. `2.384e-7 s` is the spacing of a value near
`1.6e9` seconds (year 2050).

## CSPICE golden vectors

82 reference vectors generated offline with `tools/gen_golden.py` and
committed under `tests/golden/`. They compare this crate against CSPICE for
UTC→ET, including leap-second labels.

```sh
cargo test --test spice_golden
```

CSPICE is **not** a build or runtime dependency. The vectors are data.

## WebGeocalc API

`tools/wgc2_compare.py` submits `TIME_CONVERSION` requests to the live WGC2
REST API, runs `cargo run --bin wgc-compare` on the same epochs, and compares
both against WGC2 and against the golden CSV.

```sh
python tools/wgc2_compare.py
```

A representative run reports `max WGC2 vs crate difference: 2.847e-07 s` and
`max crate vs CSPICE golden difference: 9.095e-13 s`. The first number is
WGC2's output rounding: it prints fewer digits. WGC2 is a CSPICE front-end,
so the underlying model is identical.

## Kernel selection

`tools/wgc2_kernel_sweep.py` selects individual LSKs through the WGC2
`kernels` parameter and converts identical UTC epochs to TDB. Measured
2026-11-10 against WGC2 2.11.2 (build `5520 N67`):

| UTC | naif0012 ET | naif0011 ET | naif0010 ET |
|---|---|---|---|
| `2017-06-01T00:00:00` | 549547269.184903 | 549547268.184903 | 549547267.184903 |
| `2015-06-01T00:00:00` | 486388867.184915 | 486388867.184915 | 486388867.184915 |
| `2016-12-31T23:59:60.5` | 536500868.68393 | 536500868.68393 | 536500867.68393 |
| `2024-01-01T00:00:00` | 757339269.183906 | 757339268.183906 | 757339267.183906 |

After the 2015-07-01 leap second, `naif0011` is one second behind
`naif0012`, and `naif0010` two seconds behind: exactly the leap seconds each
kernel lacks. This crate reproduces every comparable value.

For `2016-12-31T23:59:60.5` under `naif0011`/`naif0010`, WGC2 still returned
a number, but those kernels do not declare that leap second. This crate
returns `InvalidLeapSecond`, which is SPICE's documented treatment of a
label missing from the kernel. The result is not guessed.

The responses are committed as `tests/golden/wgc2_kernel_selection.csv`, so
the check runs offline.

## SCLK

```sh
python tools/validate_sclk.py --sclk target/mro_sclk.tsc --id -74 --lsk src/naif0012.tls
```

64 samples spanning the kernel, `max |crate - CSPICE sct2e| = 1.788e-07 s`.

## UT1

```sh
python tools/validate_ut1.py --eop data/finals2000A.all
```

- 20 037 usable days, `max |crate - table| = 0.000e+00 s`.
- 25 leap-boundary days, `max |leap-aware noon - day start| = 1.676e-3 s`,
  while naive interpolation is at least `4.983e-1 s` wrong.

```sh
python tools/validate_ut1_astropy.py
```

`FinalPreferred` against astropy's combined IERS column over 1 744 samples:
`1.1e-16 s` on ordinary days, exact on leap days.

## TCG, TCB and IAU TDB

```sh
python tools/gen_tcg_tcb_golden.py    # needs astropy and pyerfa
python tools/gen_dtdb_golden.py
```

Over 950 TAI epochs from 1972 to 2050: TT agrees exactly; TCG and TCB agree to
`2.384e-7 s`, the `f64` limit. The IAU DTDB series agrees with ERFA `dtdb` to
`4.6e-18 s` over 1218 samples from 1950 to 2050.

## What is deliberately not claimed

- **No accuracy beyond the model.** The NAIF ET model is quoted at about
  30 µs because NAIF states that; the IAU series at about 3 ns because ERFA
  states that.
- **More printed digits are not more accuracy.** WebGeocalc rounds its
  output; this crate prints more digits of the same number.
- **No UT1 comparison with WebGeocalc.** That API has no UT1 time system.
- **No claim of zero physical error in UT1.** Matching a table interpolator
  does not remove EOP measurement uncertainty, and subdaily terms are not
  implemented.
- **No leap-second predictions.** A kernel only contains events up to its
  release date.

## The test matrix

```sh
cargo test --all-targets                  # 150 tests
cargo test --all-targets --features mcp   # 163 tests
cargo test --release --features mcp
cargo clippy --all-targets -- -D warnings
cargo +1.75.0 check --all-targets --features mcp
cargo build --no-default-features --target wasm32-unknown-unknown
cargo build --no-default-features --target thumbv7em-none-eabi
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps
```

CI runs these on every push and tag.
