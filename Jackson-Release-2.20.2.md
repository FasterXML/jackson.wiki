Patch version of [2.20](Jackson-Release-2.20), released January 19, 2026.
Planned to be the last patch for 2.20 branch (branch closing).

Following fixes are included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#5393](../../jackson-databind/issues/5393): `@JsonAnyGetter` property gets included in generated schema since 2.19.0
* [#5537](../../jackson-databind/pull/5537): Add missing `@JsonIdentityInfo` handling for implicit `Collection`s with `DeserializationFeature.ACCEPT_SINGLE_VALUE_AS_ARRAY`

### Changes, data formats

#### CBOR

* [#640](../../jackson-dataformats-binary/issues/640): CBOR throws ArrayIndexOutOfBoundsException with long ASCII text
