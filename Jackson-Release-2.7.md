Version 2.7 is not yet being developed as of June 2015, but since 2.6 is being finalized high-level planning has started, mostly for spill-over things that did not make it in 2.6.
Here are some plannes features.

## Add support for dataformat-specific features

(note: some support already exists)

Currently `ObjectReader` allows passing of `JsonParser.Feature` overrides, and `ObjectWriter` similarly `JsonGenerator.Feature` overrides. But there are some format-specific features for formats like `CSV`.
Since `ObjectReader` and `ObjectWriter` are not easy to sub-class (an attempt to do so pointed out a few inconvenient quirks Java typing would impose), it would be most convenient to be able to pass opaque bitflags to actual parser/generator implementation.

Adding such support is not terribly difficult, given that similar functionality exists, but does require non-trivial amount of additional plumbing.
This should be one of the first new features to implement, since it is more of a "just do it" feature with few unknown aspects to tackle.

## Fixing Creator introspection

Although the hope was to add support for "annotation-less" constructors in 2.6, via implied naming, it turned out that there was one remaining big stumbling block: too-late discovery of "creator-capable" constructors.

Basically while it is possible to detect constructors that may act as Creators, due to all parameters having implicit names, this detection happens too late in processing: currently candidate properties (getters, setters, fields, constructor parameters) are collected first, and during this phase, only explicitly annotation constructors are considered.
At a later point, all constructors are scanned again, and they are matched to properties that are backed by constructor. But "implied" creators found at this point can not be matched to properties, since they were not constructed during initial pass.

With 2.7, discovery needs to be rewritten to either make implied-creator detection happen earlier altogether, or to speculative add properties from constructors first, and then decide which constructor, if any, is the primary; properties attached to other constructors will then be trimmed.
Either way could potentially work; neither is trivially easy to implement (which is why this did not make it in 2.6).

## Add per-property custom Serialization Inclusion mechanism

While it is possible to use `@JsonInclude` on properties, all choices use pre-defined rules; or, in case of `NON_EMPTY` (and by extension, `NON_ABSENT`) require matching `JsonSerializer.isEmpty(...)` to be implemented.

But it should be possible to have a simpler external exclusion handling. This could work by adding support for something like:

```
public class POJO {
  @JsonInclude(value=Include.NON_MATCHING, matcher=MyExcluder.class)
  public Value value;
```

where an instance of `MyExcluder` will be created, and for each property value, `MyExcluder.equals()` is called to see if value matches: if it does, value will be filtered out (excluded).

Such an approach has the main benefit that since `Object.equals()` is defined for all types, no new types (interface, class) are needed. We can also easily use something like `Void.class` as the default value.

There are drawbacks as well:

1. No context object can be passed so determination must be context-free (note: annotation types also can not refer to `DatabindContext`, so context, if any, would need to be untyped as well)
2. Use of `equals()` is bit of an abuse of semantics.

Another approach would be to just create a new interface to fix the issues. Perhaps that makes more sense.

## Protobuf: Schema generation from POJO, building by hand

Protobuf support added in 2.6 was planned to allow 3 methods for defining `protoc` schema:

1. Read from an external representation (File, String)
2. Generate from POJO
3. Create programmatically

but due to schedule, only (1) is supported. 2.7 should add missing modes.

## Allow pre-defining Object Ids; pluggable Object Id converters?

One of the things that has turned out problematic is resolution of Object References via Object Ids.
There are a few improvements that could be considered:

1. Allow pre-defining set of Object Id to instance mappings
2. Allow custom resolution of Object Id references to instances

