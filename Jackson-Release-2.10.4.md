Patch version of [2.10](Jackson-Release-2.10), not yet releasde.

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

[#605](../../jackson-core/issues/605): Handle case when system property access is restricted

#### [Databind](../../jackson-databind)

### Changes, data formats

#### [Properties](../../jackson-dataformats-text)

* [#179](../../jackson-dataformats-text/issues/179): `JavaPropsMapper` doesn't close the .properties file
properly after reading

#### [YAML](../../jackson-dataformats-text)

* [#182](../../jackson-dataformats-text/issues/182): Negative numbers not quoted correctly wrt `ALWAYS_QUOTE_NUMBERS_AS_STRINGS

### Changes, datatypes

#### [JSR-353](../../jackson-datatype-jsr353)

* [#16](../../jackson-datatype-jsr353/issues/16): Null being deserialized as null literal instead of JsonValue.NULL
