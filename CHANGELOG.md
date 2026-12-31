# Changelog

All notable changes to `deb822_dpkg` (`Blood-Libs/deb822-dpkg`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Spans, Positions & Error Taxonomy (`error.blood`):** `@derive(Copy, Eq, Show)`
  `Span`, 1-based `Position`, ASCII case-insensitive comparison helpers,
  `VersionErrorKind`, `RelationErrorKind`, and `DebError` (`InvalidUtf8`,
  `InvalidVersion`, `EpochOverflow`, `UnexpectedIndent`, `MissingColon`,
  `InvalidFieldName`, `EmptyContinuationLine`, `InvalidRelation`,
  `BufferTooSmall`) with lazy `position_at` diagnostics and `message()`.
- **Zero-Alloc `dpkg` Version Engine (`version.blood`):** Debian Policy §5.6.12
  `DebVersionView` (`@derive(Copy)` with `epoch: Option<u32>`, `upstream: Span`,
  `revision: Option<Span>`), strict & lenient parsers (`parse_version_view`,
  `parse_version_view_span`, `parse_version_view_lenient`), arbitrary-length
  zero-alloc `verrevcmp_bytes`, `cmp_version_views`, `cmp_version_str`,
  `is_native_package`, and `format_version_into` (all proven at
  `@budget(max_heap_allocs: 0)`), plus owned `DebVersion` with `canonicalize`,
  `is_bin_nmu` / `bin_nmu_count`, `is_nmu` / `nmu_count`, `eq_dpkg`, and
  `write_into`.
- **Zero-Alloc SIMD Deb822 Streaming Scanner (`stream.blood`):** Compact
  `@derive(Copy)` `ParagraphSpan`, `FieldSpan` (56 bytes), `ParagraphIter`,
  `FieldIter`, `ValueLineIter` (`next` matching `deb822-lossless` `Entry::value()`
  and `next_preserve_indent` for Policy §5.6.13 multiline descriptions),
  `ParagraphSpan.get_field`, `Deb822Summary`, `scan_deb822_summary`,
  `fold_deb822_stream`, and `fold_deb822_stream_counted` proven at
  `@budget(max_heap_allocs: 0)` using SIMD `std.bytes.find_byte` and
  `std.bytes.is_valid_utf8`.
- **Owned Deb822 DOM & Canonical Writer (`deb822.blood`):** `Deb822Document`,
  `Paragraph`, `Field` (`folded_value`, `multiline_value`, `short_description`,
  `long_description`), `get_case_insensitive`, `get_all`, `get_folded`,
  `get_multiline`, `set_field`, `insert_field`, `remove_field`, `find_package`,
  `parse_version`, `Deb822Writer` (with configurable continuation indentation and
  automatic ` .` blank-line encoding), `to_deb822`, `push_into`, and zero-alloc
  `write_into`.
- **Package Relations Parser & Evaluator (`relations.blood`):** Full Debian Policy
  §7.1 parser for `Depends`, `Build-Depends`, `Provides`, `Breaks`, `Conflicts`
  with comma-separated groups, `|` alternatives, `:arch` qualifiers, `<<`/`<=`/`=`/
  `>=`/`>>` version constraints evaluated via `dpkg` ordering (including zero-alloc
  `parse_version_constraint_view` / `VersionConstraintView.satisfied_by`),
  `[arch !arch]` architecture restrictions, `<profile ...>` DNF build profiles,
  debhelper `${...}` substvars, and canonical `to_str()` formatting.
- **Verification Suite:** 50 tests across `version_relations_tests.blood` and
  `deb822_stream_tests.blood` covering classic `dpkg` version chains, tilde/letter/
  non-letter precedence, arbitrary-length 40-digit numbers, Policy §5.6.12
  validation, `Packages`/`Sources`/`Release`/`.dsc`/`debian/control` parsing,
  embedded comments, ` .` multiline descriptions, relations, 8 `@budget(max_heap_allocs: 0)`
  proofs, differential FNV-1a streaming-vs-owned verification, `std.Tape` total-order
  and writer round-trip properties, and arbitrary-byte zero-trap fuzzing.
