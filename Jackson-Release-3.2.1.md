Patch version of [3.2](Jackson-Release-3.2), under development as of July 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None

#### [Databind](../../jackson-databind)

* [#6022](../../jackson-databind/issues/6022): Follow-up to #5369: apply content @JsonInclude in `StringCollectionSerializer.serializeWithType`
* [#6028](../../jackson-databind/issues/6028): Verification of unwrapped fields should mention type containing unwrapped POJO
* [#6031](../../jackson-databind/issues/6031): Getter annotated with `@JsonIgnore` prevents `@JsonAlias` from working on `@JsonCreator` parameter
* [#6043](../../jackson-databind/issues/6043): `FAIL_ON_UNKNOWN_PROPERTIES` has no effect with `JsonFormat.Shape.ARRAY` when using creator-based instantiation (such as `record`)
* [#6055](../../jackson-databind/pull/6055): Honor `@JsonView` for external-type-id (`EXTERNAL_PROPERTY`) properties [GHSA-mhm7-754m-9p8w]
* [#6058](../../jackson-databind/pull/6058): Do not allow DNS resolution when deserializing `InetAddress`
* [#6059](../../jackson-databind/issues/6059): `ObjectMapper.valueToTree()` with `byte[]` does not produce `BinaryNode`
* [#6060](../../jackson-databind/issues/6060): `@JsonView` by-passed for `@JsonUnwrapped` Field/Setter properties [CVE-2026-59889]
* [#6065](../../jackson-databind/issues/6065): `SerializationFeature.APPLY_JSON_INCLUDE_FOR_CONTAINERS` does not fully remove empty collection during serialization
* [#6077](../../jackson-databind/issues/6077): `FAIL_ON_UNEXPECTED_VIEW_PROPERTIES` not being respected with constructor-backed properties

### Changes, data formats

#### Protobuf

* [#134](../../jackson-dataformats-binary/issues/134) : `oneof` fields and some repeated fields incorrectly decoded for proto3 schemas

#### TOML

* [#696](../../jackson-dataformats-text/issues/696): `TomlMapper` writes `NaN`/`Infinity` as bare tokens, producing TOML it cannot read back

#### [XML](../../jackson-dataformat-xml)

* [#871](../../jackson-dataformat-xml/issues/871): Incorrect deserialization of unwrapped `List`s from "null" input (regression due to #627)
