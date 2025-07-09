Patch version of [2.19](Jackson-Release-2.19), under development.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

-

#### [Databind](../../jackson-databind)

* [#5215](../../jackson-databind/issues/5215): `@JsonAnyGetter` serialization order change from 2.18.4 to 2.19.0
* [#5202](../../jackson-databind/pull/5202): `JsonSetter.contentNulls` ignored for `Object[]`, `String[]` and `Collection<String>`

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#198](../../jackson-jr/issues/198): No deserializer for `long[]` type
