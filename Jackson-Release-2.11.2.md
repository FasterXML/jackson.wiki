Patch version of [2.11](Jackson-Release-2.11), not yet released (June 2020).

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#2783](../../jackson-databind/issues/2783): Parser/Generator features not set when using `ObjectMapper.createParser()`, `createGenerator()`
* [#2785](../../jackson-databind/issues/2785): Polymorphic subtypes not registering on copied ObjectMapper (2.11.1)
* [#2789](../../jackson-databind/issues/2789): Failure to read `AnnotatedField` value in Jackson 2.11
* [#2796](../../jackson-databind/issues/2796): `TypeFactory.constructType()` does not take `TypeBindings` correctly

### Changes, datatypes

#### [Hibernate](../../jackson-datatype-hibernate)

* [#97](../../jackson-datatype-hibernate/issues/97): `@JsonUnwrapped` fails for HibernateProxy instances
