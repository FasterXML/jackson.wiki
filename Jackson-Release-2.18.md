[Jackson Version](Jackson-Releases) 2.18 was released on September 26, 2024. One release candidate (2.18.0-rc1) was released prior to final 2.18.0.

This wiki page gives a list of links to all changes (with brief descriptions) that will be included, as well as about original plans for bigger changes (and in some cases changes to plans, postponing).

## Status

2.18 is a [Long-Term-Support (LTS)](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-13) version and is open for patch releases.
It is planned to remain open until end of 2026 (minimum of 2 years from .0).

## Patches

* [2.18.1](Jackson-Release-2.18.1) (28-Oct-2024)
* [2.18.2](Jackson-Release-2.18.2) (27-Nov-2024)
* [2.18.3](Jackson-Release-2.18.3) (28-Feb-2025)
* [2.18.4](Jackson-Release-2.18.4) (06-May-2025)
    * [2.18.4.1](Jackson-Release-2.18.4.1) -- Micro-patch of `jackson-core`
* [2.18.5](Jackson-Release-2.18.5) (27-Oct-2025)
* [2.18.6](Jackson-Release-2.18.6) (22-Feb-2026)
* [2.18.7](Jackson-Release-2.18.7) (24-Apr-2026)
* [2.18.8](Jackson-Release-2.18.8) (28-May-2026)
* [2.18.9](Jackson-Release-2.18.9) (07-Jul-2026)
* [2.18.10](Jackson-Release-2.18.10) (15-Aug-2026)
* [2.18.11](Jackson-Release-2.18.11) (20-Sep-2026)
* [2.18.12](Jackson-Release-2.18.12) (17-Oct-2026)
* [2.18.13](Jackson-Release-2.18.13) (not yet released)

## Documentation

### Articles, Blog posts

* [Jackson 2.18.0-rc1 Overview](https://cowtowncoder.medium.com/jackson-2-18-rc1-overview-765e29a33371)

## Changes, compatibility

### Compatibility: platform requirements

#### Android

Same as [Jackson 2.17](Jackson-Release-2.17), SDK 26

#### JDK

Same as [Jackson 2.17](Jackson-Release-2.17)

#### Kotlin

Kotlin 1.7.x no longer supported (1.8, 1.9, 2.0 are): [kotlin#803](../../jackson-module-kotlin/pull/803)

#### JAX-RS

JAX-RS Provider will once again support JAX-RS 1.x as per:

* [#192](../../jackson-jaxrs-providers/pull/192): Bring back code to support JAXRS v1 (revert #134 for 2.18)

where support had been earlier removed from Jackson 2.13. Support will not continue to 3.0 but is now planned to continue for the rest of 2.x series

## Changes, behavior

### Avro

As per:

* [Avro#167](../../jackson-dataformats-binary/issues/167): Incompatibility with Avro >=1.9.0 (upgrade to Avro 1.11.3)

Avro module now depends on Apache Avro library 1.11.3 (instead of 1.8.2). Update should not affect wire-compatibility, but:

1. It is important to ensure that the transitive dependency to `org.apache.avro:avro` has correct version (1.11.3 or higher; but at minimum 1.9.x)
2. Avro schemas generated with Jackson 2.18 for classes with multiple nesting levels cannot be read with older versions of Jackson Avro module (see issue above for details)

-----

## Major focus area(s), final status

### Rewrite POJO Property Introspection

* Has been on top spot of priority lists since at least 2.8 (mentioned in release notes) -- 8 years ago!!!
* [databind#4515](https://github.com/FasterXML/jackson-databind/issues/4515) -- fully rewritten POJO (including Record) Property Introspection
    * Solved 5 previously failing unit tests:
        * (only for 3.0) [databind#538](https://github.com/FasterXML/jackson-databind/issues/538): Injection when there is cyclic references fails
        * [databind#806](https://github.com/FasterXML/jackson-databind/issues/806): Problem with `NamingStrategy`, creator methods with implicit names
        * [databind#2977](https://github.com/FasterXML/jackson-databind/issues/2977): Incompatible `FAIL_ON_MISSING_PRIMITIVE_PROPERTIES` and field level `@JsonProperty`
        * [databind#3241](https://github.com/FasterXML/jackson-databind/issues/3241): `constructorDetector` seems to invalidate `defaultSetterInfo` for nullability
        * [databind#4119](https://github.com/FasterXML/jackson-databind/issues/4119): Exception when deserialization uses a record with a constructor property with `access=READ_ONLY`

### Most wanted Features implemented

* [databind#562](../../jackson-databind/issues/562): Allow `@JsonAnySetter` to flow through Creators

### Performance improvements implemented

* More optimized `JsonParser.getFloatValue()` / `JsonParser.getDoubleValue()`: avoid `String` creation when calling `FastDoubleParser`:
    * [core#1229](../../jackson-core/issues/1229): Add char[] versions for NumberInput parseFloat, parseDouble, parseBigInteger
    * [core#1284](../../jackson-core/issues/1284): Optimize `JsonParser.getDoubleValue()/getFloatValue()/getDecimalValue()` to avoid String allocation

### Most wanted Features considered but not implemented

Following features were considered for implementation but did not get implemented for this version

* [databind#512](../../jackson-databind/issues/512): Add `@JsonWrapped`
    * Matching annotations issue: [annotations#42](../../jackson-annotations/issues/42)

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

- No changes since 2.17

#### [Streaming](../../jackson-core)

* [#223](../../jackson-core/issues/223): `UTF8JsonGenerator` writes supplementary characters as a surrogate pair -- should use 4-byte encoding
* [#1230](../../jackson-core/pull/1230): Improve performance of `float` and `double` parsing from `TextBuffer`
* [#1251](../../jackson-core/pull/1251): InternCache - replace synchronized with `ReentrantLock`
* [#1252](../../jackson-core/pull/1252): `ThreadLocalBufferManager` replace synchronized with `ReentrantLock`
* [#1257](../../jackson-core/pull/1257): Increase InternCache default max size from 100 to 200
* [#1262](../../jackson-core/issues/1262): Add diagnostic method pooledCount() in RecyclerPool
* [#1264](../../jackson-core/issues/1264): Rename shaded `ch.randelshofer:fastdoubleparser` classes to prevent use by downstream consumers
* [#1271](../../jackson-core/issues/1271): Deprecate `LockFreePool` implementation in 2.18 (remove from 3.0)
* [#1274](../../jackson-core/issues/1274): `NUL`-corrupted keys, values on JSON serialization
* [#1277](../../jackson-core/issues/1277): Add back Java 22 optimisation in `FastDoubleParser`
* [#1284](../../jackson-core/issues/1284): Optimize `JsonParser.getDoubleValue()/getFloatValue()/getDecimalValue()` to avoid String allocation
* [#1310](../../jackson-core/issues/1310): Add new `StreamReadConstraints` (`maxTokenCount`) to limit maximum number of Tokens allowed per document
* [#1331](../../jackson-core/pull/1331): Update to FastDoubleParser v1.0.1 to fix `BigDecimal` decoding problem
* [#1340](../../jackson-core/issues/1340): Missing `JsonFactory` "provides" SPI with JPMS in `jackson-core` module

#### [Databind](../../jackson-databind)

* [#562](../../jackson-databind/issues/562): Allow `@JsonAnySetter` to flow through Creators
* [#806](../../jackson-databind/issues/806): Problem with `NamingStrategy`, creator methods with implicit names
* [#2977](../../jackson-databind/issues/2977): Incompatible `FAIL_ON_MISSING_PRIMITIVE_PROPERTIES` and field level `@JsonProperty`
* [#3241](../../jackson-databind/issues/3241): `constructorDetector` seems to invalidate `defaultSetterInfo` for nullability
* [#3439](../../jackson-databind/issues/3439): Java Record `@JsonAnySetter` value is null after deserialization
* [#4119](../../jackson-databind/issues/4119): Exception when deserialization uses a record with a constructor property with `access=READ_ONLY`
* [#4356](../../jackson-databind/issues/4356): `BeanDeserializerModifier::updateBuilder()` doesn't work for beans with Creator methods
* [#4407](../../jackson-databind/issues/4407): `null` type id handling does not work with `writeTypePrefix()`
* [#4452](../../jackson-databind/issues/4452): `@JsonProperty` not serializing field names properly on `@JsonCreator` in Record
* [#4453](../../jackson-databind/pull/4453): Allow JSON Integer to deserialize into a single-arg constructor of parameter type `double`
* [#4456](../../jackson-databind/pull/4456): Rework locking in `DeserializerCache`
* [#4458](../../jackson-databind/pull/4458): Rework synchronized block from `BeanDeserializerBase`
* [#4464](../../jackson-databind/issues/4464): When `Include.NON_DEFAULT` setting is used, `isEmpty()` method is not called on the serializer
* [#4472](../../jackson-databind/pull/4472): Rework synchronized block in `TypeDeserializerBase`
* [#4483](../../jackson-databind/pull/4483): Remove `final` on method BeanSerializer.serialize()
* [#4515](../../jackson-databind/issues/4515): Rewrite Bean Property Introspection logic in Jackson 2.x
* [#4570](../../jackson-databind/issues/4570): Deprecate `ObjectMapper.canDeserialize()`/`ObjectMapper.canSerialize()`
* [#4580](../../jackson-databind/issues/4580): Add `MapperFeature.SORT_CREATOR_PROPERTIES_BY_DECLARATION_ORDER` to use Creator properties' declaration order for sorting
* [#4584](../../jackson-databind/issues/4584): Provide extension point for detecting "primary" Constructor for Kotlin (and similar) data classes
* [#4602](../../jackson-databind/issues/4602): Possible wrong use of _arrayDelegateDeserializer in `BeanDeserializerBase::deserializeFromObjectUsingNonDefault()`
* [#4617](../../jackson-databind/issues/4617): Record property serialization order not preserved
* [#4634](../../jackson-databind/issues/4634): `@JsonAnySetter` not working when annotated on both constructor parameter & field
* [#4678](../../jackson-databind/issues/4678): Java records don't serialize with `MapperFeature.REQUIRE_SETTERS_FOR_GETTERS` since 2.16
* [#4688](../../jackson-databind/issues/4688): Should allow deserializing with no-arg `@JsonCreator(mode = DELEGATING)`
* [#4699](../../jackson-databind/pull/4699): Add extra `writeNumber()` method in `TokenBuffer`
* [#4709](../../jackson-databind/pull/4709): Add `JacksonCollectors` with `toArrayNode()` implementation

### Changes, data formats

#### [Avro](../../jackson-dataformats-binary)

* [#167](../../jackson-dataformats-binary/issues/167): Incompatibility with Avro >=1.9.0 (upgrade to Avro 1.11.3)
* [#494](../../jackson-dataformats-binary/issues/494): Avro Schema generation: allow mapping Java Enum properties to Avro String values
* [#508](../../jackson-dataformats-binary/pull/508): Ignore `specificData` field on serialization

#### [CSV](../../jackson-dataformats-text)

* [#442](../../jackson-dataformats-text/issues/442): Allow use of "value decorators" (like `[` and `]` for arrays) for reading `CsvSchema` columns
* [#468](../../jackson-dataformats-text/pull/468): Remove synchronization from `CsvMapper`
* [#469](../../jackson-dataformats-text/issues/469): Allow CSV to differentiate between `null` and empty fields (foo,,bar vs. foo,"",bar)
* [#483](../../jackson-dataformats-text/issues/483): Incorrect location of CSV errors
* [#485](../../jackson-dataformats-text/issues/485): CSVDecoder: No Long and Int out of range exceptions
* [#495](../../jackson-dataformats-text/issues/495): Support use of `CsvValueDecorator` for writing CSV column values

#### [Ion](../../jackson-dataformats-binary)

* [#509](../../jackson-dataformats-binary/issues/509): IonValueMapper.builder() not implemented, does not register modules

#### [Protobuf](../../jackson-dataformats-binary)

* [#484](../../jackson-dataformats-binary/pull/484): Rework synchronization in `ProtobufMapper`

#### [YAML](../../jackson-dataformats-text)

* [#482](../../jackson-dataformats-text/pull/482): Allow passing `ParserImpl` by a subclass or overwrite the events

### Changes, datatypes

#### Guava

* [#160](../../jackson-datatypes-collections/issues/160): Defect wrt guava OSGi dependency version specified

### Changes, Other modules

#### Android Records

* [#248](../../jackson-modules-base/issues/248): jClass annotations and polymorphic types are ignored when deserializing Android Record fields
* [#251](../../jackson-modules-base/issues/251): Constructor is not recognized when a record uses both arrays and generic types

#### JAXB Annotations

* [#233](../../jackson-modules-base/issues/233): Tolerate JAX-RS 2.2 in jackson-module-jaxb-annotations so that it can be deployed in Liberty alongside features which use 2.2

### Changes, JVM Languages

#### [Kotlin](../../jackson-module-kotlin)

* [#542](../../jackson-module-kotlin/pull/542): Remove meaningless checks and properties in KNAI.
* [#782](../../jackson-module-kotlin/issues/782): Content marked as deprecated has been reorganized. Several constructors and accessors to properties of KotlinModule.Builder that were marked as `DeprecationLevel.ERROR` have been removed. Also, the content marked as DeprecationLevel.WARNING is now DeprecationLevel.ERROR.
* [#803](../../jackson-module-kotlin/pull/803): Update Kotlin version; remove support for 1.7
* [#817](../../jackson-module-kotlin/pull/817): The convertValue extension function now accepts null
* [#818](../../jackson-module-kotlin/pull/818): The implementation of the search process for the `JsonCreator` (often the primary constructor) used by default for deserialization has been changed to `AnnotationIntrospector#findDefaultCreator`. This has improved first-time processing performance and memory usage. It also solves the problem of `findCreatorAnnotation` results by `AnnotationIntrospector` registered by the user being ignored depending on the order in which modules are registered.

#### [Scala](../../jackson-module-scala)

There are no new fixes in this release.

### Changes, Providers

#### [JAX-RS Providers](../../jackson-jaxrs-providers)

* [#192](../../jackson-jaxrs-providers/pull/192): Bring back code to support JAXRS v1 (revert #134 for 2.18)
* [#193](../../jackson-jaxrs-providers/issues/193): JacksonJsonProvider has @Produces(MediaType.WILDCARD) and yet hasMatchingMediaType(MediaType.WILDCARD) return false

#### [Jakarta-RS Providers](../../jackson-jakarta-rs-providers)

* [#30](../../jackson-jakarta-rs-providers/issues/30): `JacksonJsonProvider` has @Produces(MediaType.WILDCARD) and yet hasMatchingMediaType(MediaType.WILDCARD) return false

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#162](../../jackson-jr/issues/162): Add support for deserializing Java Records
