# STATUS

Last verified: 2026-12-31, Blood 0.0.28, `blood check` clean, `blood test --engine vm` → 10/10 passed.

## Verified
- `parse("1.2.3-alpha.1+build.5")` → major 1, minor 2, patch 3, pre "alpha.1", build "build.5"; `to_str` round-trips.
- `v0.0.0` accepted; rejected: "", "1.2", "1.2.3.4", "01.2.3", "1.2.3-", "1.2.3+", "1.2.a", "1.2.3-01", "1.2.3-al pha".
- SemVer spec precedence chain holds in both directions.
- Numeric identifiers rank below alphanumeric; build metadata ignored (`1.2.3+a == 1.2.3+b`).
- Ranges: exact, `=`, `>`, `>=`, `<`, `<=`, `*`, `^` (incl. `^0.2.3`, `^0.0.3`), `~`, AND, OR.
- Pre-releases compare by precedence inside ranges (documented npm deviation).

## Not done yet
- Hyphen ranges, x-ranges (`1.2.x`), range arrays, sorting helpers.

## Pitfalls found (Blood 0.0.28)
- A `loop (k: u64 = i) { … break val }` used as a statement **discards** the break value;
  write `let x: u64 = loop (k: u64 = i) { … }` to capture it. (This silently made every
  `||` range return false until the bug was isolated with a print-style assert test.)
- `fn bytes_str(move b: Bytes)` + `bytes_str(move b)` at the call site is required to
  consume a local `Bytes` via `into_str`; a plain read param is rejected.
- A `fails` function calling another `fails` function must propagate with `?` on the tail
  expression too (`vv.matches(range)?`).
