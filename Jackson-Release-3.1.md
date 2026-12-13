[Jackson Version](Jackson-Releases) 3.1 is a Major New version, released on February 23, 2026.
One release candidate (`3.1.0-rc1`) was released prior to official 3.1.0.

This wiki page gives a list of links to all changes (with brief descriptions) that are included, as well as about original plans for bigger changes (and in some cases changes to plans, postponing).

## Status

Branch is open for patch releases..

Branch is designated a [Long-Term-Support (LTS)](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-13) version and is thereby expected to remain open for at least 2 years after 3.1.0 release.

### Patches

* [3.1.1](Jackson-Release-3.1.1) (27-Mar-2026)
* [3.1.2](Jackson-Release-3.1.2) (11-Apr-2026)
* [3.1.3](Jackson-Release-3.1.3) (01-May-2026)
* [3.1.4](Jackson-Release-3.1.4) (29-May-2026)
* [3.1.5](Jackson-Release-3.1.5) (07-Jul-2026)
* [3.1.6](Jackson-Release-3.1.6) (14-Aug-2026)
* [3.1.7](Jackson-Release-3.1.7) (21-Sep-2026)
* [3.1.8](Jackson-Release-3.1.8) (17-Oct-2026)
* [3.1.9](Jackson-Release-3.1.9) (24-Nov-2026)
* [3.1.10](Jackson-Release-3.1.10) (13-Dec-2026)
* [3.1.11](Jackson-Release-3.1.11) (Not yet released)

### Pre-releases

Following pre-release versions were released:

* `3.1.0-rc1` (27-Jan-2026)

## Documentation

### Articles, Blog posts

* [Jackson 3.1 Released](https://medium.com/@cowtowncoder/jackson-3-1-0-released-f3c962e4329d)

## New Modules

* `jackson-module-jsonSchema` upgraded to also have 3.1 variant
    * See: [jsonSchema#166](../../jackson-module-jsonSchema/issues/166)

## Changes, packaging

* With [databind#5361](../../jackson-databind/issues/5361): CycloneDX SBOM publishing works again

## Changes, compatibility

### Android

Same as [Jackson 3.0](Jackson-Release-3.0):

* SDK 26 for `jackson-core`
* SDK 34 for other components

### JDK

Same as [Jackson 3.0](Jackson-Release-3.0): JDK 17

### Kotlin

Same as [Jackson 3.0](Jackson-Release-3.0)?

## Changes, behavior

### Missing/absent `AtomicReference` deserialization

With [databind#5350](../../jackson-databind/issues/5350) -- addition of `DeserializationFeature.USE_NULL_FOR_MISSING_REFERENCE_VALUES` -- the default deserialization behavior of `AtomicReference<T>` changes to same as that of `Optional<T>`:

* If value is missing (absent) from incoming JSON AND `AtomicReference` is passed through Constructor, "empty" value (`new AtomicReference<>(null)`) will be deserialized instead of `null` (as previously).
* Change necessary to add configurability, improves consistency.

### Processing limits

With [#1538](../../jackson-core/issues/1538) default `StreamReadConstraints.maxStringLength` increases from 20M to 100M.

### Changes to `JsonNode` logic

[databind#5558](../../jackson-databind/issues/5558): Changes defaulting of `JsonNode.asXxx(defaultValue)`/`JsonNode.asXxxOpt()` methods for `NullNode` (JSON `null` values):
    * `null`s will work more like "missing node" and return 'default value' when one given

### JAX-RS / Jakarta-RS Providers

#### Matching of missing Media-Type

* [JAX-RS-providers#162](../../jackson-jaxrs-providers/pull/162): Fix errant “accept anything” handling of providers
* [Jakarta-RS-providers#64](../../jackson-jakarta-rs-providers/issues/64): Fix errant “accept anything” handling of providers

Change to by default NOT match empty/missing Media-Type header. Blind matching can be re-enabled with:

```
// JAX-RS
JacksonJsonProvider prov = new JacksonJsonProvider();
prov.enable(JaxRSFeature.MATCH_ALL_IF_NO_MEDIA_TYPE);

// Jakarta-RS
JacksonJsonProvider prov = new JacksonJsonProvider();
prov.enable(JakartaRSFeature.MATCH_ALL_IF_NO_MEDIA_TYPE);
```

-----

## Major focus area(s)

### Finalize default configuration, behavior, for 3.x series

Although we tried to establish stable baseline for default settings, behavior, for 3.0.0 GA, some things were missed. Goal for 3.1 is to make last changes we need to minimize disruptions with later 3.x minor versions.

### Bug fix, bug fixes, bug fixes

With 3.0.0 out of the way, issue backlog for components -- and especially `jackson-databind` -- had grown quite a bit. So major focus was on fixing things, at expense of adding new features.

### Most wanted Issues resolved

Issues with at least 5 thumbs-ups that were resolved in this version

* [databind#1196](../../jackson-databind/issues/1196): Add support for collecting multiple deserialization failures during processing, not just the first one
* [databind#1497](../../jackson-databind/issues/1497): Allow skipping `@JsonUnwrapped` values if no properties matched, `DeserializationFeature.USE_NULL_FOR_EMPTY_UNWRAPPED` enabled
* [databind#1516](../../jackson-databind/issues/1516): Problem with multi-argument Creator with `@JsonBackReference` property
* [databind#1981](../../jackson-databind/issues/1981): Add method `remove(JsonPointer)` in `ContainerNode`

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

No separate 3.x versions released, uses [jackson-annotations 2.21](Jackson-Release-2.21).

#### [Streaming](../../jackson-core)

* [#784](../../jackson-core/issues/784): Optional leading plus sign not included in textual value of any integral nor all floating-point numbers
* [#1288](../../jackson-core/issues/1288): Add new method like `JsonParser.readString(Writer)` (and implementation) for truly non-buffering reads
* [#1506](../../jackson-core/issues/1506): Non-blocking parser parses numbers eagerly; does not report error with missing space
* [#1514](../../jackson-core/pull/1514): Additional configuration to closer match Jackson 2 behavior
* [#1527](../../jackson-core/issues/1527): `TokenStreamFactory.createNonBlockingByteBufferParser()` return type wrong
* [#1534](../../jackson-core/issues/1534): Change `TreeCodec` to take type parameter `T extends TreeNode`
* [#1538](../../jackson-core/issues/1538): Increase default `StreamReadConstraints.maxStringLength` to 100M (from 20M)
* [#1541](../../jackson-core/issues/1541): Unexpected Illegal surrogate character when parsing field names
* [#1548](../../jackson-core/issues/1548): `StreamReadConstraints.maxDocumentLength` not checked when creating parser with fixed buffer
* [#1553](../../jackson-core/issues/1553): Max Depth validation not working for `DataInput`-backed `JsonParser`s in 3.0 [CVE-2026-29062]
* [#1555](../../jackson-core/pull/1555): Enforce `StreamReadConstraints.maxNumberLength` for non-blocking (async) parser

#### [Databind](../../jackson-databind)

* [#221](../../jackson-databind/issues/221): Support alternate radixes when writing numeric values as strings
* [#429](../../jackson-databind/issues/429): Cannot use property annotations on `StackTraceElement` to configure deserialization
* [#650](../../jackson-databind/issues/650): `@JsonUnwrapped` prevents checks for `DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES`
* [#1196](../../jackson-databind/issues/1196): Add support for collecting multiple deserialization failures during processing, not just first one
* [#1391](../../jackson-databind/issues/1391): Default typing adds typing info to collections even with `@JsonTypeInfo(use = Id.NONE)` override
* [#1419](../../jackson-databind/issues/1419): `JsonFormat.Shape.POJO`  does not work for `Map.Entry` via property annotation
* [#1497](../../jackson-databind/issues/1497): Allow skipping `@JsonUnwrapped` values if no properties matched, `DeserializationFeature.USE_NULL_FOR_EMPTY_UNWRAPPED` enabled
* [#1516](../../jackson-databind/issues/1516): Problem with multi-argument Creator with `@JsonBackReference` property
* [#1649](../../jackson-databind/issues/1649): `@JsonInclude(content=)` not working for `Map`-valued properties via POJO class annotation
* [#1654](../../jackson-databind/issues/1654): `@JsonTypeInfo(use = JsonTypeInfo.Id.NONE)` override on property is ignored
* [#1811](../../jackson-databind/issues/1811): `@JsonAnySetter` and `@JsonUnwrapped` deserialize property twice
* [#1981](../../jackson-databind/issues/1981): Add method `remove(JsonPointer)` in `ContainerNode`
* [#2124](../../jackson-databind/issues/2124): Allow coercion of '[ ]' into empty/null String with `ACCEPT_EMPTY_ARRAY_AS_NULL_OBJECT`
* [#2343](../../jackson-databind/issues/2343): Add `JsonNode.asArray()` and `JsonNode.asObject()`
* [#2438](../../jackson-databind/issues/2438): Prevent use of setter/field in case Creator property already exists, duplicate value seen
* [#2617](../../jackson-databind/issues/2617): `@JsonDeserialize.converter` from an interface doesn't work
* [#2624](../../jackson-databind/issues/2624): Allow overriding builder's "withPrefix" with new `@JsonDeserialize.builderPrefix` property
* [#2686](../../jackson-databind/issues/2686): `@JsonBackReference` does not work with a builder
* [#3079](../../jackson-databind/issues/3079): Support `ObjectMapper.updateValue()` for Record classes
* [#3084](../../jackson-databind/issues/3084): `Nulls.AS_EMPTY` doesn't work for collections containing values without default constructor (like Records)
* [#3163](../../jackson-databind/issues/3163): Huge performance problem deserializing `java.nio.file.Path` with existing Windows Samba/CIFS mounts
* [#3188](../../jackson-databind/issues/3188): Skip unknown `Enum` keys in `Map` deserialization
* [#3284](../../jackson-databind/issues/3284): Backward compatibility for timezone formats of UTC Date serialization
* [#3304](../../jackson-databind/issues/3304): Cannot deserialize back references for abstract types with `@JsonBackReference` only in sub-type
* [#3349](../../jackson-databind/issues/3349): `DeserializationProblemHandler.handleUnexpectedToken()` no longer invoked for array-like types
* [#3786](../../jackson-databind/issues/3786): Deserialization of generic container (of Record type) using `EXTERNAL_PROPERTY` fails for "natural" types (`boolean`/`long`/`String`/`double`) because type information is missing
* [#3884](../../jackson-databind/issues/3884): Add `ObjectNode.put(JsonPointer, JsonNode)` method
* [#3964](../../jackson-databind/issues/3964): Deserialization issue: MismatchedInputException, Bean not yet resolved
* [#4118](../../jackson-databind/issues/4118): Deserialization of a certain kinds of parametrized properties fail to resolve `?` into expected bounds, resulting in `LinkedHashMap`
* [#4157](../../jackson-databind/issues/4157): Add `MapperFeature.INFER_RECORD_GETTERS_FROM_COMPONENTS_ONLY` to ignore getter method auto-detection for Records
* [#4277](../../jackson-databind/issues/4277): Deserialization `@JsonFormat(shape = JsonFormat.Shape.ARRAY)` POJO with `JsonTypeInfo.As.EXTERNAL_PROPERTY` does not work
* [#4629](../../jackson-databind/issues/4629): `@JsonIncludeProperties` and `@JsonIgnoreProperties` ignored when deserializing Records
* [#4690](../../jackson-databind/issues/4690): InvalidDefinitionException "No fallback setter/field defined for creator property" when deserializing JSON with dup property to single-property Record
* [#4708](../../jackson-databind/issues/4708): `JsonTypeInfo.Id.DEDUCTION` should block signatures for non-instantiable types (abstract classes, interfaces)
* [#4729](../../jackson-databind/issues/4729): Object ID handling tries (unnecessarily) to set id value on a Record
* [#5115](../../jackson-databind/issues/5115): `@JsonUnwrapped` Record deserialization can't handle name collision
* [#5184](../../jackson-databind/issues/5184): `@JsonIgnore` on record method applied to record matching field at deserialization
* [#5188](../../jackson-databind/pull/5188): Prevent use of unsupported `@JsonManagedReference`/`@JsonBackReference` for Record-valued properties
* [#5223](../../jackson-databind/issues/5223): Java Records missing type information with `DefaultTyping.NON_FINAL` (add `DefaultTyping.NON_FINAL_AND_RECORDS`)
* [#5285](../../jackson-databind/issues/5285): Generics using wildcard not correctly resolved
* [#5312](../../jackson-databind/issues/5312): `JsonInclude.Include.NON_DEFAULT` regression for Records with `@JsonValue`
* [#5350](../../jackson-databind/issues/5350): Add `DeserializationFeature.USE_NULL_FOR_MISSING_REFERENCE_VALUES` for selecting `null` vs "empty/absent" value when deserializing missing `Optional` value
* [#5361](../../jackson-databind/issues/5361): Fix Maven SBOM publishing (worked in 3.0.0-rc4 but not in rc5 or later)
* [#5369](../../jackson-databind/issues/5369): Support `@JsonInclude.content` for `Collection`s (with `SerializationFeature.APPLY_JSON_INCLUDE_FOR_CONTAINERS`)
* [#5405](../../jackson-databind/issues/5405): `@JsonFormat(shape = Shape.POJO)` does not work for `java.util.Map` serialization via property annotation
* [#5413](../../jackson-databind/issues/5413): Add/support forward reference resolution for array values
* [#5442](../../jackson-databind/issues/5442): Make `JsonMapper/ObjectMapper` fully proxyable by CGLIB
* [#5456](../../jackson-databind/pull/5456): Additional configuration (`JsonNodeFeature.STRIP_TRAILING_BIGDECIMAL_ZEROES`: true) to `MapperBuilder#configureForJackson2` to closer match Jackson 2 behavior
* [#5475](../../jackson-databind/issues/5475): Support `@JsonDeserializeAs` annotation
* [#5476](../../jackson-databind/issues/5476): Support `@JsonSerializeAs` annotation
* [#5485](../../jackson-databind/issues/5485): Unchecked conversion warning in `JsonMapper` wrt `TreeCodec.readTree()` override
* [#5515](../../jackson-databind/issues/5515): Support `@JsonInclude.content` for Arrays
* [#5519](../../jackson-databind/issues/5519): Add 2 new `JavaTimeFeature`s: (`TRUNCATE_TO_MSECS_ON_WRITE`, `TRUNCATE_TO_MSECS_ON_READ`) for truncating `java.time` values before serialization, after deserialization
* [#5522](../../jackson-databind/issues/5522): `@JsonFormat(with = JsonFormat.Feature.ACCEPT_SINGLE_VALUE_AS_ARRAY)` doesn't work on custom Collection subclass
* [#5528](../../jackson-databind/issues/5528): `TreeBuildingGenerator#writeNumber(String)` writes Number as String
* [#5537](../../jackson-databind/pull/5537): Add missing `@JsonIdentityInfo` handling for implicit `Collection`s with `DeserializationFeature.ACCEPT_SINGLE_VALUE_AS_ARRAY`
* [#5541](../../jackson-databind/issues/5541): Add missing `@JsonIdentityInfo` handling for implicit arrays with `DeserializationFeature.ACCEPT_SINGLE_VALUE_AS_ARRAY`
* [#5542](../../jackson-databind/issues/5542): `ObjectReader.readValue()` does not fail when 
`DeserializationFeature.FAIL_ON_UNRESOLVED_OBJECT_IDS` enabled
* [#5558](../../jackson-databind/issues/5558): Change defaulting of `JsonNode.asXxx(defaultValue)`/`JsonNode.asXxxOpt()` for `NullNode`
* [#5570](../../jackson-databind/issues/5570): Add `MapperFeature.WRAPPERS_DEFAULT_TO_NULL` to allow configuring `JsonInclude.Include.NON_DEFAULT` default for primitive wrapper types to be `null`, not wrapped default of primitive
* [#5575](../../jackson-databind/issues/5575): Allow configuring a default serialization and deserialization view (3.x)
* [#5579](../../jackson-databind/issues/5579): Add `JsonNode.map()` method
* [#5581](../../jackson-databind/issues/5581): Add functional conversion methods `JsonNode.nullAs()`, `JsonNode.missingAs()`
* [#5583](../../jackson-databind/issues/5583): Improve `asXxx()` method impls of `MissingNode`, `POJONode(null)`, to work like `NullNode`
* [#5586](../../jackson-databind/issues/5586): Change `IndexOutOfBoundsException` that `ArrayNode.set()`/`replace()` throw to `JsonNodeException`
* [#5595](../../jackson-databind/pull/5595): Add `FunctionalScalarDeserializer` for functional-style deserialization
* [#5599](../../jackson-databind/issues/5599): Reduce mutability of `JsonFormatVisitor` types in 3.1
* [#5616](../../jackson-databind/issues/5616): `ObjectWriter` serializes `Optional`s with subtypes incompletely
* [#5621](../../jackson-databind/pull/5621): Fix typo: MissingInjectableValueExcepion → MissingInjectableValueException
* [#5630](../../jackson-databind/pull/5630): Add `DelegatingSerializer`
* [#5642](../../jackson-databind/pull/5642): Wrap `DateTimeException` and `ArithmeticException` in new `DateTimeParseException` during java.time deserialization
* [#5646](../../jackson-databind/issues/5646): `ObjectArrayDeserializer` may throw `ArrayStoreException` for some special cases
* [#5649](../../jackson-databind/pull/5649): Wrap `LocalDate.ofEpochDay()` and `Instant.ofEpochSecond()` to throw `DateTimeParseException` on invalid values
* [#5674](../../jackson-databind/pull/5674): Fix NPE when deserializing `Throwable` with `null` "stackTrace"
* [#5683](../../jackson-databind/issues/5683): When deserializing using `ObjectMapper::treeToValue`, NPE occurs when `JsonParser::readValueAs` is called
* [#5685](../../jackson-databind/pull/5685): Fix issue where `_findSerializer()` was called with incorrect argument in `StdDelegatingSerializer::isEmpty()`
* [#5686](../../jackson-databind/pull/5686): Fix NPE where code can look for an objectId when no `_objectIdReader` is set
* [#5691](../../jackson-databind/pull/5691): Validate `ByteBufferBackedInputStream.read()` parameters per `InputStream` contract
* [#5706](../../jackson-databind/issues/5706): `TokenBuffer` serialization fails when buffer contains integer encoded as String
* [date-time#359](https://github.com/FasterXML/jackson-modules-java8/issues/359): `InstantDeserializer` deserializes the nanosecond portion of fractional negative timestamps incorrectly
    * NOTE: ported over to embedded Java 8 Date/Time functionality

### Changes, dataformats

#### Avro

* [#514](../../jackson-dataformats-binary/issues/514): Update to Avro 1.12.1 (Jackson 3.x only)
* [#619](../../jackson-dataformats-binary/issues/619): Add `isEnabled()` methods for format-specific features to mappers
* [#628](../../jackson-dataformats-binary/issues/628): Uncommon parent pom dependency configuration in Jackson 2.20/3.0

#### CBOR

* [#619](../../jackson-dataformats-binary/issues/619): Add `isEnabled()` methods for format-specific features to mappers
* [#628](../../jackson-dataformats-binary/issues/628): Uncommon parent pom dependency configuration in Jackson 2.20/3.0
* [#649](./../jackson-dataformats-binary/issues/649): `StreamReadConstraints.maxDocumentLength` not checked when creating parser with fixed buffer

#### CSV

* [#479](../../jackson-dataformats-text/issues/479): `STRICT_CHECK_FOR_QUOTING` does not quote value that contains newline character
* [#579](../../jackson-dataformats-text/issues/579): Incorrect detection of missed columns in header line if columns reordering is enabled
* [#581](../../jackson-dataformats-text/issues/581): Add `isEnabled()` methods for format-specific features to mappers
* [#601](../../jackson-dataformats-text/issues/601): Reader should allow separating plain `nullValue` and quoted value `"nullValue"`
* [#604](../../jackson-dataformats-text/issues/604): Remove `CsvParser.enable()`/`.disable()`/`.configure()` (reduce mutability)
* [#608](../../jackson-dataformats-text/pull/608): Fix issue with UTF-8 surrogate pair decoding
* [#613](./../jackson-dataformats-text/issues/613): Support `StreamReadConstraints.maxDocumentLength()` validation for CSV module

#### Ion

* [#436](../../jackson-dataformats-binary/issues/436): `IonFactory.createParser(IonReader)` does not initialize state
* [#619](../../jackson-dataformats-binary/issues/619): Add `isEnabled()` methods for format-specific features to mappers
* [#623](../../jackson-dataformats-binary/pull/623): Upgrade `ion-java` dep to 1.11.11 (from 1.11.10)
* [#628](../../jackson-dataformats-binary/issues/628): Uncommon parent pom dependency configuration in Jackson 2.20/3.0
* [#629](../../jackson-dataformats-binary/issues/629): Unnecessary `IOException` in `IonObjectMapper` method signatures

#### Protobuf

* [#73](../../jackson-dataformats-binary/issues/73): Cannot resolve inner types in protoc definitions
* [#598](../../jackson-dataformats-binary/issues/598): Protobuf parser state handling wrong for implicit close (END_OBJECT)
* [#628](../../jackson-dataformats-binary/issues/628): Uncommon parent pom dependency configuration in Jackson 2.20/3.0

#### Smile

* [#619](../../jackson-dataformats-binary/issues/619): Add `isEnabled()` methods for format-specific features to mappers
* [#628](../../jackson-dataformats-binary/issues/628): Uncommon parent pom dependency configuration in Jackson 2.20/3.0
* [#649](./../jackson-dataformats-binary/issues/649): `StreamReadConstraints.maxDocumentLength` not checked when creating parser with fixed buffer

#### TOML

* [#581](../../jackson-dataformats-text/issues/581): Add `isEnabled()` methods for format-specific features to mappers
* [#608](../../jackson-dataformats-text/pull/608): Fix issue with UTF-8 surrogate pair decoding

#### [XML](../../jackson-dataformat-xml)

* [#780](../../jackson-dataformat-xml/issues/780): Add `isEnabled()` methods for format-specific features to mappers

#### YAML

* [#568](../../jackson-dataformats-text/issues/568): YAML - ScannerException on block scalar "\n"
* [#581](../../jackson-dataformats-text/issues/581): Add `isEnabled()` methods for format-specific features to mappers
* [#590](../../jackson-dataformats-text/issues/590): Upgrade to the latest version of SnakeYAML Engine (3.0.1)
* [#596](../../jackson-dataformats-text/pull/596): Port `YAMLAnchorReplayingFactory` from 2.x and improve it to handle nested anchors
* [#608](../../jackson-dataformats-text/pull/608): Fix issue with UTF-8 surrogate pair decoding
* [#609](../../jackson-dataformats-text/pull/609): Catch and rethrow yaml engine internal exception on generation

### Changes, data types

#### Guava

* [#211](../../jackson-datatypes-collections/issues/211): `GuavaMultimapDeserializer` does not respect `JsonFormat.Feature.ACCEPT_SINGLE_VALUE_AS_ARRAY`
* [#215](../../jackson-datatypes-collections/pull/215): Add special handling for 0 and 1 size Guava immutable collections
* [#218](../../jackson-datatypes-collections/pull/218): Fix input mismatch error message in `RangeDeserializer`
* [#221](../../jackson-datatypes-collections/pull/221): Add try catch for guava deserializers
* [#223](../../jackson-datatypes-collections/pull/223): Catch and re-throw `IllegalArgumentException` for `Range` construction

#### Eclipse-collections

* [#219](../../jackson-datatypes-collections/pull/219): Improve error handling for number parsing

#### Hibernate

* [#199](../../jackson-datatype-hibernate/issues/199): Switch to reload4j in tests

#### Joda Money

* [#581](../../jackson-datatypes-misc/pull/76): Add field-level amount representation for Joda-Money (`@JodaMoney` annotation)

### Changes, Other modules

#### Afterburner

* [#317](../../jackson-modules-base/issues/317): Update byte-buddy to latest (1.17.8) from 1.15.1

#### Blackbird

* [#334](../../jackson-modules-base/issues/334): `BlackbirdModule` does not implement `java.io.Serializable`

#### [JSON Schema](../../jackson-module-jsonSchema/)

* [#166](../../jackson-module-jsonSchema/issues/166): Support Jackson 3

#### Mr Bean

* [#317](../../jackson-modules-base/issues/317): Update byte-buddy to latest (1.17.8) from 1.15.1
* [#320](../../jackson-modules-base/issues/320): Remove `byte-buddy` shading from 3.1 MrBean

## Changes, Providers

### [JAX-RS Providers](../../jackson-jaxrs-providers)

* [#162](../../jackson-jaxrs-providers/pull/162): Fix errant “accept anything” handling of providers
* [#226](../../jackson-jaxrs-providers/issues/226): Add constructor accepting `JsonMapperConfigurator` to `Jackson(Jaxb)JsonProvider`

### [Jakarta-RS Providers](../../jackson-jakarta-rs-providers)

* [#63](../../jackson-jakarta-rs-providers/pull/63): Add constructors accepting `[Format]MapperConfigurator` to providers
* [#64](../../jackson-jakarta-rs-providers/issues/64): Fix errant “accept anything” handling of providers

## Changes, JVM Languages

### Kotlin

* [#1077](../../jackson-module-kotlin/pull/1077): Increase deprecation level of NewStrictNullChecks due to version upgrade

### Scala

* [#787](https://github.com/FasterXML/jackson-module-scala/issues/787) support JsonInclude filter for Scala collections

### Changes, other

N/A
