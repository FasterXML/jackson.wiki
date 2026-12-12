Patch version of [2.23](Jackson-Release-2.23), under development as of December 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1835](../../jackson-core/pull/1835): Don't merge failed `ByteQuadsCanonicalizer` child into root table
* [#1840](../../jackson-core/pull/1840): Improve `ByteQuadsCanonicalizer` hash mixing for long property names [GHSA-qfgh-52x5-cx93]

#### [Databind](../../jackson-databind)

* [#6422](../../jackson-databind/pull/6422): Make `MapperFeature.BLOCK_UNSAFE_POLYMORPHIC_BASE_TYPES` apply to Default Typing [CVE-2026-142548]
* [#6482](../../jackson-databind/issues/6482): Avoid re-buffering content read from `TokenBuffer` into another `TokenBuffer` [CVE-2026-142546]
* [#6496](../../jackson-databind/issues/6496): Polymorphic type validation should use resolved content types if possible (not raw)
* [#6563](../../jackson-databind/pull/6563): Polymorphic deduction must not accept type ids from input [CVE-2026-150521]

### Changes, data formats

#### CSV

* [#793](../../jackson-dataformats-text/pull/793): Fix "Internal error" message for header column limit

#### Avro

* [#906](../../jackson-dataformats-binary/pull/906): Do not initialize class named by Avro schema when resolving its full name
* [#915](../../jackson-dataformats-binary/pull/915): Skip Arrays with zero-length elements in `skipChildren()` without iterating

#### CBOR

* [#912](../../jackson-dataformats-binary/pull/912): Do not read CBOR 32-bit lengths >= 2^31 as indefinite length

#### CSV

* [#793](../../jackson-dataformats-text/pull/793): Fix "Internal error" message for header column limit

#### Ion

* [#907](../../jackson-dataformats-binary/pull/907): Avoid slow `BigDecimal` math converting Ion timestamps to `Instant`
* [#911](../../jackson-dataformats-binary/pull/911): Enforce `maxNestingDepth` when reading `IonValue`

#### TOML

* [#781](../../jackson-dataformats-text/issues/781): `TomlGenerator.writeName()`: rejected key leaves generator stuck
