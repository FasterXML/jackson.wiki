[Jackson Version](Jackson-Releases) 2.24 is under development as of November 7, 2026 

This wiki page gives a list of links to all changes (with brief descriptions) that will be included.

## Status

Version is under development (under branch `2.x`).

It will likely be designated as [Long-Term-Support (LTS)](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-13) since 2.21 is the previous LTS.

## Patches

No release yet

## Documentation

### Articles, Blog posts

-

## Changes, compatibility

#### Android

Same as [Jackson 2.23](Jackson-Release-2.23), SDK 26

#### JDK

Same as [Jackson 2.23](Jackson-Release-2.23); mostly Java 8, with some modules requiring later JDKs:

* `jackson-datatype-hibernate`: JDK 17 for some modules (Hibernate 7)
* `jackson-jakarta-providers`: JDK 11

#### Kotlin

Same as [Jackson 2.23](Jackson-Release-2.23)

### Compatibility: datatype modules

No changes.

## Changes, behavior

None.

-----

## Major focus area(s)

Maintenance (bug fixes).

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

* [#378](../../jackson-annotation/pull/378): Add `JsonFormat.Feature.FAIL_ON_DUPLICATE_SET_ELEMENTS`
* [#380](../../jackson-annotation/pull/380): Make `ObjectIdGenerator.IdKey` implement `Comparable`

#### [Streaming](../../jackson-core)

* [#1828](../../jackson-core/issues/1828): `JsonParser.getDecimalValue()` throws raw `NumberFormatException` for out-of-range exponent (instead of `StreamReadException`)
* [#1846](../../jackson-core/pull/1846): `FilteringParserDelegate` drops property name with `INCLUDE_NON_NULL`
* [#1905](../../jackson-core/pull/1905): Stale `currentToken()` in `FilteringParserDelegate` for empty Array/Object
* [#1911](../../jackson-core/issues/1911): `ByteArrayBuilder.release()` returns the overflow block to `BufferRecycler`, so the first block is reallocated on every use
* [#1914](../../jackson-core/issues/1914): `TextBuffer` gives a smaller segment back to the `BufferRecycler` after trimming trailing spaces

#### [Databind](../../jackson-databind)

* [#6177](../../jackson-databind/issues/6177): Add opt-in feature to fail on duplicate elements when deserializing JSON arrays into Set types
* [#6309](../../jackson-databind/issues/6309): NPE serializing an Enum whose `toString()` returns `null`
* [#6326](../../jackson-databind/issues/6326): NPE in `SerializationContext.findKeySerializer()` when `SerializerFactory.createKeySerializer()` returns `null`
* [#6443](../../jackson-databind/issues/6443): JDK deserialization of a `JsonNode` with a negative length prefix throws `NegativeArraySizeException` instead of an `IOException`
* [#6461](../../jackson-databind/issues/6461): `ReferenceTypeDeserializer` NPE when updating with a value deserializer whose `supportsUpdate()` returns `null` (the default)
* [#6463](../../jackson-databind/issues/6463): `TypeFactory.constructSpecializedType()` throws `IndexOutOfBoundsException` for a raw nested type argument in the subtype's supertype
* [#6493](../../jackson-databind/issues/6493): `FloatNode.canConvertToExactIntegral()` returns `false` for integral values outside of `int` range
* [#6515](../../jackson-databind/pull/6515): Make `JsonNode.at(JsonPointer)` iterative to avoid StackOverflowError on deep pointers
* [#6545](../../jackson-databind/pull/6545): Add `PolymorphicTypeValidator.isKnownSafeType()`, `BasicPolymorphicTypeValidator.Builder.allowIfSubTypeIsKnownSafe()`; make `DefaultBaseTypeLimitingValidator.UnsafeBaseTypes` public
* [#6543](../../jackson-databind/issues/6543): `InnerClassProperty.deserializeAndSet` leaves non-object tokens unconsumed: silently truncates outer bean in 2.x and throws `MismatchedInputException` blaming outer class in 3.x
* [#6648](../../jackson-databind/issues/6648): `RawValue` wrapping a `String` writes nothing under polymorphic typing, producing invalid JSON
* [#6651](../../jackson-databind/issues/6651): Merging duplicate properties into a `List` loses an earlier `null` value (`UntypedObjectDeserializerNR`)
* [#6652](../../jackson-databind/issues/6652): Integral input uses the delegating creator even when a `long` creator exists
* [#6653](../../jackson-databind/issues/6653): `ORDER_MAP_ENTRIES_BY_KEYS` fails with NPE for a `null` key in a non-`HashMap` map
* [#6654](../../jackson-databind/issues/6654): `ClassUtil.getRootCause()` loops forever on an exception cause cycle
* [#6656](../../jackson-databind/issues/6656): `NamedType.setName()` leaves the cached `hashCode` stale, breaking the `equals`/`hashCode` contract
* [#6682](../../jackson-databind/pull/6682): Apply type ids, filters and inclusion to `null`-keyed Map entry with `ORDER_MAP_ENTRIES_BY_KEYS`

### Changes, data types

#### org.json

* [#105](../../jackson-datatypes-misc/issues/105): Bump `org.json:json` dependency to latest, `20260814`

### Changes, data formats

#### Avro

* [#908](../../jackson-dataformats-binary/issues/908): `AvroSchemaHelper.getFullName()` probes for nested classes with different ClassLoader than databind uses to load them
* [#920](../../jackson-dataformats-binary/issues/920): Avro schema type ids can make `AvroMapper` instantiate any class on classpath for "untyped" (`java.lang.Object`) values

#### CSV

* [#795](../../jackson-dataformats-text/pull/795): Add `CsvSchema.withMaxColumns(int)` to make header column limit configurable
* [#814](../../jackson-dataformats-text/issues/814): `CsvParser` does not return its `BufferRecycler` to the pool after reaching end-of-input

#### YAML

* [#829](../../jackson-dataformats-text/issues/829): `YAMLAnchorReplayingParser` resolves aliases against anchors of earlier documents
* [#834](../../jackson-dataformats-text/pull/834): Allow configuring limits of `YAMLAnchorReplayingParser` via `YAMLAnchorReplayingFactory.builder()` 

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#226](../../jackson-jr/issues/226): Reading `List<int[]>` or `int[][]` fails on `null` elements, misleading error for scalar elements
* [#229](../../jackson-jr/issues/229): `JSON.beanFrom(Map.class, ...)` fails with `IndexOutOfBoundsException`
* [#237](../../jackson-jr/pull/237): Read null Byte/Short/Character as `null`, reject out-of-range byte/short
