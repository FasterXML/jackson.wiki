Patch version of [2.8](Jackson Release 2.8), not yet released as of July 2016.

Following fixes will be included.

### Changes, core

#### [Databind](../../jackson-databind/)

* [#1288](../../jackson-databind/issues/1288): Type id not exposed for `JsonTypeInfo.As.EXTERNAL_PROPERTY` even when `visible` set to `true`

### Changes, [JAX-RS](../../jackson-jaxrs-providers)

* [#87](../../jackson-jaxrs-providers/issues/87): `JacksonJaxbJsonProvider` should use the real "value.getClass()" to build the root type
