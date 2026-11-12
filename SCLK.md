# Spacecraft clocks (SCLK)

Support covers **type 1** clocks only, which is what every mission supported
by the SPICE Toolkit uses. The model follows the NAIF SCLK Required Reading.

## Fields and ticks

A type-1 clock is a series of cascading integer counters. For a kernel with
`n` fields, moduli `m[i]` and offsets `o[i]`, the encoded tick count is

```text
ticks = sum over i of (field[i] - o[i]) * product(m[i+1..n])
```

`o[i]` is the **first displayed value** of field `i`. This matters for clocks
such as Voyager, whose third field is offset by 1: the displayed count `1`
encodes as tick `0`.

```rust
kernel.ticks_from_fields(&[0, 0, 1])?; // 0.0
kernel.fields_from_ticks(0.0)?;        // [0, 0, 1]
```

`fields_from_ticks` requires an integral tick value (within `1e-6`);
continuous ticks are valid for the time conversions but not for a field
representation.

## Ticks to time

One count of the most significant field is

```text
MSF = product(m[1..n])
```

ticks. A kernel coefficient triplet `(ticks_i, seconds_i, rate_i)` defines a
piecewise-linear segment whose slope is `rate_i / MSF` seconds per tick:

```text
parallel(ticks) = seconds_i + (rate_i / MSF) * (ticks - ticks_i)
```

`rate_i` is in parallel-time seconds per most significant clock count, so the
kernel's `SCLK01_TIME_SYSTEM` decides what `parallel` means:

| `SCLK01_TIME_SYSTEM` | Parallel scale | Conversion to ET |
|---|---|---|
| `1` (default) | TDB | ticks are already ET seconds past J2000 |
| `2` | TDT (TT) | TT is converted to ET with the NAIF model |

The conversions exposed are:

```rust
sclk.parallel_seconds(ticks)      // kernel's own scale
sclk.ticks_from_parallel(seconds)
sclk.ticks_to_et(ticks, &lsk)
sclk.et_to_ticks(et, &lsk)
sclk.ticks_to_tai(ticks, &lsk)
sclk.tai_to_ticks(epoch, &lsk)
```

The steps are ordered to match CSPICE `sct2e` and `sce2t` arithmetic,
including the `UNITIM` iteration count, because coefficient rounding can put
a queried tick on the other side of a segment boundary otherwise.

## Continuous ticks

`ET` to ticks produces a continuous (non-integral) value, as CSPICE `sce2c`
does. Such values are valid inputs to all conversions. `format_string` and
`fields_from_ticks` reject them, because a clock displays whole counts.

## Partitions

Partition bounds are parsed, validated and exposed:

```rust
let (starts, ends) = kernel.partitions();
```

Rules:

- each partition must satisfy `start <= end` and both values must be finite;
- the two arrays must have equal length;
- cross-partition ordering is **not** required — a clock may jump ahead or
  regress, and that discontinuity is why a partition exists.

Partition-aware field and string conversion is **not implemented**:
`parse_string`, `format_string`, `ticks_from_fields` and `fields_from_ticks`
return `SclkPartitionsUnsupported` when the kernel has more than one
partition or a nonzero partition start. Encoded ticks↔ET/TAI remain
available, so callers who apply partition offsets themselves can still use
the kernel.

A single partition starting at tick 0 is treated as partitionless.

## Delimiters

Input strings may use any of `- . , :` or blanks, as NAIF allows. Output uses
the delimiter selected by `SCLK01_OUTPUT_DELIM`:

| Code | Delimiter |
|---|---|
| 1 | `.` |
| 2 | `:` |
| 3 | `-` |
| 4 | `,` |
| 5 | space |

## Validation

`tools/validate_sclk.py` compares this crate with CSPICE `sct2e` on a real
mission kernel. On `MRO_SCLKSCET`, over 64 samples spanning the whole kernel:

```text
max |crate - CSPICE sct2e| = 1.788e-07 s
```

That is the spacing of an `f64` tick count near `3.8e11`, not a model error.

```sh
python tools/validate_sclk.py --sclk target/mro_sclk.tsc --id -74 --lsk src/naif0012.tls
```

## Limits

- Only clock type 1.
- No mission SCLK kernel is bundled.
- Partition offsets are not applied; a partition-aware layer is future work.
- No clock-string parsing with partition prefixes (`"2/20538:39:768"`).
