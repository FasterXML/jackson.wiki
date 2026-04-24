Patch version of [2.21](Jackson-Release-2.21), under development as of April 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1581](../../jackson-core/issues/1581): `NonBlockingByteBufferParser`: Unexpected Illegal surrogate character when parsing field names
* [#1597](../../jackson-core/pull/1597): Rework 3rd party licenses in jar
* [#1602](../../jackson-core/issues/1602): `UTF8DataInputJsonParser` needs to enforce `StreamReadConstraints.maxNameLength` limit

#### [Databind](../../jackson-databind)

* [#5840](../../jackson-databind/issues/5840): Jackson 2.21 throws Conflicting property-based creators if both default (0-arg) and multi-arg constructor annotated
* [#5870](../../jackson-databind/issues/5870): `EnumMap` and `EnumSet` properties ignore `@JsonDeserialize(contentConverter)`
* [#5891](../../jackson-databind/issues/5891): `EnumMapDeserializer._deserializeUsingProperties()` corrupts parser state after skipping unknown enum keys
* [#5898](../../jackson-databind/issues/5898): `DoubleDeserializer` rejects "+INF"/"+Infinity" despite accepting "INF"/"Infinity" and "-INF"/"-Infinity"
* [#5923](../../jackson-databind/issues/5923): Deserialization behavior change with Records, `@JsonCreator` and `@JsonValue`

### Changes, data formats

#### [CBOR](../../jackson-dataformats-binary)

* [#686](../../jackson-dataformats-binary/issues/686): `CBORParser._finishLongTextAscii` returns negative length when `TextBuffer` segment > I/O buffer, leaving non-ASCII byte unconsumed

### Changes, Other modules

#### Blackbird

* [#339](../../jackson-modules-base/issues/339): `@JsonView` deserialization filtering is broken when `BlackbirdModule` is registered
