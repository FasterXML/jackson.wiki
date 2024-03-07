Upcoming patch version of [2.16](Jackson-Release-2.16), open for development as of January 2024.

Following fixes will be included in this patch release, in addition to fixes from [2.15.4](Jackson-Release-2.15.4).

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#4302](../../jackson-databind/issues/4302): Problem deserializing some type of Enums when using `PropertyNamingStrategy`
* [#4303](../../jackson-databind/issues/4303): `ObjectReader` is not serializable if it's configured for polymorphism
* [#4316](../../jackson-databind/issues/4316): NPE when deserializing `JsonAnySetter` in `Throwable`
* [#4355](../../jackson-databind/issues/4355): Jackson 2.16 fails attempting to obtain `ObjectWriter` for an `Enum` of which some value returns null from `toString()`
* [#4409](../../jackson-databind/issues/4409): Deserialization of enums with name defined with different cases leads to `InvalidDefinitionException`: Multiple fields representing property

### Changes, datatypes

#### [Java 8 date/time](../../jackson-modules-java8/datetime)

* [#296](../../jackson-modules-java8/issues/296): NPE when serializing a `LocalDate` or `LocalDateTime` using `AsDeductionTypeSerializer`

#### Guava

* [#145](../../jackson-datatypes-collections/issues/145): `GuavaOptionalDeserializer.getEmptyValue()` should not call itself recursively
