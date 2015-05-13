Patch version of [2.5](Jackson Release 2.5). Not yet released.

### Changes, core

#### [Databind](../../jackson-databind)

* [#676](../../jackson-databind/issues/676): Deserialization of class with generic collection inside depends on how is was deserialized first time
* [#771](../../jackson-databind/issues/771): Annotation bundles ignored when added to Mixin
* [#774](../../jackson-databind/issues/774): `NPE` from `SqlDateSerializer` as `_useTimestamp` is not checked for being null
* [#785](../../jackson-databind/issues/785): Add handlings for classes which are available in `Thread.currentThread().getContextClassLoader()`

### Changes, datatypes

#### [Joda](../../jackson-datatype-joda)

* [#60](../../jackson-datatype-joda/issues/60): Configured date/time format not considered when serializing Joda Instant

