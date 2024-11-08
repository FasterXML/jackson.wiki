Patch version of [2.18](Jackson-Release-2.18), released October 28, 2024.

Following fixes are included in this patch release.

### Changes, core

#### [jackson-parent](../../jackson-parent)

* [#15](../../jackson-parent/issues/15): Add override to downgrade `moditect-maven-plugin` from 1.2.2 to 1.1.0 to work around Eclipse issues

#### [Streaming](../../jackson-core)

* [#1353](../../jackson-core/pull/1353): Use fastdoubleparser 1.0.90

#### [Databind](../../jackson-databind)

* [#4508](../../jackson-databind/issues/4508): Deserialized JsonAnySetter field in Kotlin data class is null
* [#4639](../../jackson-databind/issues/4639): `@JsonAnySetter` on field ignoring unrecognized properties if they are declared before the last recognized properties in JSON
* [#4718](../../jackson-databind/issues/4718): Should not fail on trying to serialize `java.time.DateTimeException`
* [#4724](../../jackson-databind/issues/4724): Deserialization behavior change with Records, `@JsonCreator` and `@JsonValue` between 2.17 and 2.18
* [#4727](../../jackson-databind/issues/4727): Eclipse having issues due`module-info` class "lost" on 2.18.0 jars
* [#4749](../../jackson-databind/pull/4749): Problem in `StdDelegatingSerializer#serializeWithType` where final serializer lookup was done on the pre-converted value when `_delegateSerializer` was `null`.
* [#4741](../../jackson-databind/issues/4741): When `Include.NON_DEFAULT` setting is used on POJO, empty values are not included in json if default is `null`
* [#4790](../../jackson-databind/pull/4790): Fix `@JsonAnySetter` issue with "setter" method (related to \#4639)

### Changes, data formats

#### [CBOR](../../jackson-dataformats-binary)

* [#518](../../jackson-dataformats-binary/pull/518): Should not read past end for CBOR string values

#### [YAML](../../jackson-dataformats-text)

* [#499](../../jackson-dataformats-text/pull/499): SnakeYAML upgrade to 2.3

### Changes, datatypes

#### [Java 8 date/time](../../jackson-modules-java8/)

* [#319](../../jackson-modules-java8/issues/319): `java.time.DateTimeException` serialization fails

### Changes, other

#### [Jackson jr](../../jackson-jr)

* [#167](../../jackson-jr/issues/167): Deserialization of record fails on constructor parameter ordering
