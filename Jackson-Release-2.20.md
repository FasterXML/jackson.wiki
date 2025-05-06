## Status

Branch is under development.

## Patches

No release yet

## Documentation

### Articles, Blog posts

-

## Changes, compatibility

### Compatibility: platform requirements

#### Android

Same as [Jackson 2.19](Jackson-Release-2.19), SDK 26

#### JDK

Same as [Jackson 2.19](Jackson-Release-2.19) -- mostly Java 8

#### Kotlin

Same as [Jackson 2.19](Jackson-Release-2.19)?

## Changes, behavior

None

-----

## Major focus area(s)

### Most wanted Features to implement

### Most wanted Features implemented

### Most wanted Features considered but not implemented

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

* [#291](../../jackson-annotations/pull/291): Add `optional` property for `@JacksonInject` to allow optionally injected values

#### [Streaming](../../jackson-core)

-

#### [Databind](../../jackson-databind)

* [#4136](../../jackson-databind/issues/4136): Drop deprecated (in 2.12) `PropertyNamingStrategy` implementations from 2.20
* [#5103](../../jackson-databind/issues/5103): Use `writeStartObject(Object forValue, int size)` for `ObjectNode` serialization

### Changes, data formats

#### CBOR

* [#137](../../jackson-dataformats-binary/issues/137): Allow exposing CBOR "undefined" value as `JsonToken.VALUE_EMBEDDED_OBJECT` (with embedded value of `null`)
* [#431](../../jackson-dataformats-binary/issues/431): Negative `BigInteger` values not encoded/decoded correctly

### Changes, other

-
