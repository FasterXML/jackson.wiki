Patch version of [3.1](Jackson-Release-3.1), released on November 24, 2026.

Following fixes are included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1782](../../jackson-core/issues/1782): Overlong 2- and 3-byte UTF-8 sequences in String values and comments are decoded instead of rejected
* [#1784](../../jackson-core/issues/1784): UTF-8 parsers may return wrong cached property name for names containing 0xFF bytes
* [#1787](../../jackson-core/issues/1787): `CharTypes#charToHex` handles non-ASCII incorrectly
* [#1792](../../jackson-core/pull/1792): Validate maxStringLength for string values in `getString(Writer)`
* [#1794](../../jackson-core/issues/1794): `maxStringLength` not enforced by `getBinaryValue()` when decoding Base64 directly from input
* [#1795](../../jackson-core/issues/1795): `UTF8DataInputJsonParser` accepts any control character as white space between tokens
* [#1800](../../jackson-core/pull/1800): Don't read past end of `byte[]` slice for UTF-16 input in `ByteSourceJsonBootstrapper`
* [#1813](../../jackson-core/issues/1813): `getDoubleValue()` returns `0.0` after `getNumberType()`, `getFloatValue()` for floating-point value
* [#1814](../../jackson-core/issues/1814): `getBigIntegerValue()` fails after `getNumberType()`, `getDoubleValue()`/`getFloatValue()` for `BigInteger`
* [#1815](../../jackson-core/issues/1815): Stale `BigDecimal` from previous token returned by `getBigIntegerValue()` after `getNumberType()`
* [#1828](../../jackson-core/issues/1828): `JsonParser.getDecimalValue()` throws raw `NumberFormatException` for out-of-range exponent (instead of `StreamReadException`)
* [#1835](../../jackson-core/pull/1835): Don't merge failed `ByteQuadsCanonicalizer` child into root table
* [#1838](../../jackson-core/pull/1838): Escape custom quote char in `SerializableString` name and value writes

#### [Databind](../../jackson-databind)

* [#6077](../../jackson-databind/issues/6077): `FAIL_ON_UNEXPECTED_VIEW_PROPERTIES` not being respected with constructor-backed properties
* [#6210](../../jackson-databind/issues/6210): `@JsonAlias` ignored in enum if `@JsonValue` is present
* [#6295](../../jackson-databind/issues/6295): `@JsonInclude(NON_DEFAULT)` omits a changed array property when the default array contains `null`
* [#6296](../../jackson-databind/issues/6296): Duplicate properties merged under the wrong key in non-vanilla `UntypedObjectDeserializer`
* [#6300](../../jackson-databind/issues/6300): NPE when a `DeserializationProblemHandler` returns `null` for `byte[]` (single value unwrapped) and `char[]` elements
* [#6305](../../jackson-databind/issues/6305): `InetSocketAddress` deserialization ignores text after the closing bracket of an IPv6 address
* [#6306](../../jackson-databind/issues/6306): NPE serializing `@JsonIdentityReference(alwaysAsId = true)` to an object whose id is `null`
* [#6309](../../jackson-databind/issues/6309): NPE serializing an Enum whose `toString()` returns `null`
* [#6315](../../jackson-databind/issues/6315): Map key deserializers should apply same type checks as bean deserializers
* [#6329](../../jackson-databind/pull/6329): Add JDK-bundled RowSet gadget siblings to deserialization deny-list
* [#6332](../../jackson-databind/issues/6332): `@JsonUnwrapped` drops/rejects the type id property of a polymorphic unwrapped value
* [#6338](../../jackson-databind/issues/6338): `readerForUpdating()` ignores `@JsonSetter(nulls = Nulls.SKIP)` for creator properties: existing value is overwritten with `null`
* [#6339](../../jackson-databind/issues/6339): Enum aliases from an appended `AnnotationIntrospector` are discarded: `JacksonAnnotationIntrospector.findEnumAliases()` overwrites every slot
* [#6342](../../jackson-databind/issues/6342): `@JacksonStdImpl` on `BooleanSerializer.AsNumber` (3.1.6) makes Blackbird write primitive boolean getters as true/false instead of 1/0
* [#6350](../../jackson-databind/issues/6350): `allowSubTypesWithExplicitDeserializer()` denies `java.sql.Date` and `java.sql.Timestamp`: `hasExplicitDeserializerFor()` returns `false` for them
* [#6422](../../jackson-databind/pull/6422): Make `MapperFeature.BLOCK_UNSAFE_POLYMORPHIC_BASE_TYPES` apply to Default Typing [CVE-2026-142548]
* [#6426](../../jackson-databind/issues/6426): Varargs delegating `@JsonCreator` fails with "Cannot cast [Ljava.lang.String; to java.lang.String"
* [#6437](../../jackson-databind/issues/6437): `OptionalInt`/`OptionalLong`/`OptionalDouble` deserializers report `AccessPattern.ALWAYS_NULL` but return an empty Optional
* [#6443](../../jackson-databind/issues/6443): JDK deserialization of a `JsonNode` with a negative length prefix throws `NegativeArraySizeException` instead of an `IOException`
* [#6461](../../jackson-databind/issues/6461): `ReferenceTypeDeserializer` NPE when updating with a value deserializer whose `supportsUpdate()` returns `null` (the default)
* [#6463](../../jackson-databind/issues/6463): `TypeFactory.constructSpecializedType()` throws `IndexOutOfBoundsException` for a raw nested type argument in the subtype's supertype

### Changes, data formats

#### Avro

* [#896](../../jackson-dataformats-binary/pull/896): Reject negative byte size of skipped Avro Array/Map block
* [#901](../../jackson-dataformats-binary/pull/901): Read `string` values and Map keys in chunks in Apache Avro decoder
* [#906](../../jackson-dataformats-binary/pull/906): Do not initialize class named by Avro schema when resolving its full name
* [#907](../../jackson-dataformats-binary/pull/907): Avoid slow `BigDecimal` math converting Ion timestamps to `Instant`
* [#908](../../jackson-dataformats-binary/issues/908): `AvroSchemaHelper.getFullName()` probes for nested classes with different ClassLoader than databind uses to load them
* [#915](../../jackson-dataformats-binary/pull/915): Skip Arrays with zero-length elements in `skipChildren()` without iterating

#### CBOR

* [#876](../../jackson-dataformats-binary/issues/876): `nextNameMatch()` mixes up unknown property names differing only by NUL bytes (unpadded symbol-table lookup)
* [#882](../../jackson-dataformats-binary/issues/882): `nextNameMatch()` does not pop stringref nesting on `END_OBJECT`, resolves later stringrefs against wrong namespace
* [#870](../../jackson-dataformats-binary/issues/870): Reject 0xFF lead byte in last quad of property names
* [#888](../../jackson-dataformats-binary/issues/888): `nextFieldName(SerializableString)` matches against JSON-escaped name bytes (`asQuotedUTF8()`)
* [#912](../../jackson-dataformats-binary/pull/912): Do not read CBOR 32-bit lengths >= 2^31 as indefinite length

#### Ion

* [#911](../../jackson-dataformats-binary/pull/911): Enforce `maxNestingDepth` when reading `IonValue`

#### Protobuf

* [#874](../../jackson-dataformats-binary/issues/874): `nextName()` / `nextNameMatch()` do not skip an unread string value, decode its bytes as the next tag
* [#879](../../jackson-dataformats-binary/issues/879): `nextName()` / `nextNameMatch()` fast paths skip per-token state reset done by `nextToken()` (stale number, wrong token location)
* [#881](../../jackson-dataformats-binary/issues/881): Known field after a skipped unknown field gets wrong wire type / state / location, differently per `nextToken()` / `nextName*()`

#### Smile

* [#869](../../jackson-dataformats-binary/issues/869): Reject 0xFF lead byte in last quad of property names
* [#873](../../jackson-dataformats-binary/issues/873): `nextNameMatch()` misreads short non-ASCII property names (input not advanced on symbol-table hit, wrong quad count)
* [#888](../../jackson-dataformats-binary/issues/888): `nextFieldName(SerializableString)` matches against JSON-escaped name bytes (`asQuotedUTF8()`)
* [#895](../../jackson-dataformats-binary/pull/895): Enforce `maxNestingDepth` in non-blocking Smile parser

#### TOML

* [#663](../../jackson-dataformats-text/issues/663): TOML parser: int64 max value parsed as truncated long

### Changes, Other modules

#### Blackbird

* [#363](../../jackson-modules-base/issues/363): Blackbird ignores `@JsonSetter(nulls = Nulls.SKIP)` for properties of beans with a properties-based creator
* [#364](../../jackson-modules-base/pull/364): Blackbird: use generated setters for builder-based deserialization
* [#366](../../jackson-modules-base/pull/366): Blackbird: skip generated setters the accessor can't call
* [#367](../../jackson-modules-base/pull/367): Blackbird: avoid retrying failed bean setters
* [#375](../../jackson-modules-base/pull/375): Blackbird: use generated accessors for primitive double properties
* [#377](../../jackson-modules-base/pull/377): Don't generate getters for inaccessible getters made accessible

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#223](../../jackson-jr/issues/223): Reading `List<List<X>>` or `List<String[]>` never returns when an element isn't an array
