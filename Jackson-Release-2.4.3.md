Patch version, not yet released.

### Changes, core

#### [Databind](../../jackson-databind)

* [#524](../../jackson-databind/issues/524): `@JsonIdentityReference(alwaysAsId = true)` Custom resolver is reset to `SimpleObjectIdResolver`.

### Changes, datatypes

* [#45](../../jackson-datatype-joda/issues/45): Can't use `LocalTime`, `LocalDate` & `LocalDateTime` as Key type for a MapInterval deserialization fails for negative start instants
* [#46](../../jackson-datatype-joda/issues/46): 

### Changes, other modules

#### [JSON Schema](../../jackson-module-jsonSchema)

* [#34](../../jackson-module-jsonSchema/issues/34): NPE when generating schema for class with `@JsonValue` annotation over `array`/`Collection`
