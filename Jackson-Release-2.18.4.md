Patch version of [2.18](Jackson-Release-2.18), under development.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

-

#### [Databind](../../jackson-databind)

* [#5049](../../jackson-databind/issues/5049): Duplicate creator property "b" (index 0 vs 1) on simple java record
* [#4628](../../jackson-databind/issues/4628): `@JsonIgnore` and `@JsonProperty.access=READ_ONLY` on Record property ignored for deserialization

### Changes, data formats

#### Ion

* `ion-java` dependency to `1.11.10` (from `1.11.9`)

#### Protobuf

* [#584](../../jackson-dataformats-binary/issues/584): Missing `JsonToken.END_OBJECT` for nested Protobuf Objects

### Changes, datatypes

#### [Java 8 Date/Time](../../jackson-modules-java8)

* [#291](../../jackson-modules-java8/issues/291): `InstantDeserializer` fails to parse negative numeric timestamp strings for pre-1970 values

#### [Joda](../../jackson-datatype-joda/)

* [#160](../../jackson-datatype-joda/issues/160): Cannot serialize `org.joda.time.Days`
* [#162](../../jackson-datatype-joda/issues/162): Cannot serialize `org.joda.time.Hours`/`Minutes`/`Seconds`/`Months`/`Years`/`Weeks`

### Changes, JVM Languages

#### [Kotlin](../../jackson-module-kotlin)

* [#923](../../jackson-module-kotlin/pull/923): Fixed a problem where the result of processing `hasRequiredMarker ` by a `KotlinModule` would also apply to classes defined in `Java` when `NullToEmptyCollection` or `NullToEmptyMap` was enabled.
