Patch version of [2.21](Jackson-Release-2.21), under development as of December 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1840](../../jackson-core/pull/1840): Improve `ByteQuadsCanonicalizer` hash mixing for long property names [GHSA-qfgh-52x5-cx93]

#### [Databind](../../jackson-databind)

* [#6482](../../jackson-databind/issues/6482): Avoid re-buffering content read from `TokenBuffer` into another `TokenBuffer` [CVE-2026-142546]
* [#6496](../../jackson-databind/issues/6496): Polymorphic type validation should use resolved content types if possible (not raw) [GHSA-268j-6pjg-73vh]
* [#6563](../../jackson-databind/pull/6563): Polymorphic deduction must not accept type ids from input [CVE-2026-150521]

### Changes, data formats

#### CSV

* [#793](../../jackson-dataformats-text/pull/793): Fix "Internal error" message for header column limit
