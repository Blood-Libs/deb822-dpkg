# `deb822_dpkg` — Pure Blood Zero-Alloc Deb822, `dpkg` Version & Relations Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/deb822-dpkg/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/deb822-dpkg/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/deb822-dpkg@v0.1.0 --name deb822_dpkg`
> **Docs & Benchmarks:** [blood-libs.github.io/deb822-dpkg/](https://blood-libs.github.io/deb822-dpkg/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.282 ms | 1.943 ms | **Blood 6.88× faster** |
| WASM32 `Oz` gz | 9.0 KiB | 300.4 KiB | -97% |
| Native ELF / RSS | 164.2 KiB / 1888 KiB | 1707.6 KiB / 4756 KiB | -90% ELF |
| LLVM Tests | 50/50 passed (1.02s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **Debian Deb822** (`Packages`, `Sources`,
`Release`, `.dsc`, `debian/control`), **`dpkg` version** (`verrevcmp`), and
**package relationship** (`Depends`, `Build-Depends`, `Provides`, `Breaks`,
`Conflicts`) library in pure **Blood `v0.0.26`**, implementing **Debian Policy
Manual §5.1, §5.6.12, and §7.1** with semantic parity against
[`jelmer/debversion-rs`](https://github.com/jelmer/debversion-rs) (`0.5.7`) and
[`jelmer/debian-parsers`](https://github.com/jelmer/debian-parsers)
(`deb822-lossless 0.5.21` / `deb822-fast 0.2.3`).

## Capabilities & Scope

- **Zero-Allocation `dpkg` Version Engine (`version.blood`, Debian Policy §5.6.12):**
  - `@derive(Copy)` `DebVersionView` (`epoch: Option<u32>`, `upstream: Span`,
    `revision: Option<Span>`) plus owned `DebVersion`.
  - Strict Debian Policy §5.6.12 validation (`epoch` decimal `u32`, `upstream`
    starts with ASCII digit, `[A-Za-z0-9.+:~-]` with no `:` without epoch and
    no `-` without revision) plus `parse_version_view_lenient` /
    `DebVersion.parse_lenient` for legacy underscore versions.
  - Exact `dpkg` `verrevcmp` comparator (`verrevcmp_bytes`, `cmp_version_views`,
    `cmp_version_str`): `~` sorts before everything (including end-of-string),
    letters sort before non-letters (`~ < end < A-Z < a-z < other`), and
    arbitrary-length numeric segments compare numerically ignoring leading zeros
    with **0 heap allocations** (no BigInt allocation even on 40+ digit numbers).
  - Helpers: `is_native_package`, `format_version_into` (zero-alloc),
    `DebVersion.canonicalize`, `is_bin_nmu` / `bin_nmu_count`, `is_nmu` /
    `nmu_count`, `eq_dpkg`, `lt`/`le`/`gt`/`ge`.
- **Zero-Allocation SIMD Deb822 Streaming Scanner (`stream.blood`, Debian Policy §5.1):**
  - `@derive(Copy)` `ParagraphIter`, `FieldIter`, `ValueLineIter`, `ParagraphSpan`,
    `FieldSpan` (56 bytes), `ParagraphSpan.get_field` (ASCII case-insensitive),
    `scan_deb822_summary`, `fold_deb822_stream`, and `fold_deb822_stream_counted`.
  - Powered by SIMD `std.bytes.find_byte` and `std.bytes.is_valid_utf8`; handles
    blank-line paragraph separators, `#` comments (top-level, inter-paragraph,
    and field-embedded), indented continuation lines, empty first-line values,
    colon/hash-prefixed continuation values, and LF/CRLF line endings with **0 heap
    allocations**.
- **Owned Deb822 DOM & Canonical Writer (`deb822.blood`):**
  - `Deb822Document`, `Paragraph`, and `Field` with `get_case_insensitive` /
    `get`, `get_all`, `get_folded`, `get_multiline` (` .` decoded to empty lines),
    `short_description` / `long_description`, `set_field` (case-preserving),
    `insert_field`, `remove_field`, `find_package`, and `parse_version`.
  - `Deb822Writer` (configurable continuation indentation, comment emission,
    automatic ` .` blank-line encoding), `to_deb822`, `push_into`, and zero-alloc
    `write_into` with exact idempotent round-trip.
- **Package Relationships Parser & Evaluator (`relations.blood`, Debian Policy §7.1):**
  - Parses comma-separated clauses, `|` alternatives, `:arch` multi-arch
    qualifiers, `(<< | <= | = | >= | >> version)` constraints evaluated via exact
    `dpkg` ordering (plus zero-alloc `parse_version_constraint_view` /
    `VersionConstraintView.satisfied_by`), `[linux-any !i386]` architecture
    restrictions (`arch_matches`), `<!nocheck !nodoc> <cross>` DNF build profiles
    (`profiles_match`), and debhelper `${shlibs:Depends}` substvars.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0
  external dependencies** (`std` only) — compiles identically on native LLVM,
  BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `parse_version_view`, `cmp_version_views`,
  `cmp_version_str`, `verrevcmp_bytes` (40+ digit numbers), `is_native_package`,
  `format_version_into`, `parse_version_constraint_view`, `ParagraphIter`,
  `FieldIter`, `ValueLineIter`, `ParagraphSpan.get_field`, `scan_deb822_summary`,
  `fold_deb822_stream`, and `Deb822Document.write_into` all pass
  `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM.
- **Property-tested & fuzz-hardened:** 50 tests covering classic `dpkg` version
  chains, Policy §5.6.12 validation, `Packages`/`Sources`/`Release`/`.dsc`
  parsing, relations, `@budget(max_heap_allocs: 0)` proofs, differential FNV-1a
  streaming-vs-owned verification, `std.Tape` total-order axioms (reflexivity,
  antisymmetry, transitivity) & round-trip properties, and arbitrary-byte
  zero-trap fuzzing.

## Installation

Add `deb822_dpkg` to your `package.blood`:

```blood
Package {
    name: "my_pkg_tool"
    src: "."
    deps: [
        Dep { name: "deb822_dpkg", git: "https://github.com/Blood-Libs/deb822-dpkg", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Allocation `dpkg` Version Comparison (`@budget(max_heap_allocs: 0)`)

```blood
assert deb822_dpkg.cmp_version_str("1.0~beta1", "1.0~rc1")? == .Less
assert deb822_dpkg.cmp_version_str("1.0~rc1", "1.0")? == .Less
assert deb822_dpkg.cmp_version_str("1.00", "1.0")? == .Equal
assert deb822_dpkg.cmp_version_str("1.0-0", "1.0")? == .Equal
assert deb822_dpkg.cmp_version_str("1.0-1", "1:0.1")? == .Less

let v: deb822_dpkg.DebVersionView = deb822_dpkg.parse_version_view("2:5.10.0-1~bpo12+1")?
assert v.epoch == .Some(2u32)
assert !deb822_dpkg.is_native_package(v)
```

### Deb822 Parsing, Streaming & Package Relations

```blood
let raw: str = """
Package: demo-tool
Version: 1:2.4.0+dfsg-1~bpo12+1
Architecture: amd64
Depends: libc6 (>= 2.36), libssl3 (<< 4.0~) | libssl1.1 (>= 1.1.1)
Description: fast Debian control utility
 Processes Deb822 control files cleanly.
 .
 Supports Packages, Sources, and Release indices.
"""

let doc: deb822_dpkg.Deb822Document = deb822_dpkg.Deb822Document.parse_str(raw)?
let pkg: view deb822_dpkg.Paragraph = doc.paragraphs[0u64]
assert pkg.get_case_insensitive("package") == .Some("demo-tool")

if pkg.get("Depends") is .Some(dep_val) {
    let rels: deb822_dpkg.Relations = deb822_dpkg.Relations.parse(dep_val)?
    let installed: deb822_dpkg.DebVersion = deb822_dpkg.DebVersion.parse("2.36-9+deb12u4")?
    assert rels.groups[0u64].alternatives[0u64].satisfied_by("libc6", installed)
}

// Zero-allocation streaming scan over raw bytes:
let summary: deb822_dpkg.Deb822Summary = deb822_dpkg.scan_deb822_summary(raw)?
assert summary.paragraph_count == 1u64
assert summary.version_count == 1u64
```

## Parity & Coverage vs Upstream Crates

| Capability | `debversion 0.5.7` / `deb822-lossless 0.5.21` | `deb822_dpkg` `v0.1.0` |
|---|---|---|
| `dpkg` `[epoch:]upstream[-revision]` parsing & validation | Regex-based (`lazy-regex`); `parse_lenient` | Strict Policy §5.6.12 + `parse_version_view_lenient` (`0` allocs) |
| Exact `dpkg` `verrevcmp` (tilde, letters, arbitrary-length digits) | `u64` fast path + `num-bigint` heap fallback | Zero-alloc arbitrary-length digit scan (`0` heap allocs) |
| `is_native`, `canonicalize`, `bin_nmu`, `nmu` | Yes | Yes |
| Deb822 multi-paragraph, comments `#`, continuations, ` .` | Lossless `rowan` CST (`deb822-lossless`) / lossy DOM (`deb822-fast`) | Zero-alloc SIMD streaming + owned DOM + canonical `Deb822Writer` |
| Case-insensitive lookup (`get_case_insensitive` / `get_field`) | Yes | Yes (both zero-alloc streaming and owned DOM) |
| Folded & multiline (`Description`) helpers | `get_multiline` / `IndentPattern` | `get_folded`, `get_multiline`, `short_description`, `long_description` |
| Package relations (`Depends`, `Build-Depends`, `[arch]`, `<profile>`) | Separate crate (`debian-control`) | Built-in (`Relations`, `VersionConstraint`, `ArchRestriction`, `BuildProfileGroup`) |
| Zero-alloc streaming (`@budget(max_heap_allocs: 0)`) | No (`rowan` GreenNode / `Vec` / `String`) | Yes (all views, iterators, `verrevcmp`, summary, FNV-1a fold, `write_into`) |

## Known Limitations

- `deb822_dpkg` is intentionally **sans-I/O** (`caps: []`, `0 unsafe`): reading
  files from `/var/lib/dpkg/status`, decompressing `.xz`/`.gz` indices, and
  verifying OpenPGP clearsigned `InRelease` envelopes are left to the host
  application.
- The owned DOM (`Deb822Document`) normalizes whitespace and drops comments on
  re-serialization via `Deb822Writer` (canonical lossy round-trip); whitespace-
  and comment-preserving CST editing (like `deb822-lossless`'s `rowan` tree) is
  outside `v0.1.0` scope.
- `Relation.arch_matches` checks exact architecture names and the `any` wildcard
  (full Debian `dpkg-architecture` wildcard tables such as `linux-any` vs `amd64`
  OS/CPU tuple expansion are left for a future release).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `deb822-lossless` 0.5.21 + `debversion` 0.5.7 using identical fixtures, identical FNV-1a 64-bit output checksums (`6891913954489505213`), ABBA interleaving, and `5×` liveness gates. Full harness and all 260 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 257-deb822-dpkg Benchmark Workload (Deb822 `Packages` Index Parsing & `dpkg` Version Comparison)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.282 ms/call | 1.943 ms/call | **Blood 6.88× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1888 KiB | 4756 KiB | -60% |
| **Native ELF binary** (stripped release) | 164.2 KiB | 1707.6 KiB | -90% |
| **Release build time** (cold) | 2.2s | 12.9s | 5.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.317 ms/call | 3.193 ms/call | **Blood 10.08× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 28.5 KiB / **10.2 KiB** | 1060.4 KiB / 344.9 KiB | -97% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 20.8 KiB / **9.0 KiB** | 831.3 KiB / 300.4 KiB | -97% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=50 executed=50 passed=50 failed=0 skipped=0 refused=0` (1.02s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 6.88× faster natively** (`0.282 ms` vs `1.943 ms`) and **Blood is 10.08× faster in WASM32** (-97% `Oz` gz), with `0 unsafe`, `caps: []`, -90% native ELF, and -60% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
See [`NOTICE.md`](NOTICE.md) for upstream attribution (`jelmer/debversion-rs`
and `jelmer/debian-parsers`).
