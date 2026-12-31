# bloodsemver

[![Written in Blood](https://raw.githubusercontent.com/build-on-blood/brand-kit/main/bob-brand-kit/badges/written-in-blood.svg)](https://github.com/build-on-blood/awesome-blood)

SemVer 2.0.0 versions and ranges in pure Blood: parse, print, compare by precedence,
and test versions against requirements (`^`, `~`, comparisons, exact, `*`, AND, `||`).
Zero dependencies, no FFI.

## API

```blood
let v = bloodsemver.parse("1.2.3-alpha.1+build.5")?
v.major            // 1   v.minor 2   v.patch 3
v.pre              // "alpha.1"     v.build "build.5"
v.to_str()         // "1.2.3-alpha.1+build.5"
v.is_prerelease()  // true

v.compare(other)   // -1 / 0 / 1 by SemVer precedence (build metadata ignored)
v.gt(o) v.gte(o) v.lt(o) v.lte(o) v.eq(o)

v.matches("^1.2.0")                 // bool
bloodsemver.satisfies("1.2.4", "^1.2.0")   // parse + match in one call
```

- `parse(text) fails { SemverError }` — `major.minor.patch[-pre][+build]`, optional
  leading `v`; no leading zeros; identifiers restricted to `[0-9A-Za-z-]` and dots
- `SemverError`: `Empty`, `BadNumber`, `MissingPart`, `BadIdent`, `BadRange`

## Ranges

| Range | Meaning |
|---|---|
| `1.2.3` / `=1.2.3` | exactly that version |
| `>`, `>=`, `<`, `<=` | precedence comparison |
| `^1.2.3` | `>=1.2.3 <2.0.0`; `^0.2.3` → `<0.3.0`; `^0.0.3` → `<0.0.4` |
| `~1.2.3` | `>=1.2.3 <1.3.0` |
| `*` / `x` | any version |
| `>=1.2.0 <2.0.0` | space-separated = AND |
| `1.2.3 \|\| 2.0.0` | `\|\|` = OR |

Pre-release versions compare by normal precedence and are **not** excluded from ranges
(no npm-style "prerelease exclusion" rule) — `2.0.0-rc.1` satisfies `^1.2.3`.

## Commands

```sh
blood check
blood test --engine vm
```

10 tests: parse + metadata round trip, malformed inputs rejected (empty, short, 4 parts,
leading zero, empty pre/build, numeric pre with leading zero, spaces), the full SemVer
precedence chain (`1.0.0-alpha` < `-alpha.1` < `-alpha.beta` < `-beta` < `-beta.2` <
`-beta.11` < `-rc.1` < `1.0.0`), numeric-vs-alphanumeric identifiers, equal builds,
exact/comparison/star ranges, caret rules including 0.x, tilde rules, OR ranges,
pre-release in ranges, and a bad range expression surfacing as an error.

## Layout

- `semver.blood` — parsing, comparison, ranges
- `tests.blood`, `main.blood`

## Not yet

- `>=1.2.3 <2.0.0 || >=3` JSON-style arrays, hyphen ranges (`1.2.3 - 2.0.0`), x-ranges
  (`1.2.x`), range intersection helpers, sorting helpers.

## License

MIT
