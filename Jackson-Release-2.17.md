[Jackson Version](Jackson-Releases) 2.17 development started in November 2023.

This wiki page gives a list of links to all changes (with brief descriptions) that will be included, as well as about original plans for bigger changes (and in some cases changes to plans, postponing).

## Status

Branch is open for development.

## Patches

No release yet

## Documentation

### Articles, Blog posts

## Changes, compatibility

### Compatibility: platform requirements

#### JDK

Same as [Jackson 2.16](Jackson-Release-2.16)

## Changes, behavior

-

-----

## Major focus areas, features included

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

-

#### [Streaming](../../jackson-core)

-

#### [Databind](../../jackson-databind)

* [#4195](../../jackson-databind/pull/4195): Add `JsonNodeFeature.FAIL_ON_NAN_TO_BIG_DECIMAL_COERCION` to determine what happens on `JsonNode` coercion to `BigDecimal` with NaN
* [#4205](../../jackson-databind/issues/4205): Consider types in `sun.*` package(s) to be JDK (platform) types for purposes of handling
* [#4209](../../jackson-databind/issues/4209): Make `BeanDeserializerModifier`/`BeanSerializerModifier` implement `java.io.Serializable`
* [#4214](../../jackson-databind/issues/4214): `EnumSet` deserialization does not work when we activate default typing in `ObjectMapper`
