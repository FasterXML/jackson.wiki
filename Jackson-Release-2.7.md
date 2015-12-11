Version 2.7 development started in August 2015.

## New Modules, status changes

* Kotlin module likely to "go official", with impending Kotlin official release

## Changes: compatibility

The plan is to increase baseline JDK requirement to 1.7 (Java 7). Exact details are still to be hashed out; current things include:

* For Jackson 2.7, the new language constructs (diamond operator) are NOT yet used; plan is to start use with 2.8
* The small number of Java 7 types to support (mainly just `java.nio.file.Path`) are to be directly supported, but the intent is load (de)serializers dynamically to allow code to run without 
* Handling of new annotations under `java.beans`: `@ConstructorProperties`, `@Transient`:
    * Supported added via `JacksonAnnotationIntrospector`, but
    * loading is dynamic, so that running on JDK 6 still works, just ignoring new annotations (and logging a warning)
* The main concern is Android platform, which seems to be in bit of limbo wrt Java 7: we are trying our best to make things still work on Android.

## Implemented features (as of Nov 2015)

### Add support for dataformat-specific features

With Jackson 2.6, `ObjectReader` allows passing of `JsonParser.Feature` overrides, and `ObjectWriter` similarly `JsonGenerator.Feature` overrides. But there are some format-specific features for formats like `CSV` which were not being passed before 2.7.

Since `ObjectReader` and `ObjectWriter` are not easy to sub-class (an attempt to do so pointed out a few inconvenient quirks Java typing would impose), it would be most convenient to be able to pass opaque bitflags to actual parser/generator implementation.

### Fix (generic) type resolution mechanism

While Jackson has the best support for generic types of all Java JSON libraries, there are certain tricky edge cases that do not work. Specifically, type variable aliasing (case where variable name like `T` binds to different types at different points in hierarchy) is not correctly resolved, as variable binding is constructed globally and not hierarchically.

`java-classmate` library which was built based on my experiences with Jackson does handle all these cases correctly (to my knowledge), and could be used as a blueprint for improved system. It can not necessarily be used directly because Jackson's type system is more complicated and adds semantics that classmate does not use (like `Map` and `Collection` types being special), but should help as an example.

### Revert back expansion of `NON_EMPTY` handling

Although the intent has always been that `Include.NON_EMPTY` would apply not just to empty arrays, `Collection`s , `Map`s and `String`s, to include things like numbers with default values (`0` for `int`, for example). But since many `JsonSerializer`s did NOT properly check for these conditions, before Jackson 2.6 `NON_EMPTY` exclusion did not work as extensively as intended, and many users came to depend on this specific behavior.

With 2.6 serializers were improved to handle "emptiness" as originally envisioned. This confused some 
of users, leading to confusion and frustration on what seemed like arbitrary changes.

After lengthy discussions over this issue, it seems that instead of using extended definition of what is empty, it makes more sense to use another value, `NON_DEFAULT` for such concept, and keep `NON_EMPTY` to strictly ONLY exclude:

* Anything that is `null` (that is, a superset of `NON_NULL`)
* Anything that is "absent" (for `Optional`s and other "Reference Types" -- superset of `NON_ABSENT`)
* Empty container types with no elements:
    * `java.util.Collection`
    * `java.util.Map`
    * Java arrays
* Empty Strings

With that, `NON_DEFAULT` will have two modes:

* When applied on containing class, it will try to compare actual defaults values of the POJO for given properties
* Otherwise (when `NON_DEFAULT` is either default global or per-type value; or used as per-property override), use per-type criteria, where:
    * anything that would be considered "empty" is excluded, but also
    * default values for primitives (like `0` for `int`) and their wrappers (`Integer.valueOf(0)` for `Integer`) are also excluded

## Planned features

In addition to features already implemented, listed above, there are other features that we may still include in 2.7 release.
Ordering is in (loose) order of expected implementation, and also reflects likelihood of inclusion (it is possible not all get implemented in 2.7 either).

### Add per-property custom Serialization Inclusion mechanism

While it is possible to use `@JsonInclude` on properties, all choices use pre-defined rules; or, in case of `NON_EMPTY` (and by extension, `NON_ABSENT`) require matching `JsonSerializer.isEmpty(...)` to be implemented.

But it should be possible to have a simpler external exclusion handling. This could work by adding support for something like:

```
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

### Fix Creator introspection

Although the hope was to add support for "annotation-less" constructors in 2.6, via implied naming, it turned out that there was one remaining big stumbling block: too-late discovery of "creator-capable" constructors.

Basically while it is possible to detect constructors that may act as Creators, due to all parameters having implicit names, this detection happens too late in processing: currently candidate properties (getters, setters, fields, constructor parameters) are collected first, and during this phase, only explicitly annotation constructors are considered.
At a later point, all constructors are scanned again, and they are matched to properties that are backed by constructor. But "implied" creators found at this point can not be matched to properties, since they were not constructed during initial pass.

With 2.7, discovery needs to be rewritten to either make implied-creator detection happen earlier altogether, or to speculative add properties from constructors first, and then decide which constructor, if any, is the primary; properties attached to other constructors will then be trimmed.
Either way could potentially work; neither is trivially easy to implement (which is why this did not make it in 2.6).

### Add more convenient alternatives to `@JsonIgnoreType`

Currently there are two ways to indicate an "ignorable type", one that as a property value type indicates that property should be ignored by default without further processing.
This is typically needed to avoid serializing "hidden" properties that frameworks add.
Methods that exist are:

* Use `@JsonIgnoreType` on class itself (doable only if you can modify value classes)
* Override method `AnnotationIntrospector.isIgnorableType(...)` to indicate ignorable status

There are a few issues filed for this from different modules:

* Main issue for `jackson-databind`: https://github.com/FasterXML/jackson-databind/issues/861
* Ability to suppress specific Hibernate-induced helper type: https://github.com/FasterXML/jackson-datatype-hibernate/issues/72
    * NOTE: relatively easy to just add via `AnnotationIntrospector`
* For JAX-RS, there is tangentially related issue [https://github.com/FasterXML/jackson-jaxrs-providers/issues/56], but it is not exactly same.

### Protobuf: Schema generation from POJO, building by hand

Protobuf support added in 2.6 was planned to allow 3 methods for defining `protoc` schema:

1. Read from an external representation (File, String)
2. Generate from POJO
3. Create programmatically

but due to schedule, only (1) is supported. 2.7 should add missing modes.

### Allow pre-defining Object Ids; pluggable Object Id converters?

One of the things that has turned out problematic is resolution of Object References via Object Ids.
There are a few improvements that could be considered:

1. Allow pre-defining set of Object Id to instance mappings
2. Allow custom resolution of Object Id references to instances

### Pre-type defaults for Joda, Java Time (JSR-310) modules

With 2.6, date/time modules finally support `@JsonFormat` per-property overrides.
There are also global defaults for some of the settings.
But there is one more level of settings that make sense: per-type default settings, configured via module. For example, one may want to specify default format/pattern for, say, Joda `DateTime`, to be used globally unless overridden by `@JsonFormat`

### Alternatives to Annotations (JsonFormat, JsonInclude first?) as config mechanism

One of longer term "Big Wishes" has been to be able to provide configuration overrides similar to use of Annotations and mix-in Annotations, but in a way that is not tied to annotations.
This could be programmatic, or possibly external; the mechanism should be modular enough to allow variety of sources.

A natural extension point first seemed to be implementation of Annotation objects, but unfortunately JDK makes it next to impossible to actually implement `Annotation` types manually.
As such, a variation is to start pairing Annotations with Value types constructed from Annotations: with 2.6, this is done for `@JsonFormat` and `@JsonInclude`, and more types could be supported as well.
These value instances can be constructed from other sources as well.

The question of where alternate configuration could be injected is more interesting; as well as whether this could perhaps be implemented as general mechanism that works for all Annotations with matching Value type, without explicit code, or not.
At this point it seems more likely that a small set of Annotations with Value types would be supported with explicit code.

As to extension point, it has been pointed out that `AnnotationIntrospector` is a somewhat reasonable extension point. This sounds like one possibility.

One practical limitation for the initial implementation is that the easiest thing to support are Class (type) annotations: supporting member/property annotations is much more difficult.
But on the other hand, perhaps property overrides would not be as difficult, if they were inject after property introspection, as the last thing. If so, definition would NOT be tied to fields and methods, but to POJO type and property name. This could be relatively easy to support, powerful and simple.
It might also avoid the question of precedence in type hierarchy; although might also introduce new issues (would base type overrides be used for subtypes? If so, would they still count as full overrides, or would expection be to somehow use them as "underrides"?)

-----

And here are actual cumulative changes since 2.6

-----

## Patches

Beyond initial 2.7.0 (described here), following patch releases have been made or are planned:

    None yet

### Changes: compatibility

#### JDK 7

Starting with 2.7, JDK baseline will be Java 7 / JDK 7, with following exceptions:

* `jackson-annotations` and `jackson-core` (streaming) will remain Java 6
* No new language features are yet used (diamond pattern, try-with-resources); only JDK types
* All JDK 7 types are accessed dynamically

So that it should still be possible to use Jackson 2.7 on Java 6, but not compile.

With Jackson 2.8, Java 7 languages features will be allowed

### Changes, core

#### [Annotations](../../jackson-annotations)

#### [Streaming](../../jackson-core)

* [#37](../../jackson-core/issues/37): `JsonParser.getTokenLocation()` doesn't update after field names
* [#198](../../jackson-core/issues/198): Add back-references to `JsonParser` / `JsonGenerator` for low-level parsing issues (via `JsonParseException`, `JsonGenerationException`)
* [#229](../../jackson-core/issues/229): Array element and field token spans include previous comma.

#### [Databind](../../jackson-databind)

* [76](../../jackson-databind/issues/76): Problem handling datatypes Recursive type parameters
* [357](../../jackson-databind/issues/357): `StackOverflowError` with contentConverter that returns array type
* [819](../../jackson-databind/issues/819): Add support for setting `FormatFeature` via `ObjectReader`, `ObjectWriter`
* [905](../../jackson-databind/issues/905): Add support for `@ConstructorProperties`
* [909](../../jackson-databind/issues/909): Rename PropertyNamingStrategy `CAMEL_CASE_TO_LOWER_CASE_WITH_UNDERSCORES` as `SNAKE_CASE`, `PASCAL_CASE_TO_CAMEL_CASE` as `UPPER_CAMEL_CASE`
* [918](../../jackson-databind/issues/918): Add `MapperFeature.ALLOW_EXPLICIT_PROPERTY_RENAMING`
* [948](../../jackson-databind/issues/948): Support leap seconds, any number of millisecond digits for ISO-8601 Dates.
* [952](../../jackson-databind/issues/952): Revert non-empty handling of primitive numbers wrt `NON_EMPTY`; make `NON_DEFAULT` use extended criteria
* [957](../../jackson-databind/issues/957): Merge `datatype-jdk7` stuff in (java.nio.file.Path handling)
* [959](../../jackson-databind/issues/959): Schema generation: consider active view, discard non-included properties
* [963](../../jackson-databind/issues/963): Add PropertyNameStrategy `KEBAB_CASE`
* [997](../../jackson-databind/issues/997): Add `MapperFeature.OVERRIDE_PUBLIC_ACCESS_MODIFIERS`
* [998](../../jackson-databind/issues/998): Allow use of `NON_DEFAULT` for POJOs without default constructor
* [1000](../../jackson-databind/issues/1000): Add new mapping exception type for enums and UUIDs
* [1010](../../jackson-databind/issues/1010): Support for array delegator

### Changes, Data formats

#### [Avro](../../jackson-dataformat-avro)

* [#21](../../jackson-dataformat-avro/issues/21): Add `AVRO_BUFFERING` feature for `AvroParser`, `AvroGenerator` (enabled by default, same as existing pre-2.7 behavior)

#### [CSV](../../jackson-dataformat-csv)

* [#81](../../jackson-dataformat-csv/issues/81): Add alternative way to configure 'wrap-as-array', as `CsvParser` feature
* [#89](../../jackson-dataformat-csv/issues/89): Allow choice of using header-line declaration to reorder columns of explicit schema, with `CsvSchema.setReorderColumns`
* [#94](../../jackson-dataformat-csv/issues/94): Change schema/mapping related `JsonParseException`s to proper `JsonMappingException`s
* [#97](../../jackson-dataformat-csv/issues/97): Verify CSV headers are in the order as expected (added `strictHeaders` property in `CsvSchema`)

#### [XML](../../jackson-dataformat-xml)

* [#156](../../jackson-dataformat-xml/issues/156): Add `XmlMapper.setDefaultUseWrapper()` for convenience.

### Changes, Datatypes

#### [Guava](../../jackson-datatype-guava)

* [#79](../../jackson-datatype-guava/issues/79): New configuration for Guava Range default bound type.

### Changes, JAX-RS

### Changes, other modules

#### [JSON Schema](../../jackson-module/jsonSchema)

* [#80](../../jackson-module/jsonSchema/issues/80): Support `NumberFormat#multipleOf`
* [#81](../../jackson-module/jsonSchema/issues/81): Deserialize `ArrayItems` and `JsonValueFormat` correctly