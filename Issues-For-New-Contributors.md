# New Contributor Friendly issues

This is a new (created 01-Oct-2019) Wiki page that tries to link to those issues across Jackson components
that are considered "New Contributor Friendly": something that may be easy to resolve (but sometimes not), but should at least be easy to tackle in some form: verify, add a unit test, investigate root cause(s), potential fix(es). And ultimately getting fixed of course.

## How does it work?

This is just a manually maintained page to actual issues: I have created/will create `good-first-issue` label on all Jackson component repos, and whenever labeling, will try to add link here. I encourage everyone else to do the same -- I intent to keep this Wiki as open as possible (either fully open, or via Team that has access, adding anyone who wants to be added)

## What if they do not look all that easy?

That is understandable -- classification is inexact science, and they may only appear less complex than truly complicated ones. Sometimes things are more difficult than they appear, as well.

But if you are not unsure about either problem, or possible ways to fix the problem, don't be afraid to ask.
Sometimes a small but vital piece of information from project owners can help a lot; maintainers do not always remember to add all contextual information (or assume reader is more familiar with the project).
Asking clarifying questions is encouraged, especially when including notes on parts that you (think you) understand.

## Want to be a Meta-Helper?

Besides obvious help by working on issues in some form, we could ALSO use help in maintaining this page.

One challenge with Github Wikis is that they are either fully open -- so anyone can change anything -- or must be gated by coarse Repo settings. Although ideally we would leave this Wiki wide open there are some security concerns by malicious changes here leading users to bad web sites or mis-information so Wiki here is only editable by users that belong to `Wiki` team of `FasterXML` organization.
But we trust our community so if you would like to help add/update/delete entries here, please contact us either via Issue in this repo, or by sending email note to `info` at fasterxml dot com, and we will give you access.

-----

## Jackson Core Components

### Streaming

### Databind

* [#1114](https://github.com/FasterXML/jackson-databind/issues/1114): Support `@JsonFormat` for `String`, numbers, using String.format()
* [#1983](https://github.com/FasterXML/jackson-databind/issues/1983): Polymorphic deserialization should handle case-insensitive Type Id property name if `MapperFeature.ACCEPT_CASE_INSENSITIVE_PROPERTIES` is enabled
* [#2482](https://github.com/FasterXML/jackson-databind/issues/2482): `JSONMappingException` `Location` column number is one line Behind the actual syntax Error
* [#2509](https://github.com/FasterXML/jackson-databind/issues/2509): AnnotatedMethod.getValue/setValue doesn't have useful exception message
* [#2515](https://github.com/FasterXML/jackson-databind/issues/2515): `ObjectMapper.registerSubtypes(NamedType...)` doesn't allow to register the same POJO for two different type ids

## Datatype modules

### Java 8 Date/Time

* [#108](https://github.com/FasterXML/jackson-modules-java8/issues/108): Default string formats that will deserialise successfully to an Instant?
* [#118](https://github.com/FasterXML/jackson-modules-java8/issues/118): Deserialization of `ZonedDateTime` may lose zone information
* [#146](https://github.com/FasterXML/jackson-modules-java8/issues/146): LocalDateTime double quotation on (de)serialization

### Joda

* [#98](https://github.com/FasterXML/jackson-datatype-joda/issues/98): `JsonFormat` timezone attribute effect overwritten if pattern attribute present

### JSR-353 (JSON-P)

* [#13](https://github.com/FasterXML/jackson-datatype-jsr353/issues/13): Support for `JsonPatch` and `JsonMergePatch` defined in JSON-P 1.1

## Dataformat Modules

### XML

* [#302](https://github.com/FasterXML/jackson-dataformat-xml/issues/302): Unable to serialize top-level Java8 Stream
* [#329](https://github.com/FasterXML/jackson-dataformat-xml/issues/329): Jackson ignores JacksonXmlElementWrapper on Stream

### YAML

* [#146](https://github.com/FasterXML/jackson-dataformats-text/issues/146): Jackson can't handle underscores in numbers
* [#151](https://github.com/FasterXML/jackson-dataformats-text/issues/151): `YAMLParser._locationFor()` does not use index available from `Mark` object of Event

## JVM Languages

### Kotlin

* [#253](https://github.com/FasterXML/jackson-module-kotlin/issues/253): `@JsonIgnore`, `@JsonIgnoreType`, not working on kotlin computed property with enum class
* [#254](https://github.com/FasterXML/jackson-module-kotlin/issues/254): Add Serializer for `Sequence`s 


