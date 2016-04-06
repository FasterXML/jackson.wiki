Patch version of [2.7](Jackson Release 2.7), not yet released (as of March 16, 2016)

### Changes, core

#### [Streaming](../../jackson-core)

* [#209](../../jackson-core/issues/209): Make use of `_allowMultipleMatches` in `FilteringParserDelegate`

#### [Databind](../../jackson-databind)

* [#1178](../../jackson-databind/issues/1178): `@JsonSerialize(contentAs=superType)` behavior disallowed in 2.7

### Changes, dataformats

#### [Avro](../../jackson-dataformat-avro)

* [#39](../../jackson-dataformat-avro/issues/39): Byte arrays are represented as strings in generated avro schema

### Changes, datatypes

#### [JDK8](../../jackson-datatype-jdk8)

* [#31](../../jackson-datatype-jdk8/issues/31): Support `@JsonSerialize(contentUsing=)` and `@JsonDeserialize(contentUsing=)` for `Optional`

#### [Java 8 Date](../../jackson-datatype-jsr310)

* [#68](../../jackson-datatype-jsr310/issues/68): Handle JSON serialized Dates from JavaScript in `LocalDateTimeDeserializer`

### Changes, other modules

#### [Parameter Names (Java 8)](../../jackson-module-parameter-names)

* [#33](../../jackson-module-parameter-names/issues/33): Calls to Executable.getParameters() should guard against MalformedParametersException
