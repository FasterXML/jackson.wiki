[Jackson Version](Jackson-Releases) 2.18 development is planned to start in March, 2024.

This wiki page gives a list of links to all changes (with brief descriptions) that will be included, as well as about original plans for bigger changes (and in some cases changes to plans, postponing).

## Status

Branch is waiting to be created.

## Patches

No release yet

## Documentation

### Articles, Blog posts

## Changes, compatibility

### Compatibility: platform requirements

#### JDK

Same as [Jackson 2.17](Jackson-Release-2.17)

## Changes, behavior

-

-----

## Major focus areas, features included

### The Focus!

* REWRITE BEAN PROPERTY INTROSPECTION -- AND ESPECIALLY CREATOR INTROSPECTION

### Most Wanted features planned

* [#512](../../jackson-databind/issues/512): Add `@JsonWrapped`
    * Matching annotations issue: [annotations#42](../../jackson-annotations/issue/42)

### Functionality improvements

* Fix handling of `null` Type Id with `JsonGenerator.writeTypePrefix()` (and databind-level `TypeIdSerializer`)
    * Issue: [databind#4407](../../jackson-databind/issues/4407)
    * Background:
        * See [databind#4354](../../jackson-databind/issues/4354) for immediate problem with `null` type id
        * See [databind#3307](../../jackson-databind/issues/3307) that seems like regression

### Performance improvements

* More optimized `JsonParser.getFloatValue()` / `JsonParser.getDoubleValue()`: avoid `String` creation when calling `FastDoubleParser`
    * Issue reported: [core#1229](../../jackson-core/issue/1229): Add char[] versions for NumberInput parseFloat, parseDouble, parseBigInteger
    * possible regression for "Deferred" number parsing


-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

#### [Streaming](../../jackson-core)

* [#1251](../../jackson-core/pull/1251): InternCache - replace synchronized with `ReentrantLock`
* [#1257](../../jackson-core/pull/1257): Increase InternCache default max size from 100 to 200

#### [Databind](../../jackson-databind)

### Changes, data formats

#### [CSV](../../jackson-dataformats-text)

* [#468](../../jackson-dataformats-text/pull/468): Remove synchronization from `CsvMapper`

### Changes, JVM Languages

#### [Kotlin](../../jackson-module-kotlin)

-

#### [Scala](../../jackson-module-scala)

-

### Changes, Providers

#### [Jakarta-RS Providers](../../jackson-jakarta-rs-providers)

* [#26](../../jackson-jakarta-rs-providers/pull/26): Replace synchronized blocks with `ReentrantLock`s

#### [JAX-RS Providers](../../jackson-jaxrs-providers)

* [#184](../../jackson-jaxrs-providers/pull/184): Use `ReentrantLock`s instead of synchronized blocks

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#](../../jackson-jr/issues/): 
