Version 2.6.0 was released July 17th, 2015.
It is a "minor" release following 2.5, meaning that it adds new functionality but be backwards compatible with earlier 2.x releases.

## Patches

Beyond initial 2.6.0 (described here), following patch releases have been made or are planned:

* [2.6.1](Jackson-Release-2.6.1) (09-Aug-2015)
* [2.6.2](Jackson-Release-2.6.2) (not yet released)

### Changes: compatibility

No changes to JDK requirements or baseline requirements/supports for external platforms (like Android or Scala versions)

### Changes, core

#### [Annotations](../../jackson-annotations)

* [#43](../../jackson-annotations/issues/43): Add `@JsonFormat(with=Feature.xxx)` to support things like `DeserializationFeature.WRITE_SINGLE_ELEM_ARRAYS_UNWRAPPED` on per-property basis.
* [#58](../../jackson-annotations/issues/58): Add new properties for `@JsonIgnoreProperties`, "allowGetters", "allowSetters"
* [#60](../../jackson-annotations/issues/60): Add new value type, `OptBoolean`, for "optional booleans", to support proper handling and usage of default values, not just explicit true/false.
* [#61](../../jackson-annotations/issues/61): Add new property, `@JsonProperty.access` (and matching enum) to support read-only/write-only properties
* [#64](../../jackson-annotations/issues/64): Add `@Documented` for `@JsonPropertyDescription`

#### [Streaming](../../jackson-core)

* [#137](../../jackson-core/issues/137): Allow filtering content read via `JsonParser` by specifying `JsonPointer`; uses new class `com.fasterxml.jackson.core.filter.FilteringParserDelegate` (and related, `TokenFilter`)
* [#177](../../jackson-core/issues/177): Add a check so `JsonGenerator.writeString()` won't work if `writeFieldName()` expected.
* [#182](../../jackson-core/issues/182): Inconsistent `TextBuffer.getTextBuffer()` behavior
* [#185](../../jackson-core/issues/185): Allow filtering content written via `JsonGenerator` by specifying `JsonPointer`; uses new class `com.fasterxml.jackson.core.filter.FilteringGeneratorDelegate` (and related, `TokenFilter`)
* [#188](../../jackson-core/issues/188): `JsonParser.getValueAsString()` should return field name for `JsonToken.FIELD_NAME`, not `null`
* [#189](../../jackson-core/issues/189): Add `JsonFactory.Feature.USE_THREAD_LOCAL_FOR_BUFFER_RECYCLING` (default: true), which may be disabled to prevent use of ThreadLocal-based buffer recyling.
* [#195](../../jackson-core/issues/#195): Add `JsonGenerator.getOutputBuffered()` to find out amount of content buffered, not yet flushed.
* [#196](../../jackson-core/issues/196): Add support for `FormatFeature` extension, for format-specifc Enum-backed parser/generator options
* Other:
    * Minor improvement to construction of "default PrettyPrinter": now overridable by data format modules
    * Implement a new yet more optimized symbol table for byte-backed parsers
    * Add `JsonParser.Feature.IGNORE_UNDEFINED`, useful for data formats like protobuf

#### [Databind](../../jackson-databind)

* [#77](../../jackson-databind/issues/77): Allow injection of 'transient' fields
* [#95](../../jackson-databind/issues/95): Allow read-only properties with `@JsonIgnoreProperties(allowGetters=true)`
* [#296](../../jackson-databind/issues/296): Serialization of transient fields with public getters (add `MapperFeature.PROPAGATE_TRANSIENT_MARKER`)
* [#312](../../jackson-databind/issues/312): Support Type Id mappings where two ids map to same Class
* [#348](../../jackson-databind/issues/348): `ObjectMapper.valueToTree()` does not work with `@JsonRawValue`
* [#504](../../jackson-databind/issues/504): Add `DeserializationFeature.USE_LONG_FOR_INTS`
* [#624](../../jackson-databind/issues/624): Allow setting external `ClassLoader` to use, via `TypeFactory`
* [#649](../../jackson-databind/issues/649): Make `BeanDeserializer` use new `parser.nextFieldName()` and `.hasTokenId()` methods
* [#664](../../jackson-databind/issues/664): Add `DeserializationFeature.ACCEPT_FLOAT_AS_INT` to prevent coercion of floating point numbers int `int`/`long`/`Integer`/`Long`
* [#677](../../jackson-databind/issues/677): Specifying `Enum` value serialization using `@JsonProperty`
* [#688](../../jackson-databind/issues/688): Provide a means for an ObjectMapper to discover mixin annotation classes on demand
* [#689](../../jackson-databind/issues/689): Add `ObjectMapper.setDefaultPrettyPrinter(PrettyPrinter)`
* [#696](../../jackson-databind/issues/696): Copy constructor does not preserve `_injectableValues`
* [#698](../../jackson-databind/issues/698): Add support for referential types (`ReferenceType`)
* [#700](../../jackson-databind/issues/700): Cannot Change Default Abstract Type Mapper from LinkedHashMap
* [#725](../../jackson-databind/issues/725): Auto-detect multi-argument constructor with implicit names if it is the only visible creator
* [#727](../../jackson-databind/issues/727): Improve `ObjectWriter.forType()` to avoid forcing base type for container types
* [#734](../../jackson-databind/issues/734): Add basic error-recovery for `ObjectReader.readValues()`
* [#737](../../jackson-databind/issues/737): Add support for writing raw values in `TokenBuffer`
* [#740](../../jackson-databind/issues/740): Ensure proper `null` (as empty) handling for `AtomicReference`
* [#743](../../jackson-databind/issues/743): Add `RawValue` helper type, for piping raw values through `TokenBuffer`
* [#756](../../jackson-databind/issues/756): Disabling SerializationFeature.FAIL_ON_EMPTY_BEANS does not affect `canSerialize()`
* [#762](../../jackson-databind/issues/762): Add `ObjectWriter.withoutRootName()`, `ObjectReader.withoutRootName()`
* [#777](../../jackson-databind/issues/777): Allow missing build method if its name is empty ("")
* [#781](../../jackson-databind/issues/781): Support handling of `@JsonProperty.required` for Creator methods
* [#787](../../jackson-databind/issues/787): Add `ObjectMapper setFilterProvider(FilterProvider)` to allow chaining
* [#790](../../jackson-databind/issues/790): Add `JsonNode.equals(Comparator<JsonNode>, JsonNode)` to support configurable/external equality comparison
* [#794](../../jackson-databind/issues/794): Add `SerializationFeature.WRITE_DATES_WITH_ZONE_ID` to allow inclusion/exclusion of timezone id for date/time values (as opposed to timezone offset)
* [#795](../../jackson-databind/issues/795): Converter annotation not honored for abstract types
* [#810](../../jackson-databind/issues/810): Force value coercion for `java.util.Properties`, so that values are `String`s
* [#811](../../jackson-databind/issues/811): Add new option, `JsonInclude.Include.NON_ABSENT` (to support exclusion of JDK8/Guava Optionals)
* [#813](../../jackson-databind/issues/813): Add support for new property of `@JsonProperty.access` to support read-only/write-only use cases
* [#820](../../jackson-databind/issues/820): Add new method for `ObjectReader`, to bind from JSON Pointer position
* [#824](../../jackson-databind/issues/824): Contextual `TimeZone` changes don't take effect wrt `java.util.Date`, `java.util.Calendar` serialization
* [#827](../../jackson-databind/issues/827): Fix for polymorphic custom map key serializer
* [#840](../../jackson-databind/issues/840): Change semantics of `@JsonPropertyOrder(alphabetic)` to only count `true` value
* [#848](../../jackson-databind/issues/848): Custom serializer not used if POJO has `@JsonValue`
* [#849](../../jackson-databind/issues/849): Possible problem with `NON_EMPTY` exclusion, `int`s, `Strings`
* [#868](../../jackson-databind/issues/868): Annotations are lost in the case of duplicate methods

### Changes, Data formats

#### [CSV](../../jackson-dataformat-csv)

* [#72](../../jackson-dataformat-csv/issues/72): Recognize the configured "null value" (String) also in reader-infrastructure.
* [#74](../../jackson-dataformat-csv/issues/74): Problems with ordering, `@JsonPropertyOrder` losing alphabetic ordering
* [#83](../../jackson-dataformat-csv/issues/83): Serializing List with null values leads to corrupt CSV

#### [Protobuf](../../jackson-dataformat-protobuf)

The very first official release!

#### [YAML](../../jackson-dataformat-yaml)

* [#35](../../jackson-dataformat-yaml/issues/35): Add `YAMLGenerator.Feature.SPLIT_LINES` to allow controlling whether `SnakeYAML` splits longer text blocks with line breaks or not
    * Also: upgrade to SnakeYAML 1.15

### Changes, Jackson jr

* [#24](../../jackson-jr/issues/24): `String`/`byte[]` composers can not write POJOs (ObjectCodec not linked)
* Other
    * Minor performance optimizations (+10-20% throughput), using new jackson-core 2.6 methods for reading, writing

### Changes, JAX-RS

* [#39](../../jackson-jaxrs-providers/issues/39): Build alternate jars with qualifier "no-metainf-services", which do NOT include `META-INF/services` metadata for auto-registration
