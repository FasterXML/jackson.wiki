Patch version of [2.18](Jackson-Release-2.18), under development.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* None yet

#### [Databind](../../jackson-databind)

* None yet

### Changes, data types

#### [Java 8 Date/Time](../../jackson-modules-java8)

* [#333](../../jackson-modules-java8/issues/333): `ZonedDateTime` serialization with `@JsonFormat.pattern` never uses it while `WRITE_DATES_WITH_ZONE_ID` enabled
