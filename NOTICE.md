# NOTICE

`deb822_dpkg` (`Blood-Libs/deb822-dpkg`) is an independent, clean-room pure Blood
implementation of Debian Policy Manual §5.1 (Deb822 control files), §5.6.12
(`dpkg` version parsing & `verrevcmp` comparison), and §7.1 (package relationship
fields), including a zero-allocation SIMD streaming engine and canonical writer.

## Upstream References Studied

1. **`jelmer/debversion-rs` (crate `debversion` `0.5.7`, 418K+ downloads on crates.io)**
   - **Repository:** <https://github.com/jelmer/debversion-rs>
   - **Crates.io `debversion 0.5.7` VCS SHA (`.cargo_vcs_info.json`):** `bbe60834b81b30d65925088a7be5ac2227db0848` (`path_in_vcs: "debversion"`)
   - **Upstream Git `HEAD` inspected:** `b7d167d16fd562beb62c0206b43ed288cb231eb0`
   - **Original Author / Copyright:** Jelmer Vernooĳ (`jelmer@debian.org`) and contributors
   - **Original License:** `Apache-2.0`

2. **`jelmer/debian-parsers` (crates `deb822-lossless` `0.5.21` [308K+ downloads] and `deb822-fast` `0.2.3` [241K+ downloads])**
   - **Repository:** <https://github.com/jelmer/debian-parsers>
   - **Crates.io `deb822-lossless 0.5.21` VCS SHA (`.cargo_vcs_info.json`):** `541ed24a994a73a4bec3cff8314f8721f8a86f23` (`path_in_vcs: "deb822-lossless"`)
   - **Crates.io `deb822-fast 0.2.3` VCS SHA (`.cargo_vcs_info.json`):** `96c86ae791228826a9be7c8b9926240769615206` (`path_in_vcs: "deb822-fast"`)
   - **Original Author / Copyright:** Jelmer Vernooĳ (`jelmer@debian.org`) and contributors
   - **Original License:** `Apache-2.0`

## Specifications Implemented

- **Debian Policy Manual §5.1 — Syntax of control files (Deb822):**
  - Paragraphs separated by blank lines, `#` comments at column 0, `Field: Value`
    entries with ASCII case-insensitive field lookup, indented continuation lines
    (space or tab), empty continuation line rejection, folded fields, and multiline
    fields (`Description` with ` .` logical blank lines).
- **Debian Policy Manual §5.6.12 — Version (`dpkg --compare-versions`):**
  - `[epoch:]upstream_version[-debian_revision]` strict validation and lenient mode
    (underscores), exact `verrevcmp` ordering (`~ < end < letters < non-letters`),
    and arbitrary-length numeric block comparison ignoring leading zeros with 0 heap
    allocations.
- **Debian Policy Manual §7.1 — Syntax of relationship fields:**
  - Comma-separated dependency groups, `|` alternatives, `:arch` multi-arch
    qualifiers, `(<< | <= | = | >= | >> version)` constraints evaluated via `dpkg`
    version ordering, `[arch !arch]` architecture restrictions, and `<profile ...>`
    DNF build profile formulas.

This repository contains no code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the Apache License, Version 2.0 (see `LICENSE`).
