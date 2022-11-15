Patch version of [2.14](Jackson-Release-2.14), under development as of November 2022.

Following fixes will be included in this patch release.

### Changes, core

#### [Databind](../../jackson-databind)

* [#3655](../../jackson-databind/issues/3655): `Enum` values can not be read from single-element array even with `DeserializationFeature.UNWRAP_SINGLE_VALUE_ARRAYS`
