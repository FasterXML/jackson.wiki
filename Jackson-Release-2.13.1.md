Patch version of [2.13](Jackson-Release-2.13), not yet released as of 12-Oct-2021.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#721](../../issues/jackson-core/issues/721): Incorrect parsing of single-quoted surrounded String values containing double quotes

#### [Databind](../../jackson-databind)

* [#3006](../../jackson-databind/issues/3006): Argument type mismatch for `enum` with `@JsonCreator` that takes String,
  gets JSON Number
* [#3308](../../jackson-databind/issues/3308): `ObjectMapper.valueToTree()` fails when `DeserializationFeature.FAIL_ON_TRAILING_TOKENS` is enabled

### Changes, data formats

#### [Ion](../../jackson-dataformats-binary)

* [#302](../../jackson-dataformats-binary/issues/302): `IllegalArgumentException` in `IonParser.getEmbeddedObject()`

#### XML

* [#493](../../jackson-dataformat-xml/issues/493): SequenceWriter returns NPE when trying XML serialization

### Changes, Other modules

#### No-Ctor Deser

* [#155](../../jackson-modules-base/issues/155): Fix SPI metadata for `jackson-module-no-ctor-deser`
* [#159](../../jackson-modules-base/issues/159): NoCtorDeserModule missing - Do you mean NoCtorModule
