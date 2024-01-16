Upcoming patch version of [2.16](Jackson-Release-2.16), open for development as of January 2024.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#4302](../../jackson-databind/issues/4302): Problem deserializing some type of Enums when using `PropertyNamingStrategy`
* [#4303](../../jackson-databind/issues/4303): `ObjectReader` is not serializable if it's configured for polymorphism
* [#4316](../../jackson-databind/issues/4316): NPE when deserializing `JsonAnySetter` in `Throwable`

### Changes, datatypes

#### [Java 8 date/time](../../jackson-modules-java8/datetime)

* [#296](../../jackson-modules-java8/issues/296): NPE when serializing a `LocalDate` or `LocalDateTime` using `AsDeductionTypeSerializer`
