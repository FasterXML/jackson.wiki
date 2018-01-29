Version 3.0 is under development, as of January 2018. It is a major version update and thereby not 100% API compatible with 2.x.

## Changes, compatibility

### JDK

Java 8 is now required for all components.

## Major features of 2.9

[to be written]

### Changes, core

#### [Annotations](../../jackson-annotations)

#### [Streaming](../../jackson-core)

* [#](../../jackson-core/issues/): 

#### [Databind](../../jackson-databind)

* [#1772](../../jackson-databind/issues/1772): Remove `MapperFeature. USE_STD_BEAN_NAMING`
* [#1774](../../jackson-databind/issues/1774): Merge Java8 datatype (`Optional`, `Stream`) support in core databind
* [#1775](../../jackson-databind/issues/1775): Merge Java8 parameter name support (`jackson-module-parameter-names`) in core databind
* [#1883](../../jackson-databind/issues/1883): Add "abstract type mapping" for deserialization from `Map<ENUMTYPE,V>` into `EnumMap` (and `Set<ENUMTYPE>` to `EnumSet<EnumType>`)
* [#1888](../../jackson-databind/issues/1888): Merge `ResolvableSerializer` into `JsonSerializer`, `ResolvableDeserializer` into `JsonDeserializer`
* [#1889](../../jackson-databind/issues/1889): Merge `ContextualSerializer` into `JsonSerializer`, `ContextualDeserializer` into `JsonDeserializer`
