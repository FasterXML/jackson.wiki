[Jackson Version](Jackson-Releases) 2.17 was released on March 12, 2024.
One release candidate (2.17.0-rc1) was released prior to final 2.17.0.

This wiki page gives a list of links to all changes (with brief descriptions) that are included, as well as about original plans for bigger changes (and in some cases changes to plans, postponing).

## Status

Branch is open for patch releases: it is likely that at most one more patch may be released before branch is closed.

## Patches

* [2.17.1](Jackson-Release-2.17.1) (04-May-2024)
* [2.17.2](Jackson-Release-2.17.2) (05-Jul-2024)
* [2.17.3](Jackson-Release-2.17.3) (01-Nov-2024)
* [2.17.4](Jackson-Release-2.17.4) (not yet released)

## Documentation

### Articles, Blog posts

* [Jackson 2.17 released](https://medium.com/@cowtowncoder/jackson-2-17-released-cf2c72996f20)

## New Modules

### Jackson-jr extension(s)

A skeletal extension, `jackson-jr-extension-javatime` was added with initial support for just `java.time.LocalDateTime`:
the main goal is to have a place to add support for new types via contributions.
To use it, just register extension and support is enabled:

```java
    JSON json = JSON.builder()
        .register(new JacksonJrJavaTimeExtension())
        .build();
    String jsonString = json.asString(new ValueWithTime()); 
```


## Changes, compatibility

### Compatibility: platform requirements

#### Android

Same as [Jackson 2.16](Jackson-Release-2.16), SDK 26

#### JDK

Same as [Jackson 2.16](Jackson-Release-2.16)

## Changes, behavior

### Slightly stricter "stringified" numbers

In 2.17, JSON Strings like "07" (leading zeroes) will no longer be recognized as coercible numbers for things like `Enum` indexes.

-----

## Most Wanted features implemented

* [#437](../../jackson-databind/issues/437): Adds `DeserializationFeature.FAIL_ON_UNEXPECTED_VIEW_PROPERTIES`, enabling of which starts failing known properties that are not part of the active view

## Major focus areas, planned vs implemented

### Rewrite of Property Introspection (internal)

Was Not Started Yet (same old story...) during 2.17 development.

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

* [#242](../../jackson-annotations/issues/242): Allow `@JsonAnySetter` on `ElementType.PARAMETER` (for use on constructor parameters)

#### [Streaming](../../jackson-core)

* [#507](../../jackson-core/issues/507): Add `JsonWriteFeature.ESCAPE_FORWARD_SLASHES` to allow escaping of '/' for String values
* [#1117](../../jackson-core/issues/1117): Change default `RecylerPool` implementation to `newLockFreePool` (from `threadLocalPool`)
* [#1137](../../jackson-core/issues/1137): Improve detection of "is a NaN" to only consider explicit cases, not `double` overflow/underflow
* [#1145](../../jackson-core/issues/1145): `JsonPointer.appendProperty(String)` does not escape the property name
* [#1149](../../jackson-core/issues/1149): Add `JsonParser.getNumberTypeFP()`
* [#1157](../../jackson-core/pull/1157): Use fast parser (FDP) for large `BigDecimal`s (500+ chars)
* [#1169](../../jackson-core/pull/1169): `ArrayIndexOutOfBoundsException` for specific invalid content, with Reader-based parser
* [#1173](../../jackson-core/issues/1173): `JsonLocation` consistently off by one character for many invalid JSON parsing cases
* [#1179](../../jackson-core/pull/1179): Allow configuring `DefaultPrettyPrinter` separators for empty Arrays and Objects
* [#1186](../../jackson-core/pull/1186): `BufferRecycler` should avoid setting replacement if one already returned, bigger
* [#1195](../../jackson-core/issues/1195): Use `BufferRecycler` provided by output (`OutputStream`, `Writer`) object if available
* [#1202](../../jackson-core/issues/1202): Add `RecyclerPool.clear()` method for dropping all recycled instances
* [#1203](../../jackson-core/pull/1203): Faster division by 1000
* [#1207](../../jackson-core/issues/1207): JsonFactory.setStreamReadConstraints(StreamReadConstraints) fails to update "maxNameLength" for symbol tables
* [#1217](../../jackson-core/pull/1217): Optimize char comparison using bitwise OR
* [#1218](../../jackson-core/pull/1218): Simplify Unicode surrogate pair conversion for generation

#### [Databind](../../jackson-databind)

* [#437](../../jackson-databind/issues/437): Support throwing `MismatchedInputException` when deserializing properties that are not part of the view
* [#736](../../jackson-databind/issues/736): `MapperFeature.REQUIRE_SETTERS_FOR_GETTERS` has no effect
* [#2543](../../jackson-databind/issues/2543): Introspection includes delegating ctor's only parameter as a property in `BeanDescription`
* [#4160](../../jackson-databind/issues/4160): Deprecate `DefaultTyping.EVERYTHING` in `2.x` and remove in `3.0`
* [#4194](../../jackson-databind/issues/4194): Add `JsonNodeFeature.FAIL_ON_NAN_TO_BIG_DECIMAL_COERCION` option to fail on attempting to coerce `NaN` into `BigDecimal`
* [#4205](../../jackson-databind/issues/4205): Consider types in `sun.*` package(s) to be JDK (platform) types for purposes of handling
* [#4209](../../jackson-databind/issues/4209): Make `BeanDeserializerModifier`/`BeanSerializerModifier` implement `java.io.Serializable`
* [#4214](../../jackson-databind/issues/4214): `EnumSet` deserialization does not work when we activate default typing in `ObjectMapper`
* [#4248](../../jackson-databind/issues/4248): `ThrowableDeserializer` does not handle `null` well for `cause`
* [#4250](../../jackson-databind/issues/4250): Add input validation for `NumberDeserializers` deserializers for "stringified" FP numbers
* [#4262](../../jackson-databind/issues/4262): Improve handling of `null` insertion failure for `TreeSet`
* [#4263](../../jackson-databind/issues/4263): Change `ObjectArrayDeserializer` to use "generic" type parameter (`java.lang.Object`) to remove co-variant return type
* [#4299](../../jackson-databind/issues/4299): Some `Collection` and `Map` fallbacks don't work in GraalVM native image
* [#4327](../../jackson-databind/issues/4327): `@JsonAlias` not respected by polymorphic deduction
* [#4337](../../jackson-databind/issues/4337): `AtomicReference` serializer does not support `@JsonSerialize(contentConverter=...)`
* [#4364](../../jackson-databind/issues/4364): `@JsonProperty` and equivalents should merge with `AnnotationIntrospectorPair`
* [#4394](../../jackson-databind/issues/4394): Better Base64 support for `java.util.UUID`s
* [#4403](../../jackson-databind/issues/4403): Deserialization of unknown value for enums does not yield default enum value
* [#4416](../../jackson-databind/issues/4416): Deprecate `JsonNode.asText(String)`

### Changes, data formats

#### [Avro](../../jackson-dataformats-binary)

* [#449](../../jackson-dataformats-binary/issues/449): `IndexOutOfBoundsException` in `JacksonAvroParserImpl` for invalid input

#### [CBOR](../../jackson-dataformats-binary)

* [#451](../../jackson-dataformats-binary/issues/451): `IndexOutOfBoundsException` in `CBORParser` for invalid input
* [#458](../../jackson-dataformats-binary/issues/458): Unexpected NullPointerException in `CBORParser`
* [#464](../../jackson-dataformats-binary/issues/464): Unexpected `ArrayIndexOutOfBoundsException` in `CBORParser` for corrupt String value

#### [CSV](../../jackson-dataformats-text)

* [#45](../../jackson-dataformats-text/issues/45): Allow skipping ending line break (`CsvGenerator.Feature.WRITE_LINEFEED_AFTER_LAST_ROW`)

#### [Ion]

* [#251](../../jackson-dataformats-binary/issues/251): Unable to deserialize Object with unknown `Timestamp` field
* [#417](../../jackson-dataformats-binary/issues/417): `IonReader` classes contain assert statement which could throw unexpected `AssertionError`
* [#420](../../jackson-dataformats-binary/issues/420): `IndexOutOfBoundsException` thrown by `IonReader` implementations are not handled
* [#424](../../jackson-dataformats-binary/issues/424): `IonReader` throws `NullPointerException` for unchecked invalid data
* [#428](../../jackson-dataformats-binary/issues/428): `IonParser.getIntValue()` fails or does not handle value overflow checks
* [#432](../../jackson-dataformats-binary/issues/432): More methods from `IonReader` could throw an unexpected `AssertionError`
* [#434](../../jackson-dataformats-binary/issues/434): Unexpected `NullPointerException` thrown from `IonParser::getNumberType()`
* [#437](../../jackson-dataformats-binary/issues/437): `IonReader.next()` throws NPEs for some invalid content
* [#469](../../jackson-dataformats-binary/issues/469): IonReader.newBytes() throwing `NegativeArraySizeException`
* [#471](../../jackson-dataformats-binary/issues/471): `IonReader` throws `AssertionError` for Timestamp value
* [#473](../../jackson-dataformats-binary/issues/473): `IonReader.next()` throws `ArrayIndexOutOfBoundsException` for some corrupt content
* [#473](../../jackson-dataformats-binary/pull/482): Upgrade `ion-java` to 1.11.2 and remove handling of exceptions that are no longer leaked

#### [Protobuf]

* [#462](../../jackson-dataformats-binary/issues/462): `ProtobufParser.currentName()` returns wrong value at root level

#### [Smile]

* [#426](../../jackson-dataformats-binary/issues/426): `SmileParser` throws unexpected IOOBE for corrupt content

#### [XML](../../jackson-dataformat-xml)

* [#324](../../jackson-dataformat-xml/issues/324): Support use of `xsi:type` for polymorphic serialization (`ToXmlGenerator.Feature.AUTO_DETECT_XSI_TYPE`)
* [#618](../../jackson-dataformat-xml/issues/618): `ArrayIndexOutOfBoundsException` thrown for invalid ending XML string when using JDK default Stax XML parser
* [#631](../../jackson-dataformat-xml/issues/631): Add `XmlMapper.createGenerator(XMLStreamWriter)` and `XmlMapper.createParser(XMLStreamReader)` overloads
* [#634](../../jackson-dataformat-xml/issues/634): Support use of xsi:type for polymorphic deserialization (FromXmlParser.Feature.AUTO_DETECT_XSI_TYPE)
* [#637](../../jackson-dataformat-xml/issues/637): `JacksonXmlAnnotationIntrospector.findNamespace()` should properly merge namespace information
* [#643](../../jackson-dataformat-xml/issues/643): XML serialization of floating-point infinity is incompatible with JAXB and XML Schema

#### [YAML]

* [#454](../../jackson-dataformats-text/issues/454): Unexpected `NumberFormatException` in `YAMLParser`
* [#456](../../jackson-dataformats-text/issues/456):  Support max Read/Write nesting depth limits (`StreamReadConstraints`/ `StreamWriteConstraints`) for YAML
* [#465](../../jackson-dataformats-text/pull/465): YAML: consider starting `#` and ending `:` as quotable characters

### Changes, datatypes

#### [Java 8 date/time](../../jackson-modules-java8/)

* [#274](../../jackson-modules-java8/issues/274): Add 1-based `Month[De]serializer` enabled with `JavaTimeFeature.ONE_BASED_MONTHS` option

#### [Java 8 datatypes](../../jackson-modules-java8/)

* [#294](../../jackson-modules-java8/issues/294): `Optional` deserialization, serialization ignore `contentConverter`

#### Guava

* [#118](../../jackson-datatypes-collections/issues/118): Support `@JsonFormat(shape=STRING)` on `Range<T>`
* [#124](../../jackson-datatypes-collections/issues/124): Some deserializers throw unexpected `NullPointerException` when handling invalid input
* [#136](../../jackson-datatypes-collections/issues/136): Fix for failing Guava `Optional` test
* [#138](../../jackson-datatypes-collections/issues/138): `GuavaCollectionDeserializer` still throws NPE in some circumstances
* [#140](../../jackson-datatypes-collections/issues/140): `Cache` deserialization fails with NPE for `null` valued entries
* [#142](../../jackson-datatypes-collections/issues/142): `RangeSet` deserializer fails for content `null`s with NPE

### Changes, JVM Languages

#### [Kotlin](../../jackson-module-kotlin)

* [#727](../../jackson-module-kotlin/issues/727): Fixed overriding findCreatorAnnotation instead of hasCreatorAnnotation
* [#732](../../jackson-module-kotlin/issues/732): SequenceSerializer removed
* [#738](../../jackson-module-kotlin/issues/738): JacksonInject is now preferred over the default argument (fixes #722)
* [#740](../../jackson-module-kotlin/issues/740): Reduce conversion cache from Executable to KFunction. This will reduce memory usage efficiency and total memory consumption, but may result in a minor performance degradation in use cases where a large number of factory functions are used as JsonCreator.
* [#741](../../jackson-module-kotlin/issues/741): Changed to allow KotlinFeature to be set in the function that registers a KotlinModule. The `jacksonObjectMapper {}` and `registerKotlinModule {}` lambdas allow configuration for KotlinModule
* [#742](../../jackson-module-kotlin/issues/742): Minor performance improvements to NullToEmptyCollection/Map
* [#743](../../jackson-module-kotlin/issues/743): The handling of deserialization using vararg arguments has been improved to allow deserialization even when the input to the vararg argument is undefined. In addition, vararg arguments are now reported as non-required
* [#744](../../jackson-module-kotlin/issues/744): Functions that were already marked as deprecated, such as the primary constructor in KotlinModule and some functions in Builder, are scheduled for removal in 2.18 and their DeprecationLevel has been raised to Error. Hidden constructors that were left in for compatibility are also marked for removal. This PR also adds a hidden no-argument constructor to facilitate initialization from reflection.
* [#745](../../jackson-module-kotlin/issues/745): Modified isKotlinClass determination method
* [#746](../../jackson-module-kotlin/issues/746): The KotlinModule#serialVersionUID is set to private
* [#747](../../jackson-module-kotlin/issues/747): Improved performance related to KotlinModule initialization and setupModule. With this change, the KotlinModule initialization error when using Kotlin 1.4 or lower has been eliminated
* [#751](../../jackson-module-kotlin/issues/751): `KotlinModule#useKotlinPropertyNameForGetter` property was deprecated because it differed from the name of the `KotlinFeature`
* [#755](../../jackson-module-kotlin/issues/755): Changes in constructor invocation and argument management. This change degrades performance in cases where the constructor is called without default arguments, but improves performance in other cases
* [#758](../../jackson-module-kotlin/issues/758): Deprecated `SingletonSupport` and related properties to be consistent with `KotlinFeature.SingletonSupport`
* [#760](../../jackson-module-kotlin/issues/760): Caching is now applied to the entire parameter parsing process on Kotlin
* [#768](../../jackson-module-kotlin/issues/768): Added value class deserialization support

#### [Scala](../../jackson-module-scala)

* [#501](https://github.com/FasterXML/jackson-module-scala/issues/501): make Scala3 enum support part of DefaultScalaModule - and no longer require users to load a separate module
* [#666](https://github.com/FasterXML/jackson-module-scala/pull/666): Support deserialization of TreeSeqMap

### Changes, Providers

No changes to JAX-RS or Jakarta-RS providers.

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#7](../../jackson-jr/issues/7): Support deserialization of `int[]`
* [#25](../../jackson-jr/issues/25): Add support for single-int Constructors
* [#51](../../jackson-jr/issues/51): Duplicate key detection does not work for (simple) Trees
* [#78](../../jackson-jr/issues/78): Deserializes "null" to "0.0" for `java.lang.Double` (wrapper)
* [#93](../../jackson-jr/issues/93): Skip serialization of `groovy.lang.MetaClass` values to avoid `StackOverflowError`
* [#94](../../jackson-jr/issues/94): Support for serializing Java Records
* [#100](../../jackson-jr/issues/100): Add support for `java.time` (Java 8 date/time) types
* [#112](../../jackson-jr/issues/112): `overrideStandardValueWriter` only applied to first `java.nio.file.Path` valued field of bean
* [#116](../../jackson-jr/issues/116): Add read/write support for `java.nio.file.Path`
* [#131](../../jackson-jr/issues/131): Add mechanism for `JacksonJrExtension`s to access state of `JSON.Feature`s
