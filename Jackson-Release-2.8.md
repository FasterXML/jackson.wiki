Version 2.8 development is planned to start in early 2016.

## New Modules, status changes

### Dataformat: Java Properties

First official version of https://github.com/FasterXML/jackson-dataformat-properties!

### Possible maintenance changes

* Support: following modules may become "unsupported" if no maintainers are found:
    * Hibernate
    * JSON Schema

(note: a new owner was found for Scala module so it is not at risk)

## Changes: compatibility

All language features (and `Throwable.addSuppressed()` for try-catch) of Java 7 will become available for components other than `jackson-annotations` and `jackson-core` (streaming).
This means that for Android 4, API-level 19 (Android 4.4?) is needed (see [this SO entry](http://stackoverflow.com/questions/20480090/does-android-support-jdk-6-or-7/22303654#22303654) for details)

Despite initial plans, 2.8 does NOT contain any of Java 8 features embedded, partly due to problems ensuring that Creator handling works without backwards compatibility issues. Creator handling is hoped to be rewritten in 2.9, at which point inclusion could be reconsidered.

## Major features

### 2.8 Feature: Configuration Overrides

One major improvement area that was not tackled in 2.7 was the ability to specify per-type configuration settings for things like formatting and serialization inclusion, such that settings:

1. Do override global defaults (such as default date format)
2. Are based on declared property type
3. May be further overridden by per-property annotations (direct or mix-ins)

Some examples include:

* Ability to specify `DateFormat` to use only for `java.util.Date` but not Java 8 or Joda date types (or vice versa)
* Ability to specify that every `String[]` valued property allows "deserialize single value as Array"
* Inclusion criteria for POJO type `MyType` so that properties with that type are not included if they are `null`
* Enable "ignore unknown properties" for `LooseType`-valued properties
* Specify `InternalType` as "ignored type", similar to having been annotated with `@JsonIgnoreType`

Chosen implementation mechanism is the new "type config overrides" mechanism, which may be used like so

```java
ObjectMapper mapper = ...;
mapper.configOverride(Wrapped.class).setIsIgnoredType(true);
```

to handle the last listed use case: in this case, make sure that all properties of type `Wrapped` will be excluded from serialization and deserialization.

Other examples include:

```java
mapper.configOverride(String[].class).setFormat(JsonFormat.Value.empty()
    .withFeature(JsonFormat.Feature.WRITE_SINGLE_ELEM_ARRAYS_UNWRAPPED));
```

This new "configuration override" mechanism supports a subset of Class annotations, and does not yet have anything for per-property annotations. It should, however, be relatively straight-forward to extend similar approach to overrides of actual property.
Loose equivalence is included for following annotation types:

* `@JsonFormat`
* `@JsonInclude`
* `@JsonIgnoreType`
* `@JsonIgnoreProperties`

## Planned Features

Version 2.7 version had ambitious goals, but many of features originally planned had to be postponed to ensure that the main features started could be completed in time.
Here's a list of features that are planned to be tackled for 2.8, in loose order of precedence.

### Planned features: Implemented

Following features from the initial planning list have been implemented (possibly partially):


### Planned features: not-yet-implemented

#### Per-property "merge" option

Currently all property values are newly created "virgin" Objects. But sometimes it would be useful to see if property already had a default value (set by parent POJO in constructor, typically), and if so, modify that value.

### Add per-property custom Serialization Inclusion mechanism

While it is possible to use `@JsonInclude` on properties, all choices use pre-defined rules; or, in case of `NON_EMPTY` (and by extension, `NON_ABSENT`) require matching `JsonSerializer.isEmpty(...)` to be implemented.

But it should be possible to have a simpler external exclusion handling. This could work by adding support for something like:

```java
public class POJO {
  @JsonInclude(value=Include.MATCHING, matcher=MyMatcher.class)
  public Value value;
```

where an instance of `MyMatcher` will be created, and for each property value, `MyMatchr.equals()` is called to see if value matches: if it does (return `true`), value will be included; if not (`false`), it will be excluded.

Such an approach has the main benefit that since `Object.equals()` is defined for all types, no new types (interface, class) are needed. We can also easily use something like `Void.class` as the default value.

There are drawbacks as well:

1. No context object can be passed so determination must be context-free (note: annotation types also can not refer to `DatabindContext`, so context, if any, would need to be untyped as well)
2. Use of `equals()` is an abuse of semantics of the method.

Another approach would be to just create a new interface to fix the issues. Perhaps that makes more sense.

### Allow pre-defining Object Ids; pluggable Object Id converters?

One of the things that has turned out problematic is resolution of Object References via Object Ids.
There are a few improvements that could be considered:

1. Allow pre-defining set of Object Id to instance mappings
2. Allow custom resolution of Object Id references to instances

### Fix Creator introspection

Although the hope was to add support for "annotation-less" constructors in 2.6, via implied naming, it turned out that there was one remaining big stumbling block: too-late discovery of "creator-capable" constructors.

Basically while it is possible to detect constructors that may act as Creators, due to all parameters having implicit names, this detection happens too late in processing: currently candidate properties (getters, setters, fields, constructor parameters) are collected first, and during this phase, only explicitly annotation constructors are considered.
At a later point, all constructors are scanned again, and they are matched to properties that are backed by constructor. But "implied" creators found at this point can not be matched to properties, since they were not constructed during initial pass.

So discovery needs to be rewritten to either make implied-creator detection happen earlier altogether, or to speculative add properties from constructors first, and then decide which constructor, if any, is the primary; properties attached to other constructors will then be trimmed.
Either way could potentially work; neither is trivially easy to implement.

### Protobuf: Schema generation from POJO, building by hand

Protobuf support added in 2.6 was planned to allow 3 methods for defining `protoc` schema:

1. Read from an external representation (File, String)
2. Generate from POJO
3. Create programmatically

but due to schedule, only (1) is supported. We should add missing modes.

## Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

* [#83](../../jackson-annotations/issues/83): Add `@JsonEnumDefaultValue` for indicating default enum choice if no real match found

#### [Streaming](../../jackson-core)

* [#117](../../jackson-core/issues/117): Add `JsonParser.Feature.ALLOW_MISSING_VALUES` to support for missing values
* [#253](../../jackson-core/issues/253): Add `JsonGenerator. writeEmbeddedObject()` to allow writes of opaque native types
* [#254](../../jackson-core/issues/254): Add `JsonParser.finishToken()` to force full, non-lazy reading of current token

#### [Databind](../../jackson-databind)

* [#990](../../jackson-databin/issues/990): Allow failing on `null` values for creator (add `DeserializationFeature.FAIL_ON_NULL_CREATOR_PROPERTIES`)
* [#1084](../../jackson-databin/issues/1084): Change `TypeDeserializerBase` to take `JavaType` for `defaultImpl`, not `Class`
* [#1126](../../jackson-databin/issues/1126): Allow deserialization of unknown Enums using a predefined value (annotated with `@JsonEnumDefaultValue`)
* [#1136](../../jackson-databin/issues/1136): Implement `TokenBuffer.writeEmbeddedObject(Object)`
* [#1207](../../jackson-databin/issues/1207): Add new method(s) in `DeserializationProblemHandler` to allow handling of format mismatch problems
