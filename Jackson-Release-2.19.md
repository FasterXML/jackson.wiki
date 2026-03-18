[Jackson Version](Jackson-Releases) 2.19 was released on April 24, 2025.
One release candidate (2.19.0-rc2) was released prior to final 2.19.0.

This wiki page gives a list of links to all changes (with brief descriptions) that were included, as well as about original plans for bigger changes (and in some cases changes to plans, postponing).

## Status

Branch is closed since it is not a [Long-Term-Support (LTS)](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-13) version: no more patch releases planned (but as usual, micro-patches possible)

## Patches

* [2.19.1](Jackson-Release-2.19.1) (13-Jun-2025)
* [2.19.2](Jackson-Release-2.19.2) (18-Jul-2025)
* [2.19.3](Jackson-Release-2.19.3) (BROKEN, do not use)
* [2.19.4](Jackson-Release-2.19.4) (29-Oct-2025)
* [2.19.5](Jackson-Release-2.19.5) (not yet released)

## Documentation

### Articles, Blog posts

* [Waiting for Jackson 2.19.0](https://medium.com/p/e2af6bbad369)

## New Modules

### Javax.money datatype support

Two new datatype modules added in [jackson-datatypes-misc](../../jackson-datatypes-misc):

* `jackson-datatype-javax-money`: support for basic [Java Money (JSR-354)](https://javamoney.github.io/) datatypes
* `jackson-datatype-moneta`: support for extended Java Money datatypes [JSR-354 RI, Moneta](https://github.com/JavaMoney/jsr354-ri) offers

## Changes, compatibility

### Compatibility: platform requirements

#### Android

Same as [Jackson 2.18](Jackson-Release-2.18), SDK 26

#### JDK

Same as [Jackson 2.18](Jackson-Release-2.18) -- mostly Java 8

#### Kotlin

Same as [Jackson 2.18](Jackson-Release-2.18)?

## Changes, behavior

### JsonPointer

* Handling of "orphan" tildes (`~` not part of `~0` or `~1` escape sequence) changed:
    * [#1361](../../jackson-core/issues/1361): `JsonPointer` parsing of '~' not followed by "0" or "1" unexpected
    * NOTE: use of such "orphan" tildes is not (well) covered by JSON Pointer specs so expected handling is not defined.
    * Old behavior used `~` as "general escape", i.e. skipped `~` and included following character
    * New behavior feels more expected: unpaired `~` will simply be included as-is

-----

## Major focus area(s)

### Most wanted Features implemented

* [#1467](../../jackson-databind/issues/1467): Support `@JsonUnwrapped` with `@JsonCreator`
* [#2287](../../jackson-databind/issues/2287): Allow overriding of FAIL_ON_MISSING_CREATOR_PROPERTIES / honor `@JsonProperty(required = false)`
    * actual fix via [#5020](../../jackson-databind/issues/5020) see below

### Most wanted Features considered but not implemented

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

* [#280](../../jackson-annotations/issues/280): Minor change to `module-info.java`: use "open module"
* [#281](../../jackson-annotations/pull/281): [gradle-module-metadata-maven-plugin] update to version 1.0
* [#284](../../jackson-annotations/issues/284): Add `OptBoolean` valued `@JsonProperty.isRequired` to (eventually) replace `@JsonProperty.required`

#### [Streaming](../../jackson-core)

* [#633](../../jackson-core/issues/633): Allow skipping `RS` CTRL-CHAR to support JSON Text Sequences
* [#1144](../../jackson-core/issues/1144): `FilteringParserDelegate` can go into an infinite loop if underlying parser is non-blocking
* [#1328](../../jackson-core/issues/1328): Optimize handling of `JsonPointer.head()`
* [#1356](../../jackson-core/pull/1356): Make `JsonGenerator::writeTypePrefix` method to not write a `WRAPPER_ARRAY` when `typeIdDef.id == null`
* [#1361](../../jackson-core/issues/1361): `JsonPointer` parsing of '~' not followed by "0" or "1" unexpected
* [#1394](../../jackson-core/issues/1394): Wrong/misleading error for "extra" close token (`]` or `}`) when at root level
* [#1407](../../jackson-core/issues/1407): [gradle-module-metadata-maven-plugin] update to version 1.0
* [#1412](../../jackson-core/issues/1412): More cases of Non-blocking parser reporting incorrect locations when fed with non-zero offset
* [#1421](../../jackson-core/issues/1421): Make `JsonReadContext` non-final

#### [Databind](../../jackson-databind)

* [#917](../../jackson-databind/issues/917): Unable to have two `@JsonUnwrapped` annotated object of same type within one constructor
* [#1467](../../jackson-databind/issues/1467): Support `@JsonUnwrapped` with `@JsonCreator`
* [#2145](../../jackson-databind/issues/2145): Add `JsonNode.optional(String name)` and `optional(int index)` methods
* [#2461](../../jackson-databind/issues/2461): Nested `@JsonUnwrapped` property names not correctly handled
* [#2951](../../jackson-databind/issues/2951): Allow inverting `@JsonProperty(access=)` with `MapperFeature.INVERSE_READ_WRITE_ACCESS` to work differently on server and client side
* [#3343](../../jackson-databind/issues/3343): Allow BeanPropertyWriter Sub-classes to Override `get()` (remove `final`)
* [#4388](../../jackson-databind/issues/4388): Allow using `@JsonPropertyOrder` with "any" (`@JsonAnyGetter`)  properties
* [#4533](../../jackson-databind/issues/4533): Add `MapperFeature.REQUIRE_HANDLERS_FOR_JAVA8_TIMES` to disable the "Java 8 date/time XYZ not supported by default" error
* [#4650](../../jackson-databind/issues/4650): `PrimitiveArrayDeserializers` should deal with single String value if `DeserializationFeature.ACCEPT_SINGLE_VALUE_AS_ARRAY` enabled
* [#4674](../../jackson-databind/issues/4674): Allow setting global enum naming strategy similar to property naming strategy
* [#4676](../../jackson-databind/issues/4676): Support other enum naming strategies than camelCase
* [#4680](../../jackson-databind/issues/4680): Custom key deserialiser registered for `Object.class` in nested Map object is ignored when Map key type not defined
* [#4771](../../jackson-databind/issues/4771): `QName` (de)serialization ignores prefix
* [#4772](../../jackson-databind/issues/4772): Serialization and deserialization issue of sub-types used with `JsonTypeInfo.Id.DEDUCTION` where sub-types are Object and Array
* [#4773](../../jackson-databind/issues/4773): `SerializationFeature.ORDER_MAP_ENTRIES_BY_KEYS` should not apply to Maps with uncomparable keys
* [#4801](../../jackson-databind/issues/4801): Add `JsonNodeFeature.USE_BIG_DECIMAL_FOR_FLOATS` to allow overriding `DeserializationFeature.USE_BIG_DECIMAL_FOR_FLOATS`
* [#4849](../../jackson-databind/issues/4849): Not able to deserialize Enum with default typing after upgrading 2.15.4 -> 2.17.1
* [#4863](../../jackson-databind/issues/4863): Add basic Stream support in `JsonNode`: `valueStream()`, `entryStream()`, `forEachEntry()`
* [#4867](../../jackson-databind/issues/4867): Add `Optional<JsonNode> JsonNode.asOptional()` convenience method
* [#4896](../../jackson-databind/issues/4896): Coercion shouldn't be necessary for Enums specifying an empty string
* [#4915](../../jackson-databind/issues/4915): Cannot access attributes from `Converter`
* [#4934](../../jackson-databind/issues/4934): `DeserializationContext.readTreeAsValue()` handles null nodes differently from `ObjectMapper.treeToValue()`
* [#4938](../../jackson-databind/issues/4938): Allow `@JsonCreator` annotated Creator to return `null`
* [#4953](../../jackson-databind/issues/4953): Allow clearing all caches to avoid classloader leaks
* [#4955](../../jackson-databind/issues/4955): Add more remove methods for `ArrayNode`, `ObjectNode` [STEP-3]
* [#4959](../../jackson-databind/pull/4959): Add explicit deserializer for `ThreadGroup`
* [#4961](../../jackson-databind/issues/4961): Serialization for `JsonFormat.Shape.ARRAY` does not work when there is `@JsonAnyGetter`
* [#4963](../../jackson-databind/issues/4963): Serializing `Map.Entry` as Bean with `@JsonFormat.shape = Shape.OBJECT` fails on JDK 17+
* [#4979](../../jackson-databind/pull/4979): Allow default enums with `@JsonCreator`
* [#4997](../../jackson-databind/issues/4997): `ObjectNode` put methods should do null check for key
* [#5006](../../jackson-databind/issues/5006): Add `MapperFeature.REQUIRE_HANDLERS_FOR_JAVA8_OPTIONALS` to prevent failure of `java.util.Optional` (de)serialization without Java 8 module
* [#5014](../../jackson-databind/issues/5014): Add `java.lang.Runnable` as unsafe base type in `DefaultBaseTypeLimitingValidator`
* [#5020](../../jackson-databind/issues/5020): Support new `@JsonProperty.isRequired` for overridable definition of "required-ness"
* [#5027](../../jackson-databind/pull/5027): Add `DeserializationFeature.FAIL_ON_SUBTYPE_CLASS_NOT_REGISTERED`
* [#5052](../../jackson-databind/issues/5052): Minor bug in `FirstCharBasedValidator.forFirstNameRule()`: returns `null` in non-default case
* [#5063](../../jackson-databind/issues/5063): `SimpleModule` not registered due to `getTypeId()` returning an empty string
* [#5069](../../jackson-databind/pull/5069): Add copy-constructor for `MappingIterator`

### Changes, data formats

#### Avro

* [#308](../../jackson-dataformats-binary/issues/308): Incorrect serialization for `LogicalType.Decimal` (Java `BigDecimal`)
* [#388](../../jackson-dataformats-binary/issues/388): `@JsonEnumDefaultValue` not supported when using AvroMapper to generate schema from Java class
* [#422](../../jackson-dataformats-binary/issues/422): Avro generation failed with enums containing values with special characters
* [#535](../../jackson-dataformats-binary/issues/535): AvroSchemaGenerator: logicalType(s) never set for non-date classes
* [#536](../../jackson-dataformats-binary/pull/536): Add Logical Type support for `java.util.UUID`

#### CBOR

* [#568](../../jackson-dataformats-binary/pull/568): Improve ASCII decoding performance for `CBORParser`

#### CSV

* [#31](../../jackson-dataformats-text/issues/31): Header names seem to be trimmed (add `CsvParser.Feature.TRIM_HEADER_SPACES)`)
* [#554](../../jackson-dataformats-text/issues/554): Enforce, document thread-safety of `CsvSchema`

#### Ion

* [#571](../../jackson-dataformats-binary/issues/571): Unable to deserialize a pojo with `IonStruct`

#### Smile

* [#300](../../jackson-dataformats-binary/issues/300): Floats are encoded with sign extension while doubles without

#### [XML](../../jackson-dataformat-xml)

* [#508](../../jackson-dataformat-xml/issues/508): `XmlMapper` is unable to deserialise into an empty record
* [#714](../../jackson-dataformat-xml/issues/714): Root-level `null` handling (via `xsi:nil`) leaves trailing token in `JsonParser`-exposed token stream
* [#745](../../jackson-dataformat-xml/pull/745): Add feature to include `standalone='yes'` in xml declaration

#### YAML

* [#502](../../jackson-dataformats-text/pull/502): Add an optional extended parser subclass (`YAMLAnchorReplayingFactory`) able to inline anchors
* [#537](../../jackson-dataformats-text/pull/537): Snakeyaml 2.4

### Changes, datatypes

#### Guava

* [#1](../../jackson-datatypes-collections/issues/1): Add deserialization support for `Table<R, C, V>`

#### [Java 8 date/time](../../jackson-modules-java8/datetime)

* [#307](../../jackson-modules-java8/issues/307): Instant precision should be retained in ObjectMapper#readTree (add `JsonNodeFeature.USE_BIG_DECIMAL_FOR_FLOATS` to force use of `BigDecimal` for `JsonNode` reads)
* [#336](../../jackson-modules-java8/pull/336): Optimize `InstantDeserializer` `addInColonToOffsetIfMissing()`
* [#337](../../jackson-modules-java8/issues/337): Negative `Duration` does not round-trip properly with `WRITE_DURATIONS_AS_TIMESTAMPS` enabled
* [#342](../../jackson-modules-java8/issues/342): Lenient deserialization of `LocalDate`, `LocalDateTime` is not time-zone aware
* [#364](../../jackson-modules-java8/issues/364): Deserialization of Month in ONE_BASED_MONTHS mode fails for value "12"

### Changes, Other modules

#### Blackbird

* [#285](../../jackson-modules-base/issues/285): `JacksonBlackbirdAccess` Class access exception with Groovy Script serialization using `BlackbirdModule`

##### Paranamer

* [#290](../../jackson-modules-base/issues/290): Update Paranamer dep from 2.8 to 2.8.3

### Changes, JVM Languages

#### [Kotlin](../../jackson-module-kotlin)

* [#835](../../jackson-module-kotlin/pull/835): Remove old SingletonSupport class and unified with KotlinFeature.SingletonSupport.
* [#839](../../jackson-module-kotlin/pull/839): Remove useKotlinPropertyNameForGetter and unify with kotlinPropertyNameAsImplicitName.
* [#858](../../jackson-module-kotlin/pull/858): Minor performance improvement of findDefaultCreator in edge cases.
* [#869](../../jackson-module-kotlin/pull/869): By using Enum.entries in the acquisition of KotlinFeature.defaults, the initialization load was reduced, albeit slightly.
* [#878](../../jackson-module-kotlin/pull/878): Fixed a problem where settings like `@JsonSetter(nulls = AS_EMPTY)` were not being applied when the input was `undefined`.
* [#883](../../jackson-module-kotlin/pull/883): The deprecation level has been raised to error for the `MissingKotlinParameterException` secondary constructor. This is a problematic process that has been marked as deprecated for a very long time and will be removed in 2.20 or later
* [#884](../../jackson-module-kotlin/pull/884): The base class for `MissingKotlinParameterException` has been changed to `InvalidNullException`.
* [#885](../../jackson-module-kotlin/pull/885): A new `StrictNullChecks` option(KotlinFeature.NewStrictNullChecks) has been added which greatly improves thr
oughput.
* [#889](../../jackson-module-kotlin/pull/889): Kotlin has been upgraded to 1.9.25
* [#910](../../jackson-module-kotlin/pull/910): A default `KeyDeserializer` for `value class` has been added.
 This eliminates the need to have a custom `KeyDeserializer` for each `value class` when using it as a key in a `M
ap`, if only simple boxing is needed.
* [#929](../../jackson-module-kotlin/pull/929): Fixed a problem with the `NullToEmptyCollection` and `NullToEmptyMap` options being applied to non-parameters in the `hasRequiredMarker` process.
* [#937](../../jackson-module-kotlin/pull/937): For `readValue` and other shorthands for `ObjectMapper` deserialization methods, type consistency checks have been added. A `RuntimeJsonMappingException` will be thrown in case of inconsistency.
* [#944](../../jackson-module-kotlin/pull/944): Common util is now used for member accessibility overrides.
* [#954](../../jackson-module-kotlin/pull/954): Replaced `OptBoolean` of internal caching with a common implementation.
* [#959](../../jackson-module-kotlin/pull/959): Extension functions has been added to simplify `configOverride` calls to `ObjectMapper` and `Module.SetupContext`.

#### [Scala](../../jackson-module-scala)

* [#702](https://github.com/FasterXML/jackson-module-scala/pull/702) Handle token reading issue in ScalaObjectDeserializer
* [#706](https://github.com/FasterXML/jackson-module-scala/pull/706) Upgrade paranamer dependency to 2.8.3
* [#722](https://github.com/FasterXML/jackson-module-scala/issues/722) Collection deserializer should create empty collection instead of null (when input is null)

### Changes, Providers

#### [JAX-RS Providers](../../jackson-jaxrs-providers)

* [#200](../../jackson-jaxrs-providers/issues/200): Narrow types to format specific (e.g. CBORMapper) when resolving via JAX-RS Providers 

#### [Jakarta-RS Providers](../../jackson-jakarta-rs-providers)

* [#36](../../jackson-jakarta-rs-providers/issues/36): Narrow types to format specific (e.g. CBORMapper) when resolving via JAX-RS Providers 

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#171](../../jackson-jr/issues/171): Add a `JSON.Feature.WRITE_RECORD_FIELDS_IN_DECLARATION_ORDER` for retaining Serialization order of Java Records (instead of alphabetic)
