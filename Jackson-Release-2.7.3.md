Patch version of [2.7](Jackson Release 2.7), not yet released.

### Changes, core

#### [Databind](../../jackson-databind)

* [#1150](](../../jackson-databind/issues/1150): Problem with Object id handling, explicit `null` token

### Changes, data formats

#### [Avro](../../jackson-dataformat-avro)

* [#35](../../jackson-dataformat-avro/issues/35): Not able to serialize avro generated object having schema$ object

### Changes, datatypes

#### [Java 8 Date](../../jackson-datatype-jsr310)

* [#63](../../jackson-datatype-jsr310/issues/63): Should not leak `DateTimeException`s to caller