Patch version of [2.7](Jackson Release 2.7), not yet released (as of March 16, 2016)

### Changes, core

#### [Streaming](../../jackson-core)

* [#209](../../jackson-core/issues/209): Make use of `_allowMultipleMatches` in `FilteringParserDelegate`

#### [Databind](../../jackson-databind)

### Changes, dataformats

#### [Avro](../../jackson-dataformat-avro)

* [#39](../../jackson-dataformat-avro/issues/39): Byte arrays are represented as strings in generated avro schema

### Changes, datatypes

#### [JDK8](../../jackson-datatype-jdk8)

* [#31](../../jackson-datatype-jdk8/issues/31): Support `@JsonSerialize(contentUsing=)` and `@JsonDeserialize(contentUsing=)` for `Optional`
