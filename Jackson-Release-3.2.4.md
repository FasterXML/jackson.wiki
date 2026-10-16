Patch version of [3.2](Jackson-Release-3.2), under development as of September 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1683](../../jackson-core/issues/1683): JSON`\uXXXX` escape accepts lone surrogates in field names for `ReaderBasedJsonParser`
* [#1724](../../jackson-core/issues/1724): `InvocationTargetException` cause may produce misleading messages in `wrapWithPath()`
* [#1728](../../jackson-core/issues/1728): Error message drops high bits from supplementary code points
* [#1730](../../jackson-core/pull/1730): Make `FilteringGeneratorDelegate` handle embedded objects, typed arrays and raw/binary values consistently
* [#1742](../../jackson-core/issues/1742): Non-blocking parser returns `NOT_AVAILABLE` with `needMoreInput()` false when a feed ends inside an escaped surrogate pair in a property name
* [#1744](../../jackson-core/issues/1744): `UTF8DataInputJsonParser` fails on JSON-escaped surrogate pairs in property names
* [#1746](../../jackson-core/issues/1746): Non-blocking parser rejects leading-decimal-point numbers after `,` or `:` with `ALLOW_LEADING_DECIMAL_POINT_FOR_NUMBERS`
* [#1748](../../jackson-core/issues/1748): Unquoted non-ASCII property names fail in UTF-8 byte parsers with `ALLOW_UNQUOTED_FIELD_NAMES`
* [#1750](../../jackson-core/issues/1750): `ALLOW_UNESCAPED_CONTROL_CHARS` ignored for single-quoted string values in UTF-8 byte parsers
* [#1756](../../jackson-core/issues/1756): Non-blocking parser does not decode multi-byte UTF-8 character after backslash escape
* [#1765](../../jackson-core/issues/1765): Non-blocking parser: enforce hex number length check consistently [CVE-2026-110729]

#### [Databind](../../jackson-databind)

* [#6146](../../jackson-databind/pull/6146): Honor `@JsonIgnoreProperties` for Creator props on builder and external-type-id paths
* [#6206](../../jackson-databind/pull/6206): Report cycle through `@JsonValue` accessor as `DatabindException`
* [#6225](../../jackson-databind/issues/6225): `ArrayStoreException` for Builder-based type with Object Id when a forward reference in a typed array is resolved by a later element of the same array
* [#6227](../../jackson-databind/issues/6227): `BeanDescription.findProperties()` is not thread-safe when called concurrently on the same (shared/cached) instance
* [#6232](../../jackson-databind/pull/6232): Validate number length when coercing `StringNode` to number
* [#6236](../../jackson-databind/issues/6236): `withFormat()` of `Month`, `MonthDay`, `Year`, `YearMonth` serializers drops `JsonFormat.Shape`
* [#6240](../../jackson-databind/issues/6240): `@JsonValue` ignored on getter also annotated with `@JsonKey`
* [#6246](../../jackson-databind/pull/6246): Retain case-insensitivity of Creator properties in `PropertyBasedCreator.renameAll()`
* [#6249](../../jackson-databind/pull/6249): Avoid NPE when parser reports `VALUE_STRING` with `null` text
* [#6252](../../jackson-databind/issues/6252): `@JsonIgnoreProperties` / `@JsonIncludeProperties` not applied to `EnumMap` (and `Map<Enum,V>`) properties
* [#6261](../../jackson-databind/issues/6261): Support `@JsonView` on properties-based Creator parameters of `Enum`, `Map` and `EnumMap` types
* [#6273](../../jackson-databind/issues/6273): Deserializing empty Locale map keys fails
* [#6287](../../jackson-databind/pull/6287): Validate type parameters and array element types of type ids [CVE-2026-110879]

### Changes, dataformats

#### Avro

* [#797](../../jackson-dataformats-binary/issues/797): Apache decoder fails with `UnsupportedOperationException` when `AvroParser.Feature.AVRO_BUFFERING` disabled
* [#816](../../jackson-dataformats-binary/pull/816): Validate union index in `UnionReader.nextToken()`
* [#819](../../jackson-dataformats-binary/issues/819): Avro `bytes` value allocated to declared length before checking available content [CVE-2026-104015]
* [#845](../../jackson-dataformats-binary/issues/845): Avro parsers' `getText(Writer)` write wrong text for numeric tokens, NPE for binary; `ApacheAvroParserImpl.getText()` returns stale text for non-String scalars
* [#852](../../jackson-dataformats-binary/issues/852): `skipMap()` / `skipArray()` on `Decoder` passed to `@AvroEncode` `CustomEncoding` misreads data
* [#855](../../jackson-dataformats-binary/issues/855):  `arrayNext()` / `mapNext()` on `Decoder` passed to `@AvroEncode` `CustomEncoding` lose elements and the following field

#### CBOR

* [#821](../../jackson-dataformats-binary/issues/821): `CBORParser.TagList` should grow its backing array geometrically [CVE-2026-106554]
* [#842](../../jackson-dataformats-binary/issues/842): `CBORGenerator` writes wrong exponent for `BigDecimal` with scale `Integer.MIN_VALUE`
* [#844](../../jackson-dataformats-binary/issues/844): `CBORParser.getText(Writer)` writes stale text for numeric tokens, NPE for binary

#### Ion

* [#818](../../jackson-dataformats-binary/pull/818): Report corrupt Ion content for String/Symbol value without text

#### Protobuf

* [#817](../../jackson-dataformats-binary/pull/817): Improve length validation for length-prefixed values in `ProtobufParser` [CVE-2026-104016][CVE-2026-104017][CVE-2026-110747]
* [#846](../../jackson-dataformats-binary/issues/846): `ProtobufParser.getText(Writer)` writes stale text for numeric tokens, NPE for binary

#### Smile

* [#825](../../jackson-dataformats-binary/issues/825): Non-blocking Smile parser should validate raw binary length and not pre-allocate full buffer [CVE-2026-104895]
* [#830](../../jackson-dataformats-binary/issues/830): Non-blocking Smile parser silently drops truncated root-level value at end-of-input
* [#831](../../jackson-dataformats-binary/issues/831): Non-blocking Smile parser reports wrong `currentLocation()` / `currentTokenLocation()` byte offsets
* [#833](../../jackson-dataformats-binary/issues/833): Non-blocking `_decodeShortUnicodeText()` reads past declared String length on truncated UTF-8 sequence
* [#834](../../jackson-dataformats-binary/issues/834): `SmileGenerator` silently writes wrong `BigDecimal` scale outside [-2^30, 2^30-1]
* [#835](../../jackson-dataformats-binary/issues/835): `SmileParser.getText(Writer)` writes stale text for numeric tokens
* [#838](../../jackson-dataformats-binary/issues/838): Non-blocking Smile parser requires a header after a root-level scalar value (rejects end marker, following root values)

#### TOML

* [#726](../../jackson-dataformats-text/pull/726): Fix `TomlGenerator.writeString(char[],int,int)` index bug when escaping needed
* [#746](../../jackson-dataformats-text/pull/746): Fix remaining `TomlGenerator` String write issues

### Changes, data types

#### [Joda](../../jackson-datatype-joda)

* [#190](../../jackson-datatype-joda/pull/190): Reject out-of-range int in `PeriodDeserializer` object form

### [Jakarta-RS Providers](../../jackson-jakarta-rs-providers)

* [#76](../../jackson-jakarta-rs-providers/pull/76): Widen `jakarta.ws.rs` import range for Jakarta EE 11
