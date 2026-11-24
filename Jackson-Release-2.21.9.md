Patch version of [2.21](Jackson-Release-2.21), released on November 24, 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1792](../../jackson-core/pull/1792): Validate maxStringLength for string values in `getString(Writer)`
* [#1794](../../jackson-core/issues/1794): `maxStringLength` not enforced by `getBinaryValue()` when decoding Base64 directly from input
* [#1800](../../jackson-core/pull/1800): Don't read past end of `byte[]` slice for UTF-16 input in `ByteSourceJsonBootstrapper`
* [#1813](../../jackson-core/issues/1813): `getDoubleValue()` returns `0.0` after `getNumberType()`, `getFloatValue()` for floating-point value
* [#1815](../../jackson-core/issues/1815): Stale `BigDecimal` from previous token returned by `getBigIntegerValue()` after `getNumberType()`
* [#1835](../../jackson-core/pull/1835): Don't merge failed `ByteQuadsCanonicalizer` child into root table

#### [Databind](../../jackson-databind) patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1792](../../jackson-core/pull/1792): Validate maxStringLength for string values in `getString(Writer)`
* [#1794](../../jackson-core/issues/1794): `maxStringLength` not enforced by `getBinaryValue()` when decoding Base64 directly from input
* [#1800](../../jackson-core/pull/1800): Don't read past end of `byte[]` slice for UTF-16 input in `ByteSourceJsonBootstrapper`
* [#1813](../../jackson-core/issues/1813): `getDoubleValue()` returns `0.0` after `getNumberType()`, `getFloatValue()` for floating-point value
* [#1815](../../jackson-core/issues/1815): Stale `BigDecimal` from previous token returned by `getBigIntegerValue()` after `getNumberType()`
* [#1835](../../jackson-core/pull/1835): Don't merge failed `ByteQuadsCanonicalizer` child into root table

#### [Databind](../../jackson-databind)

* [#6315](../../jackson-databind/issues/6315): Map key deserializers should apply same type checks as bean deserializers
* [#6329](../../jackson-databind/pull/6329): Add JDK-bundled RowSet gadget siblings to deserialization deny-list
* [#6422](../../jackson-databind/pull/6422): Make `MapperFeature.BLOCK_UNSAFE_POLYMORPHIC_BASE_TYPES` apply to Default Typing [GHSA-x6mh-m44j-q5vw]

### Changes, data formats

#### Avro

* [#896](../../jackson-dataformats-binary/pull/896): Reject negative byte size of skipped Avro Array/Map block
* [#901](../../jackson-dataformats-binary/pull/901): Read `string` values and Map keys in chunks in Apache Avro decoder
* [#906](../../jackson-dataformats-binary/pull/906): Do not initialize class named by Avro schema when resolving its full name
* [#915](../../jackson-dataformats-binary/pull/915): Skip Arrays with zero-length elements in `skipChildren()` without iterating

#### CBOR

* [#888](../../jackson-dataformats-binary/issues/888): `nextFieldName(SerializableString)` matches against JSON-escaped name bytes (`asQuotedUTF8()`)
* [#912](../../jackson-dataformats-binary/pull/912): Do not read CBOR 32-bit lengths >= 2^31 as indefinite length

#### Ion

* [#907](../../jackson-dataformats-binary/pull/907): Avoid slow `BigDecimal` math converting Ion timestamps to `Instant`
* [#911](../../jackson-dataformats-binary/pull/911): Enforce `maxNestingDepth` when reading `IonValue`

#### Protobuf

* [#881](../../jackson-dataformats-binary/issues/881): Known field after a skipped unknown field gets wrong wire type / state / location, differently per `nextToken()` / `nextName*()`

#### Smile

* [#888](../../jackson-dataformats-binary/issues/888): `nextFieldName(SerializableString)` matches against JSON-escaped name bytes (`asQuotedUTF8()`)
* [#895](../../jackson-dataformats-binary/pull/895): Enforce `maxNestingDepth` in non-blocking Smile parser
