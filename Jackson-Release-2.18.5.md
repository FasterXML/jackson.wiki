Patch version of [2.18](Jackson-Release-2.18), under development as of October, 2025.

Following fixes will be included in this patch release.

(note: entries from [2.18.4.1](Jackson-Release-2.18.4.1) micro-patch are included here too)

### Changes, core

#### [Streaming](../../jackson-core)

* [#1433](../../jackson-core/issues/1433): `JsonParser#getNumberType()` throws `JsonParseException` when the current token is non-numeric instead of returning null
* [#1446](../../jackson-core/issues/1446): Invalid package reference to "java.lang.foreign" from `com.fasterxml.jackson.core:jackson-core` (from `FastDoubleParser`) [Android]

#### [Databind](../../jackson-databind)

-

### Changes, data formats

#### CBOR

* [#599](../../jackson-dataformats-binary/pull/599): (cbor) Unable to deserialize stringref-enabled CBOR with ignored properties

#### Ion

* [#623](../../jackson-dataformats-binary/pull/623): (ion) Upgrade `ion-java` dep to 1.11.11 (from 1.11.10)

### Changes, data types

#### Guava

* [#185](../../jackson-datatypes-collections/issues/185): `ACCEPT_SINGLE_VALUE_AS_ARRAY` doesn't work on Guava `ImmutableList`

#### Java 8 (Optional etc)

* [#372](../../jackson-modules-java8/issues/372): `java.util.Optional` deserialisation fails when using `TypeFactory.defaultInstance` for creating `JavaType` for `Optional<?>`
