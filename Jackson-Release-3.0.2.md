Patch version of [3.0](Jackson-Release-3.0), under development (October 2025)

Following fixes will be included in this patch release.

## Changes, core

### [BOM](../../jackson-bom)

* [#114](../../jackson-bom/issues/114): Add `jackson-datatype-hibernate` 3.x versions

### [Streaming](../../jackson-core)

* [#363](../../jackson-core/issues/363): UTF-8 decoding should fail on Surrogate characters (0xD800 - 0xDFFF)
* [#708](../../jackson-core/issues/708): `FilteringParserDelegate` cannot deserialize empty list
* [#1180](../../jackson-core/issues/1180): `JsonLocation` off for unrecognized tokens
* [#1491](../../jackson-core/issues/1491): Mismatched property name for byte-backed `JsonParser.nextNameMatch(PropertyNameMatcher)`
* [#1498](../../jackson-core/issues/1498): Jackson 3 breaks `FastDoubleParser` - problem with shading
* [#1500](../../jackson-core/pull/1500): Add checks for surrogate pairing for UTF-8 generation

### [Databind](../../jackson-databind)

* [#5203](../../jackson-databind/issues/5203): Fix `null` handling of `EnumSetDeserializer`
* [#5373](../../jackson-databind/issues/5372): Wrong setter is used when deserializing from `InputStream` (or `byte[]`)
    * NOTE: actual fix via [jackson-core#1491]

## Changes, data formats

### [XML](../../jackson-dataformat-xml)

* [#114](../../jackson-dataformat-xml/issues/114): `XmlMapper` does not support `StreamReadFeature.STRICT_DUPLICATE_DETECTION`

## Changes, data types

### [Hibernate](../../jackson-datatype-hibernate)

* [#190](../../jackson-datatype-hibernate/pull/190): Add 3.x versions
* [#196](../../jackson-datatype-hibernate/pull/196): Fix names of `META-INF/services` module files

## Changes, other Modules

### Mr Bean

* [#316](../../jackson-modules-base/issues/316): Partially shaded Bytebuddy classes found under META-INF/versions/9 in jackson-module-mrbean-3.0.0.jar

## Changes, other

### [Jackson-jr](../../jackson-jr)

* [#210](../../jackson-jr/issues/210): Support reading `boolean[]`/`short[]`/`float[]` values
