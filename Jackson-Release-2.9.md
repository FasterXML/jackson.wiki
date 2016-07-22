Version 2.9 development has not yet been started, as of July 2016, but will start soon.

## New Modules, status changes

## Changes: compatibility

## Major features of 2.8

### Planned

1. Rewrite of property/creator introspection code, to resolve many open issue wrt Creator auto-detection and name-detection
2. Per-property overwrite-vs-merge annotation/handling, to allow for merging of configuration information (for example)
3. Support for `@JsonIncludeProperties` (opposite of `@JsonIgnoreProperties`)
4. Per-property custom serialization inclusion (`@JsonInclude(value=Include.CUSTOM, comparator=MyExcluder.class`)
5. Non-blocking JSON/Smile parser?
6. Allow pre-defining Object Ids; pluggable Object Id converters?
7. Protobuf: Schema building by hand
8. "Safe" `ObjectMapper` (and/or `ObjectReader`, `ObjectWriter`), that is, one that does NOT throw checked exceptions (wrap `IOException`s), to work better with Java 8 Streams
