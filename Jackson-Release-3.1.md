[Jackson Version](Jackson-Releases) 3.1 is being developed, as of October 2025.

This wiki page gives a list of links to all changes (with brief descriptions) that will eventually be included, as well as about original plans for bigger changes (and in some cases changes to plans, postponing).

## Status

Version is under development (under branch `3.x`)

## Patches

No release yet.

## Documentation

### Articles, Blog posts

-

## New Modules

-

## Changes, compatibility

#### Android

Same as [Jackson 3.0](Jackson-Release-3.0), SDK 34

#### JDK

Same as [Jackson 3.0](Jackson-Release-3.0): JDK 17

#### Kotlin

Same as [Jackson 3.0](Jackson-Release-3.0)?

## Changes, behavior

None

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#5350](../../jackson-databind/issues/5350): Add `DeserializationFeature.USE_NULL_FOR_MISSING_REFERENCE_VALUES` for selecting `null` vs "empty/absent" value when deserializing missing `Optional` value

### Changes, data formats

#### Avro

* [#619](../../jackson-dataformats-binary/issues/619): Add `isEnabled()` methods for format-specific features to mappers

#### CBOR

* [#619](../../jackson-dataformats-binary/issues/619): Add `isEnabled()` methods for format-specific features to mappers

#### CSV

* [#581](../../jackson-dataformats-text/issues/581): Add `isEnabled()` methods for format-specific features to mappers

#### Ion

* [#619](../../jackson-dataformats-binary/issues/619): Add `isEnabled()` methods for format-specific features to mappers
* [#623](../../jackson-dataformats-binary/pull/623): (ion) Upgrade `ion-java` dep to 1.11.11 (from 1.11.10)

#### Smile

* [#619](../../jackson-dataformats-binary/issues/619): Add `isEnabled()` methods for format-specific features to mappers

#### TOML

* [#581](../../jackson-dataformats-text/issues/581): Add `isEnabled()` methods for format-specific features to mappers

#### [XML](../../jackson-dataformat-xml)

* [#780](../../jackson-dataformat-xml/issues/780): Add `isEnabled()` methods for format-specific features to mappers

#### YAML

* [#581](../../jackson-dataformats-text/issues/581): Add `isEnabled()` methods for format-specific features to mappers

### Changes, data types

#### Joda Money

* * [#581](../../jackson-datatypes-misc/pull/76): Add field-level amount representation for Joda-Money (`@JodaMoney`
  annotation)

### Changes, other

N/A
