Patch version of [3.0](Jackson-Release-3.0), released on 21-Oct-2025.

Following fixes are included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

No changes.

#### [Databind](../../jackson-databind)

* [#5335](../../jackson-databind/issues/5335): JsonMapper to deserialize `Optional.empty()` instead of `null` in case of missing property (2.x compatibility)
* [#5340](../../jackson-databind/issues/5340): `DeserializationFeature.ACCEPT_FLOAT_AS_INT` not respected for byte/short when deserializing from JsonNode
* [#5344](../../jackson-databind/issues/5344): "Unexpected end-of-input" for `JsonParser.readValueAs()`
* [#5354](../../jackson-databind/issues/5354): jackson-databind 3.0.0 renders `callbacks` property from Spring CGLIB Proxy

### Changes, data formats

#### CBOR

* [#599](../../jackson-dataformats-binary/issues/599): Unable to deserialize stringref-enabled CBOR with ignored properties

## Changes, data types

### Guava

* [#195](../../jackson-datatypes-collections/issues/195): Add support for `RangeMap` class

### Changes, Providers

#### [JAX-RS Providers](../../jackson-jaxrs-providers)

* [#220](../../jackson-jaxrs-providers/issues/220): Fix ServiceLoader manifests due to 3.0 package changes

#### [Jakarta-RS Providers](../../jackson-jakarta-rs-providers)

* [#57](../../jackson-jakarta-rs-providers/issues/57): Fix ServiceLoader manifests due to 3.0 package changes

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#176](../../jackson-jr/issues/176): Cannot Deserialize JSON with `@JsonProperty`-annotated Record fields
