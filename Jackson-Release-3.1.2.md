Patch version of [3.1](Jackson-Release-3.1), under development as of April 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1561](../../jackson-core/issues/1561): Javadoc for 3.1.0 doesn't work (build with JDK 21)

#### [Databind](../../jackson-databind)

* [#5857](../../jackson-databind/issues/5857): `TypeFactory._fromParamType` `StackOverflowError` with mutually recursive generic bounds (regression in 3.1.0)
* [#5865](../../jackson-databind/issues/5865): `@JsonIgnoreProperties` does not work alongside `DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES`
* [#5867](../../jackson-databind/pull/5867): Fix `Map.Entry` deserialization for property-level `Shape.NATURAL` override
* [#5870](../../jackson-databind/issues/5870): `EnumMap` and `EnumSet` properties ignore `@JsonDeserialize(contentConverter)`
* [#5884](../../jackson-databind/issues/5884): Exception when using `@JsonUnwrapped` alongside with `@JsonAlias` on another property
* [#5891](../../jackson-databind/issues/5891): `EnumMapDeserializer._deserializeUsingProperties()` corrupts parser state after skipping unknown enum keys

### Changes, data formats

#### [CBOR](../../jackson-dataformats-binary)

* [#686](../../jackson-dataformats-binary/issues/686): `CBORParser._finishLongTextAscii` returns negative length when `TextBuffer` segment > I/O buffer, leaving non-ASCII byte unconsumed
