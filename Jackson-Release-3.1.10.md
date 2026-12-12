Patch version of [3.1](Jackson-Release-3.1), under development as of December 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1839](../../jackson-core/pull/1839): Skip Objects in excluded Array elements in `FilteringGeneratorDelegate`
* [#1840](../../jackson-core/pull/1840): Improve `ByteQuadsCanonicalizer` hash mixing for long property names [GHSA-qfgh-52x5-cx93]
* [#1841](../../jackson-core/pull/1841): Improve `BinaryNameMatcher` hash mixing for long property names
* [#1846](../../jackson-core/pull/1846): `FilteringParserDelegate` drops property name with `INCLUDE_NON_NULL`
* [#1851](../../jackson-core/pull/1851): Make `BinaryNameMatcher` long-name hash consistent with `ByteQuadsCanonicalizer`
* [#1865](../../jackson-core/pull/1865): `JsonGeneratorDelegate` drops `setCharacterEscapes()` and constraints
* [#1905](../../jackson-core/pull/1905): Stale `currentToken()` in `FilteringParserDelegate` for empty Array/Object

#### [Databind](../../jackson-databind)

* [#6482](../../jackson-databind/issues/6482): Avoid re-buffering content read from `TokenBuffer` into another `TokenBuffer` [CVE-2026-142546]
* [#6484](../../jackson-databind/issues/6484): `configureForJackson2()` is missing `MapperFeature.DEFAULT_VIEW_INCLUSION` setting
* [#6490](../../jackson-databind/issues/6490): `@JsonAnySetter` on a method creates and adapts a new `MethodHandle` per call (`AnnotatedMethod.callOnWith`)
* [#6496](../../jackson-databind/issues/6496): Polymorphic type validation should use resolved content types if possible (not raw) [GHSA-268j-6pjg-73vh]
* [#6515](../../jackson-databind/pull/6515): Make `JsonNode.at(JsonPointer)` iterative to avoid StackOverflowError on deep pointers
* [#6529](../../jackson-databind/issues/6529): `List<String>` silently flattens nested arrays (`[["a","b"],"c"]` → `["a","b"]`) since 3.1.0
* [#6543](../../jackson-databind/issues/6543): `InnerClassProperty.deserializeAndSet` leaves non-object tokens unconsumed: silently truncates outer bean in 2.x and throws `MismatchedInputException` blaming outer class in 3.x
* [#6563](../../jackson-databind/pull/6563): Polymorphic deduction must not accept type ids from input [CVE-2026-150521]

### Changes, data formats

#### CSV

* [#793](../../jackson-dataformats-text/pull/793): Fix "Internal error" message for header column limit
* [#795](../../jackson-dataformats-text/pull/795): Add `CsvSchema.withMaxColumns(int)` to make header column limit configurable

#### TOML

* [#781](../../jackson-dataformats-text/issues/781): `TomlGenerator.writeName()`: rejected key leaves generator stuck


### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#226](../../jackson-jr/issues/226): Reading `List<int[]>` or `int[][]` fails on `null` elements, misleading error for scalar elements
* [#229](../../jackson-jr/issues/229): `JSON.beanFrom(Map.class, ...)` fails with `IndexOutOfBoundsException`
* [#237](../../jackson-jr/pull/237): Read null Byte/Short/Character as `null`, reject out-of-range byte/short
