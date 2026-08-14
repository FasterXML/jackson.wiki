Patch version of [2.21](Jackson-Release-2.21), released on August 14, 2026.

Following fixes are included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1642](../../jackson-core/pull/1642): Fix maxDocumentLength bypass in async parser single-feedInput() case [GHSA-2c4j-63jj-9fqr]
* [#1643](../../jackson-core/pull/1643): Enforce maxNameLength incrementally in ReaderBasedJsonParser [CVE-2026-68498]
* [#1651](../../jackson-core/pull/1651): Fix object context handling for buffered `INCLUDE_NON_NULL` tokens

#### [Databind](../../jackson-databind)
ch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1642](../../jackson-core/pull/1642): Fix maxDocumentLength bypass in async parser single-feedInput() case [GHSA-2c4j-63jj-9fqr]
* [#1643](../../jackson-core/pull/1643): Enforce maxNameLength incrementally in ReaderBasedJsonParser [CVE-2026-68498]
* [#1651](../../jackson-core/pull/1651): Fix object context handling for buffered `INCLUDE_NON_NULL` tokens

#### [Databind](../../jackson-databind)

* [#6099](../../jackson-databind/pull/6099): Resolve classes without initialization in `TypeFactory.findClass()`
* [#6101](../../jackson-databind/issues/6101): `@JsonInclude(NON_EMPTY, content=CUSTOM)` does not omit a Map property after all entries are filtered
* [#6116](../../jackson-databind/pull/6116): Reject non-ASCII digits in `InetAddress` literal validation
* [#6127](../../jackson-databind/pull/6127): Add `StreamReadConstraints` number len constraint to `javax.xml.datatype.GregorianCalendar` and `javax.xml.datatype.Duration` [CVE-2026-68497]
* [#6129](../../jackson-databind/pull/6129):  Limit the supported URL schemes for `java.nio.file.Path` deserialization [CVE-2026-19032]
* [#6155](../../jackson-databind/pull/6155): Add `java.lang.Comparable` as an "unsafe" polymorphic base type
* [#6165](../../jackson-databind/pull/6165): Apply number length limits to `BigDecimal`/`BigInteger`/`Double`/`Float` Map keys

### Changes, dataformats

#### CBOR

* [#725](../../jackson-dataformats-binary/issues/725): Ensure `maxNameLength` limit enforced for CBOR parser [CVE-2026-68495]
* [#727](../../jackson-dataformats-binary/issues/727): `CBORParser.nextFieldName(SerializableString)` confuses 5-bit length marker 23 with 24 ("1-byte length follows")
* [#728](../../jackson-dataformats-binary/issues/728): `CBORParser.nextFieldName(SerializableString)` consumes Object entry slot twice on fast-path miss, truncating definite-length Objects
* [#735](../../jackson-dataformats-binary/issues/735): "stringref" property-name paths pass 5-bit length marker instead of actual length to `shouldReferenceString()`
* [#736](../../jackson-dataformats-binary/issues/736): Long Object property names added to "stringref" reference table twice

#### Protobuf

* [#708](../../jackson-dataformats-binary/issues/708): Proto3 fields without label fail to parse
* [#712](../../jackson-dataformats-binary/issues/712): Support protobuf `map` type idiomatically
* [#714](../../jackson-dataformats-binary/issues/714): Packed repeated field fails to decode when array spans an input buffer reload
* [#715](../../jackson-dataformats-binary/issues/715): ProtobufGenerator._reportWrongWireType() always reports `string`, ignoring actual type

#### Smile

* [#720](../../jackson-dataformats-binary/issues/720): `SmileGenerator` writes past output buffer (`ArrayIndexOutOfBoundsException`) for very long Strings due to int overflow in maxLen
* [#726](../../jackson-dataformats-binary/issues/726): Ensure `maxNameLength` limit enforced for Smile parser [CVE-2026-68496]

#### TOML

* [#702](../../jackson-dataformats-text/pull/702): Expand TOML dotted key nesting checks

#### XML

* [#891](../../jackson-dataformat-xml/pull/891): Enforce `StreamReadConstraints.maxNestingDepth` in `FromXmlParser`

#### YAML

* [#701](../../jackson-dataformats-text/issues/701): `ALWAYS_QUOTE_NUMBERS_AS_STRINGS` does not quote YAML 1.1 exponent (`1e5`), hex (`0x1F`) and underscore (`12_34`) number forms
* [#707](../../jackson-dataformats-text/issues/707): Should constraint deeply nested YAML merge keys in `YAMLAnchorReplayingParser` [GHSA-255r-36wv-4qpr]

### Changes, Other modules

#### Java 8 Date/time

* [#387](../../jackson-modules-java8/pull/387): Validate length of input in `InstantDeserializer`
