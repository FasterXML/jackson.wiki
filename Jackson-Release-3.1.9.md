Patch version of [3.1](Jackson-Release-3.1), under development as of October 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None

#### [Databind](../../jackson-databind)

None

### Changes, data types

#### [Joda](../../jackson-datatype-joda)

* [#191](../../jackson-datatype-joda/pull/191): Reject malformed zone id suffix in `DateTimeDeserializer`
* [#192](../../jackson-datatype-joda/pull/192): Resolve `LocalTime` timestamps with the configured time zone
* [#193](../../jackson-datatype-joda/pull/193): Reject partial `LocalDateTime` array instead of returning null
* [#194](../../jackson-datatype-joda/pull/194): Fix timestamp time zone resolution (explicit zone equal to JVM default; `ADJUST_DATES_TO_CONTEXT_TIME_ZONE`)
* [#195](../../jackson-datatype-joda/issues/195): Invalid String values for `LocalDate`/`LocalDateTime`/`LocalTime`/`DateTime` fail with raw Joda `IllegalArgumentException`
* [#197](../../jackson-datatype-joda/issues/197): `DateTimeZoneDeserializer` leaks raw `NumberFormatException` for out-of-`int`-range timestamp String
* [#199](../../jackson-datatype-joda/pull/199): Reject timestamp that overflows zone offset in Local* deserializers
* [#200](../../jackson-datatype-joda/pull/200): Reject overflowing period in `IntervalDeserializer` instead of leaking `ArithmeticException`

