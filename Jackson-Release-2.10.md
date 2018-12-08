Version 2.10 is under development, as of late-October 2018. It will potentially be the last 2.x minor release.

## Changes, compatibility

No changes planned so far.

## New Modules, status changes

### Datatype: Eclipse-collection

First official version of the `jackson-datatype-eclipse-collections` (for [Eclipse Collections](https://www.eclipse.org/collections/) was introduced in 2.10 (preview version included since 2.9.5)

### Changes: compatibility

None

## Major features of 2.10

Much of additional functionality mirrors changes that 3.0 developments are making, in form that will get some of the benefits, and should ease migration to 3.0.

### Builder-based construction of streaming factories and `ObjectMapper`

Although full moved to immutable factories, mappers, by (only) using builder-style construction will only be included in 3.0, 2.10 does introduce builder-pattern itself (but does not force strict immutability beyond what 2.x API supports). Following issues outline changes

* [databind/#1954](../../jackson-databind/issues/1954): Add Builder pattern for creating configured `ObjectMapper` instances
    * also add `JsonMapper` as explicit type, through which builders are created and that exposes json-specific configuration
* [core#433](../../jackson-core/issues/433): Add Builder pattern for creating configured Stream factories

-----

## Change list

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

### Changes, data formats

### Changes, datatypes

#### [Collections](../../jackson-datatypes-collections)

* [#34](../../jackson-datatypes-collections/issues/34): (guava) Allow use of Guava versions up to 25 (from 22)
* [#37](../../jackson-datatypes-collections/issues/37): (eclipse-collections) Implement pair deserialization

### Changes, other modules



