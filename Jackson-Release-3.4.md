[Jackson Version](Jackson-Releases) 3.4 is under development as of November, 2026.

This wiki page gives a list of links to all changes (with brief descriptions) that will be included.

## Status

Version is under development (under branch `3.x`).

It will likely be designated as [Long-Term-Support (LTS)](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-13) since 3.1 is the previous LTS.

## Patches

No release yet.

## Documentation

### Articles, Blog posts

-

## New Modules

None

## Changes, compatibility

### Android

SDK 34 for all components (since [Jackson 3.3](Jackson-Release-3.3)).
Verified by "Animal Sniffer" plug-in.

### JDK

Same as [Jackson 3.3](Jackson-Release-3.3); Java 17, except for:

* JDK 25 for [jackson-module-blackbird]

### Kotlin

Minimum supported Kotlin same as [Jackson 3.3](Jackson-Release-3.3): 2.2.

### Compatibility:modules

No changes.

## Changes, behavior

* [databind#6553](../../jackson-databind/issues/6553): Add new `ObjectMapper` configuration for `Locale` used for property names (instead of existing `Locale` configuration for values); defaults `Locale.ROOT`
    * Affects capitalization of property names with "Turkish i"s

-----

## Major focus area(s)

Fixes?

### Most wanted Issues resolved

Issues with at least 5 thumbs-ups that were resolved in this version:

* [databind#1591](../../jackson-databind/issues/1591): Add `convertValue()` method to `ObjectReader`

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

No separate 3.x versions released, will use [jackson-annotations 2.24](Jackson-Release-2.24).

#### [Streaming](../../jackson-core)

* [#1158](../../jackson-core/issues/1158): Allow suppresion of source information in exception messages
* [#1761](../../jackson-core/issues/1761): `UTF8DataInputJsonParser` reports end-of-input as `JacksonIOException` instead of `UnexpectedEndOfInputException`
* [#1827](../../jackson-core/issues/1827): Custom `CharacterEscapes` drop escaping of non-default `quoteChar`
* [#1831](../../jackson-core/pull/1831): Non-blocking parser accepts `}` after `:` or `,` at a feed boundary
* [#1833](../../jackson-core/issues/1833): With `StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` disabled (default), 3.x error locations lose line/column for textual input
* [#1837](../../jackson-core/pull/1837): Enforce `maxStringLength` in `JsonParser.getStringCharacters()`
* [#1844](../../jackson-core/issues/1844): Reduce initial buffer allocation for small Base64 inputs
* [#1849](../../jackson-core/issues/1849): Non-blocking parser rejects keyword literal immediately followed by `[` or `{`
* [#1857](../../jackson-core/pull/1857): XJBWriter: short-decimal fast path for doubles, jeaiii/SWAR digit writing
* [#1861](../../jackson-core/issues/1861): Non-blocking parser returns NOT_AVAILABLE after endOfInput() for content ending mid-token
* [#1862](../../jackson-core/pull/1862): Honor `ALLOW_RS_CONTROL_CHAR` wherever TAB is allowed
* [#1867](../../jackson-core/issues/1867): `JsonGeneratorDelegate` does not delegate `writeRawValue(SerializableString)`, `copyCurrentXxxExact()`, `writeBinary()` methods
* [#1869](../../jackson-core/issues/1869): `JsonParserDelegate` does not delegate `releaseBuffered()`
* [#1925](../../jackson-core/pull/1925): Fix `long` range check for floating-point values at 2^63
* [#1934](../../jackson-core/issues/1934): `JsonParser.getDecimalValue()` fails for hex integer after `getDoubleValue()`/`getFloatValue()`

#### [Databind](../../jackson-databind)

* [#1591](../../jackson-databind/issues/1591): Add `convertValue()` method to `ObjectReader`
* [#3288](../../jackson-databind/issues/3288): Inner classes that get their generic information from an outer class lose type information
* [#5742](../../jackson-databind/issues/5742): `JsonSetter.contentNulls` propagates unexpectedly into nested structures
* [#6164](../../jackson-databind/issues/6164): `@JsonCreator` for Enums converts value to `String` even if it is not
* [#6177](../../jackson-databind/issues/6177): Add opt-in feature to fail on duplicate elements when deserializing JSON arrays into Set types
* [#6201](../../jackson-databind/issues/6201): `@JacksonInject(useInput = OptBoolean.FALSE)` ignored for Field and Setter properties
* [#6247](../../jackson-databind/issues/6247): `ACCEPT_CASE_INSENSITIVE_PROPERTIES` not applied to `@JsonUnwrapped` properties
* [#6260](../../jackson-databind/issues/6260): Support `@JsonView` for `@JsonAnySetter` deserialization
* [#6264](../../jackson-databind/issues/6264): `@JsonIgnoreProperties` / `@JsonIncludeProperties` not honored on `@JsonAnySetter` properties
* [#6276](../../jackson-databind/pull/6276): Honor `@JsonApplyView` for unwrapped and any-getter properties
* [#6299](../../jackson-databind/issues/6299): Malformed JSON (or failure) for a single-element container whose only element is filtered with `APPLY_JSON_INCLUDE_FOR_CONTAINERS` + `WRITE_SINGLE_ELEM_ARRAYS_UNWRAPPED`
* [#6303](../../jackson-databind/issues/6303): `IllegalArgumentException` thrown by a setter is reported as a type mismatch ("Problem deserializing property ... expected type ... actual type")
* [#6361](../../jackson-databind/issues/6361): `@JsonIgnoreType` not honored for Creator properties (including Record components)
* [#6392](../../jackson-databind/issues/6392): `JsonValueSerializer` re-resolves serializer for every dynamically typed `@JsonValue` result, filling its cache with duplicates
* [#6395](../../jackson-databind/issues/6395): `StdConvertingSerializer` looks up and contextualizes delegate serializer for every value when converter output type is dynamic
* [#6397](../../jackson-databind/issues/6397): `@JsonFormat(shape = ARRAY)` builder with `@JsonCreator` silently loses buffered property if builder is immutable
* [#6413](../../jackson-databind/issues/6413): Consolidate "effective input names" for `@JsonUnwrapped` properties (include polymorphic type id) instead of special-casing in `UnwrappedPropertyHandler`
* [#6430](../../jackson-databind/pull/6430): Treat `null` `AnnotationIntrospector` as "no introspection" instead of failing with NPE
* [#6445](../../jackson-databind/issues/6445): `@JsonMerge` does not work properly for `EnumMap`
* [#6447](../../jackson-databind/issues/6447): `EnumSet` serializers re-resolved for every value: dynamic serializer maps never hit for `EnumSet` subclasses
* [#6449](../../jackson-databind/issues/6449): Add lookup-then-resolve helper for dynamic serializers in `StdDynamicSerializer`/`StdContainerSerializer`
* [#6455](../../jackson-databind/pull/6455): `@JsonSerialize(contentUsing)` on `Collection<String>` drops content `@JsonInclude` and `@JsonFormat` settings
* [#6457](../../jackson-databind/issues/6457): Add `JacksonModule.canAutoRegister()` to allow modules to opt out of auto-registration
* [#6469](../../jackson-databind/issues/6469): `POJONode.asDecimalOpt()` throws NPE for a wrapped NaN (and `asDecimal()` variants return `null`)
* [#6474](../../jackson-databind/issues/6474): `POJONode.asBigInteger()` returns wrong values for wrapped NaN, infinities and out-of-`long`-range doubles
* [#6475](../../jackson-databind/issues/6475): `POJONode.asDouble()` fails for a wrapped `Float.NaN` (but not `Double.NaN`)
* [#6476](../../jackson-databind/issues/6476): `POJONode.asDecimal()` loses precision for wrapped `AtomicLong` (and other integral `Number`s that are not boxed primitives)
* [#6499](../../jackson-databind/issues/6499): `@JsonSetter(contentNulls)` on `Map.Entry` property not applied to entry value, but propagates into nested container value
* [#6516](../../jackson-databind/issues/6516): Reading/writing `java.time` values in default ISO-8601 form is dominated by `DateTimeFormatter` cost
* [#6517](../../jackson-databind/issues/6517): `@JsonFormat` on `@JsonValue` accessor ignored when accessor has explicit serializer (`@JsonSerialize(using=...)`)
* [#6519](../../jackson-databind/issues/6519): `@JsonValue` value serializer no longer sees enclosing property (regression in 3.3.0)
* [#6520](../../jackson-databind/issues/6520): `SequenceWriter.close()` skips closing its owned generator if `writeEndArray()` fails
* [#6526](../../jackson-databind/pull/6526): Decode `UUID` values directly from parser text buffer (avoid intermediate `String`)
* [#6527](../../jackson-databind/pull/6527): Optimize `StdDateFormat` (`java.util.Date`, `Calendar`) reading and writing of common ISO-8601 forms
* [#6534](../../jackson-databind/issues/6534): `DateTimeFeature.WRITE_UTC_AS_OFFSET` is ignored by `DateTimeSerializerBase.createContextual` when `@JsonFormat(shape = STRING)` / `locale` / `timezone` is set
* [#6535](../../jackson-databind/issues/6535): `JsonValueSerializer.serializeWithType` degrades `@JsonTypeInfo(include = As.PROPERTY)` to `As.WRAPPER_ARRAY` for non-final `@JsonValue` types since 3.0.0
* [#6537](../../jackson-databind/issues/6537): `StackOverflowError` during `createContextual` for cyclic `@JsonValue` types
* [#6540](../../jackson-databind/pull/6540): Make `DefaultBaseTypeLimitingValidator.UnsafeBaseTypes` public (was private)
* [#6541](../../jackson-databind/pull/6541): Add `PolymorphicTypeValidator.isKnownSafeType()` and `BasicPolymorphicTypeValidator.Builder.allowIfSubTypeIsKnownSafe()`
* [#6542](../../jackson-databind/issues/6542): `ThrowableDeserializer` drops pre-`"message"` properties (`stackTrace`, `cause`, etc.) on duplicate `"message"` since 3.0.0
* [#6544](../../jackson-databind/issues/6544): `BasicPolymorphicTypeValidator` with any `allowIf...()` rule is not JDK serializable
* [#6553](../../jackson-databind/issues/6553): Add `ObjectMapper` configuration for `Locale` used for property names (`_configMapperPropertyNameLocale`), default `Locale.ROOT`
* [#6555](../../jackson-databind/pull/6555): Prefer more specific return type in `AnnotatedMethodCollector`
* [#6558](../../jackson-databind/issues/6558): Inconsistent `get{Byte,Short,Int,Long,BigInteger}Value()` behavior on fractional `VALUE_NUMBER_FLOAT` between `TreeTraversingParser`, other `JsonParser` implementations, and `JsonParser` Javadoc
* [#6643](../../jackson-databind/pull/6643): Add `BeanPropertyWriter` accessors for applied view, null serializer and suppressable value
* [#6646](../../jackson-databind/pull/6646): Reduce stack frames for buffered polymorphic replay; add `DeserializationContext.deserializeWithParser()`
* [#6650](../../jackson-databind/issues/6650): `LocalDateTime` array with a negative fraction wraps to a large positive nanosecond value
* [#6655](../../jackson-databind/issues/6655): `TokenBuffer.writeBinary(byte[], offset, len)` zero-pads when `offset + len` exceeds the array
* [#6677](../../jackson-databind/pull/6677): Fix `TokenBuffer` handling of floating-point values near `Long.MAX_VALUE`
* [#6695](../../jackson-databind/issues/6695): Unify handling of injectable accessors (`@JacksonInject` annotated Fields, Methods) with regular property definitions, accessors
* [#6702](../../jackson-databind/pull/6702): Inject value for Field/Setter with `@JacksonInject(useInput=TRUE)` if no input; use property definition for Creator injection
* [#6712](../../jackson-databind/pull/6712): Reuse `StdDeserializer` helper methods from sub-classes; fail on nested Arrays when unwrapping single values
* [#6713](../../jackson-databind/pull/6713): Reuse `StdSerializer` helper methods from sub-classes; unify content inclusion handling
* [#6714](../../jackson-databind/pull/6714): Only suppress nulls and absent reference values with content `NON_ABSENT` for Collections, arrays

### Changes, data formats

#### Avro

* [#340](../../jackson-dataformats-binary/issues/340): Support Avro "single-object encoding" decoding with `AvroReadFeature.READ_SINGLE_OBJECT_ENCODING`
* [#920](../../jackson-dataformats-binary/issues/920): Avro schema type ids can make `AvroMapper` instantiate any class on classpath for "untyped" (`java.lang.Object`) values
* [#922](../../jackson-dataformats-binary/pull/922): Resolve Avro type ids once; consult `DeserializationProblemHandler` for unknown type ids

#### CSV

* [#778](../../jackson-dataformats-text/pull/778): `CsvEncoder`: always quote leading `#` in first column with comments
* [#792](../../jackson-dataformats-text/pull/792): Honor `StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` for CSV, YAML, TOML locations
* [#820](../../jackson-dataformats-text/issues/820): `CsvParser` does not close itself (or release its `BufferRecycler`) at end-of-input
* [#823](../../jackson-dataformats-text/issues/823): Duplicate CSV header columns not detected when `CASE_INSENSITIVE_HEADERS` resolves them to the same schema column

#### Properties

* [#798](../../jackson-dataformats-text/issues/798): `JavaPropsGenerator` does not escape path separator in property names, so output with `pathSeparatorEscapeChar` does not read back
* [#813](../../jackson-dataformats-text/pull/813): `JPropPathSplitter`: honor schema prefix for all splitter types
* [#828](../../jackson-dataformats-text/pull/828): TOML/Properties: escape or reject text given to `writeNumber(String)`

#### TOML

* [#792](../../jackson-dataformats-text/pull/792): Honor `StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` for CSV, YAML, TOML locations
* [#828](../../jackson-dataformats-text/pull/828): TOML/Properties: escape or reject text given to `writeNumber(String)`

#### XML

* [#938](../../jackson-dataformat-xml/pull/938): Honor `StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` for XML locations

#### YAML

* [#792](../../jackson-dataformats-text/pull/792): Honor `StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` for CSV, YAML, TOML locations

### Changes, data types

#### Guava

* [#246](../../jackson-datatypes-collections/issues/246): Guava `RangeMap` cannot be deserialized as `Object` with default typing (no key deserializer for `Comparable`)

#### [Joda](../../jackson-datatype-joda)

* [#220](../../jackson-datatype-joda/issues/220): `@JsonFormat(pattern)` drops format time zone, making `DateTime`/`Instant` (de)serialization depend on JVM default zone
* [#223](../../jackson-datatype-joda/issues/223): `@JsonFormat(locale)` equal to JVM default locale is not treated as explicit, gets replaced by context locale
* [#225](../../jackson-datatype-joda/pull/225): Reject empty Map key instead of deserializing it as a null key

#### org.json

* [#105](../../jackson-datatypes-misc/issues/105): Bump `org.json:json` dependency to latest, `20260814`

### Changes, Other modules

#### Blackbird

* [#412](../../jackson-modules-base/issues/412): Record read that fails on an absent component asks an earlier absent-value provider twice
