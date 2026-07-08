Patch version of [3.1](Jackson-Release-3.1), released on July 7, 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1616](../../jackson-core/issues/1616): `JsonParserSequence` read methods no longer use Parsers beyond the first

#### [Databind](../../jackson-databind)
se.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1616](../../jackson-core/issues/1616): `JsonParserSequence` read methods no longer use Parsers beyond the first

#### [Databind](../../jackson-databind)

* [#6040](../../jackson-databind/issues/6040): Inconsistency in current token on invalid type coercion for `List<String>`
* [#6048](../../jackson-databind/pull/6048): Apply content converters for String collection values (`StringCollectionDeserializer`)
* [#6055](../../jackson-databind/pull/6055): Honor `@JsonView` for external-type-id (`EXTERNAL_PROPERTY`) properties [GHSA-mhm7-754m-9p8w]
* [#6058](../../jackson-databind/pull/6058): Do not allow DNS resolution when deserializing `InetAddress`
* [#6060](../../jackson-databind/issues/6060): `@JsonView` by-passed for `@JsonUnwrapped` Field/Setter properties [CVE-2026-59889]

### Changes, dataformats

#### CBOR

* [#700](../../jackson-dataformats-binary/issues/700): META-INF/services/tools.jackson.databind.ObjectMapper` references wrong class name (`...databind.CBORMapper` / `...databind.SmileMapper`)

#### Protobuf

* [#134](../../jackson-dataformats-binary/issues/134) : `oneof` fields and some repeated fields incorrectly decoded for proto3 schemas

#### Smile

* [#700](../../jackson-dataformats-binary/issues/700): META-INF/services/tools.jackson.databind.ObjectMapper` references wrong class name (`...databind.CBORMapper` / `...databind.SmileMapper`)

#### TOML

* [#696](../../jackson-dataformats-text/issues/696): `TomlMapper` writes `NaN`/`Infinity` as bare tokens, producing TOML it cannot read back
