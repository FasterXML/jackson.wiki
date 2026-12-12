Possible patch version of [2.18](Jackson-Release-2.18), released on December 12, 2026.

Following fixes are included in this patch release.

This is very likely the last release from 2.18 branch.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1792](../../jackson-core/pull/1792): Validate maxStringLength for string values in `getString(Writer)`
* [#1794](../../jackson-core/issues/1794): `maxStringLength` not enforced by `getBinaryValue()` when decoding Base64 directly from input

#### [Databind](../../jackson-databind)

* [#6315](../../jackson-databind/issues/6315): Map key deserializers should apply same type checks as bean deserializers
* [#6329](../../jackson-databind/pull/6329): Add JDK-bundled RowSet gadget siblings to deserialization deny-list
* [#6422](../../jackson-databind/pull/6422): Make `MapperFeature.BLOCK_UNSAFE_POLYMORPHIC_BASE_TYPES` apply to Default Typing [CVE-2026-142548]
* [#6496](../../jackson-databind/issues/6496): Polymorphic type validation should use resolved content types if possible (not raw) [GHSA-268j-6pjg-73vh]
* [#6563](../../jackson-databind/pull/6563): Polymorphic deduction must not accept type ids from input [CVE-2026-150521]

### Changes, data formats

#### CSV

* [#793](../../jackson-dataformats-text/pull/793): Fix "Internal error" message for header column limit
