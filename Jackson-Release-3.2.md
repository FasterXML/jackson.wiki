[Jackson Version](Jackson-Releases) 3.2 is under development as of February, 2026.

This wiki page gives a list of links to all changes (with brief descriptions) that will be included.

## Status

Version is under development (under branch `3.x`).

It will likely NOT be designated as [Long-Term-Support (LTS)](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-13) since 3.1 is an LTS.

## Patches

No release yet.

## Documentation

### Articles, Blog posts

-

## Changes, compatibility

#### Android

Up to SDK 34 for all components ([Jackson 3.1](Jackson-Release-3.1) had SDK 26 for `jackson-core`, 34 for `jackson-databind`).
Verified by "Animal Sniffer" plug-in.

#### JDK

Same as [Jackson 3.1](Jackson-Release-3.1); Java 17.

#### Kotlin

Same as [Jackson 3.1](Jackson-Release-3.1)?

### Compatibility: datatype modules

No changes.

## Changes, behavior

### Databind, default changes

With [#3591](../../jackson-databind/issues/3591) new setting (`DeserializationFeature.FAIL_ON_ABSENT_FOR_PRIMITIVES`) added, with default state of "disabled" -- this is different from behavior in 3.1 and before where "absent" values passed to Creator (constructor, factory methods) method were handled same as explicit JSON `null`s: meaning that 3.2 defaults allow defaulting of `int`s as `0`s`, `boolean`s as `false` if no explicit value passed -- even if explicit `null`s fail.

-----

## Major focus area(s)

...

-----

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

N/A

#### [Streaming](../../jackson-core)

* [#679](../../jackson-core/issues/679): Number parsing should fail for trailing dot (period)
* [#1544](../../jackson-core/pull/1544): Validate `read()` parameters in `MergedStream` and `UTF32Reader`
* [#1545](../../jackson-core/issues/1545): Increase Android baseline from 26 to 34 in Jackson 3.2
* [#1564](../../jackson-core/issues/1564): Add `SimpleStreamReadContext.rollbackValueRead()` method

#### [Databind](../../jackson-databind)

* [#3216](../../jackson-databind/issues/3216): Delegating `@JsonCreator` does not prevent unnecessary introspection of properties, leading to bogus failure
* [#3591](../../jackson-databind/issues/3591): Ignored fields not consistently exposed via `BeanDescription.getIgnoredPropertyNames()`
* [#3591](../../jackson-databind/issues/3591): Add `DeserializationFeature.FAIL_ON_ABSENT_FOR_PRIMITIVES` to allow preventing absent-primitive failure

### Changes, data formats

#### Avro

* [#611](../../jackson-dataformats-binary/issues/611): Remove `IOException` from `AvroMapper.schemaFrom()` method signatures

#### Smile

* [#674](../../jackson-dataformats-binary/issues/674): Smile parser does not update `StreamReadContext` index or entry count
