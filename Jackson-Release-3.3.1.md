Patch version of [3.3](Jackson-Release-3.3), under development as of November 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1824](../../jackson-core/issues/1824): Concurrent `BufferRecycler.releaseToPool()` calls can return the same recycler more than once
* [#1828](../../jackson-core/issues/1828): `JsonParser.getDecimalValue()` throws raw `NumberFormatException` for out-of-range exponent (instead of `StreamReadException`)
* [#1835](../../jackson-core/pull/1835): Don't merge failed `ByteQuadsCanonicalizer` child into root table
* [#1838](../../jackson-core/pull/1838): Escape custom quote char in `SerializableString` name and value writes
* [#1839](../../jackson-core/pull/1839): Skip Objects in excluded Array elements in `FilteringGeneratorDelegate`
* [#1840](../../jackson-core/pull/1840): Improve `ByteQuadsCanonicalizer` hash mixing for long property names [GHSA-qfgh-52x5-cx93]
* [#1841](../../jackson-core/pull/1841): Improve `BinaryNameMatcher` hash mixing for long property names
* [#1846](../../jackson-core/pull/1846): `FilteringParserDelegate` drops property name with `INCLUDE_NON_NULL`
* [#1851](../../jackson-core/pull/1851): Make `BinaryNameMatcher` long-name hash consistent with `ByteQuadsCanonicalizer`
* [#1866](../../jackson-core/issues/1866): Non-blocking `nextNameMatch()` returns `MATCH_END_OBJECT` on `NOT_AVAILABLE` after nested Object end
* [#1905](../../jackson-core/pull/1905): Stale `currentToken()` in `FilteringParserDelegate` for empty Array/Object

#### [Databind](../../jackson-databind)

* [#6426](../../jackson-databind/issues/6426): Varargs delegating `@JsonCreator` fails with "Cannot cast [Ljava.lang.String; to java.lang.String"
* [#6437](../../jackson-databind/issues/6437): `OptionalInt`/`OptionalLong`/`OptionalDouble` deserializers report `AccessPattern.ALWAYS_NULL` but return an empty Optional
* [#6443](../../jackson-databind/issues/6443): JDK deserialization of a `JsonNode` with a negative length prefix throws `NegativeArraySizeException` instead of an `IOException`
* [#6461](../../jackson-databind/issues/6461): `ReferenceTypeDeserializer` NPE when updating with a value deserializer whose `supportsUpdate()` returns `null` (the default)
* [#6463](../../jackson-databind/issues/6463): `TypeFactory.constructSpecializedType()` throws `IndexOutOfBoundsException` for a raw nested type argument in the subtype's supertype
* [#6482](../../jackson-databind/issues/6482): Avoid re-buffering content read from `TokenBuffer` into another `TokenBuffer` [CVE-2026-142546]
* [#6484](../../jackson-databind/issues/6484): `configureForJackson2()` is missing `MapperFeature.DEFAULT_VIEW_INCLUSION` setting
* [#6490](../../jackson-databind/issues/6490): `@JsonAnySetter` on a method creates and adapts a new `MethodHandle` per call (`AnnotatedMethod.callOnWith`)
* [#6496](../../jackson-databind/issues/6496): Polymorphic type validation should use resolved content types if possible (not raw) [GHSA-268j-6pjg-73vh]
* [#6515](../../jackson-databind/pull/6515): Make `JsonNode.at(JsonPointer)` iterative to avoid StackOverflowError on deep pointers
* [#6529](../../jackson-databind/issues/6529): `List<String>` silently flattens nested arrays (`[["a","b"],"c"]` → `["a","b"]`) since 3.1.0
* [#6543](../../jackson-databind/issues/6543): `InnerClassProperty.deserializeAndSet` leaves non-object tokens unconsumed: silently truncates outer bean in 2.x and throws `MismatchedInputException` blaming outer class in 3.x
* [#6563](../../jackson-databind/pull/6563): Polymorphic deduction must not accept type ids from input [CVE-2026-150521]

### Changes, data formats

#### Avro

* [#906](../../jackson-dataformats-binary/pull/906): Do not initialize class named by Avro schema when resolving its full name
* [#908](../../jackson-dataformats-binary/issues/908): `AvroSchemaHelper.getFullName()` probes for nested classes with different ClassLoader than databind uses to load them
* [#915](../../jackson-dataformats-binary/pull/915): Skip Arrays with zero-length elements in `skipChildren()` without  iterating

#### CBOR

* [#912](../../jackson-dataformats-binary/pull/912): Do not read CBOR 32-bit lengths >= 2^31 as indefinite length

#### CSV

* [#793](../../jackson-dataformats-text/pull/793): Fix "Internal error" message for header column limit
* [#795](../../jackson-dataformats-text/pull/795): Add `CsvSchema.withMaxColumns(int)` to make header column limit configurable

#### Ion

* [#907](../../jackson-dataformats-binary/pull/907): Avoid slow `BigDecimal` math converting Ion timestamps to `Instant`
* [#911](../../jackson-dataformats-binary/pull/911): Enforce `maxNestingDepth` when reading `IonValue`

#### Smile

* [#923](../../jackson-dataformats-binary/issues/923): Non-blocking `nextNameMatch()` returns `MATCH_END_OBJECT` on `NOT_AVAILABLE` after nested Object end

### Changes, Other modules

#### Afterburner

* [#406](../../jackson-modules-base/pull/406): Afterburner: honor `@JsonApplyView` on fields and getters

#### Blackbird

* [#378](../../jackson-modules-base/issues/378): Record codegen gated off for generic record components
* [#380](../../jackson-modules-base/issues/380): Record codegen falls back to stock creator when a component is absent
* [#390](../../jackson-modules-base/issues/390): Property inlined as scalar when its serializer or deserializer is the stock one of a different scalar type

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#226](../../jackson-jr/issues/226): Reading `List<int[]>` or `int[][]` fails on `null` elements, misleading error for scalar elements
* [#229](../../jackson-jr/issues/229): `JSON.beanFrom(Map.class, ...)` fails with `IndexOutOfBoundsException`
* [#237](../../jackson-jr/pull/237): Read null Byte/Short/Character as `null`, reject out-of-range byte/short
