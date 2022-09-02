Patch version of [2.13](Jackson-Release-2.13), not yet released as of May 14, 2022.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None yet

#### [Databind](../../jackson-databind)

* [#3275](../../jackson-databind/issues/3275): JDK 16 Illegal reflective access for `Throwable.setCause()` with `PropertyNamingStrategy.UPPER_CAMEL_CASE`
* [#3565](../../jackson-databind/issues/3565): `Arrays.asList()` value deserialization has changed from mutable to immutable in 2.13
* [#3582](../../jackson-databind/issues/3582): Add check in `BeanDeserializer._deserializeFromArray()` to prevent use of deeply nested arrays

### Changes, data formats

#### YAML

* [#329](../../jackson-dataformats-text/issues/329): Update to SnakeYAML 1.31

### Changes, datatypes

#### [Collections](../../jackson-datatypes-collections)

* [#94](../../jackson-datatypes-collection/issues/94): Eclipse Collection serialization for Pairs does not work when upgrading to EC version 11.0.0

### Changes, Other modules

#### Jakarta XmlBind

* [#175](../../jackson-modules-base/issues/175): `jackson-module-jakarta-xmlbind-annotations` should use a Jakarta namespaced Activation API

### Changes, JVM Languages

#### [Kotlin](../../jackson-module-kotlin)

* [#556](../../jackson-module-kotlin/issues/556): Broken Kotlin 1.4 support in 2.13.2
