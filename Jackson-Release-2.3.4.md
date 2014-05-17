Patch version has not yet been released.

Following is the list of changes in 2.3 branch, to be included in this patch release.

### Changes, core

#### [Core Databind](../../jackson-databind)

### Changes, data formats

#### [CSV](../../jackson-dataformat-csv)

* [#38](../../jackson-dataformat-csv/issues/38): Extra column delimiter added when column is escaped and follows empty column
* [#41](../../jackson-dataformat-csv/issues/41): `CvsParser.getText()` not working for field name (causing failures for "untyped" deserialization)

### Changes, datatypes

#### [Guava](../../jackson-datatype-guava)

* [#42](../../jackson-datatype-guava/issues/42): Polymorphic deserialization involving Guava Optional<T> is broken
