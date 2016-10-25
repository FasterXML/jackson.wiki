Patch version of [2.8](Jackson Release 2.8), not yet released (as of Oct 14, 2016).

Following fixes are to be included.

### Changes, core

#### [Databind](../../jackson-databind/)

* [#1417](../../jackson-databind/issues/1417): Further issues with `@JsonInclude` with `NON_DEFAULT`

### Changes, data formats

#### [CBOR](../../jackson-dataformats-binary)

* [#31](../../jackson-dataformats-binary/issues/31): Exception serializing `double[][]`

### Changes, [JAX-RS](../../jackson-jaxrs-providers)

* [#91](../../jackson-jaxrs-providers/issues/91): Implemented dynamic selection of `NoContentException` to try to
support JAX-RS 1.x

### Changes, other modules

#### [JSON Schema](../../jackson-module-jsonSchema)

* [#117](../../jackson-module-jsonSchema/issues/117): Deserialisation of enums does not respect ordering
