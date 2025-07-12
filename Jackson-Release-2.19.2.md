Patch version of [2.19](Jackson-Release-2.19), under development.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

-

#### [Databind](../../jackson-databind)

* [#5215](../../jackson-databind/issues/5215): `@JsonAnyGetter` serialization order change from 2.18.4 to 2.19.0
* [#5202](../../jackson-databind/pull/5202): `JsonSetter.contentNulls` ignored for `Object[]`, `String[]` and `Collection<String>`

### Changes, Providers

#### [JAX-RS Providers](../../jackson-jaxrs-providers)

* (see issue [#54] for Jakarta-RS providers) `UTF8JsonGenerator` copies the static singleton of DEFAULT_PRETTY_PRINTER, then uses it during the JSON serialization.

#### [Jakarta-RS Providers](../../jackson-jakarta-rs-providers)

* [#54](../../jackson-jakarta-rs-providers/issues/54): `UTF8JsonGenerator` copies the static singleton of DEFAULT_PRETTY_PRINTER, then uses it during the JSON serialization.

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#198](../../jackson-jr/issues/198): No deserializer for `long[]` type
