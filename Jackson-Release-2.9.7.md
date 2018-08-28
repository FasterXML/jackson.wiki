Patch version of [2.9](Jackson-Release-2.9), not yet released as of June 2018.

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#2060](../../jackson-databind/issues/2060): `UnwrappingBeanPropertyWriter` incorrectly assumes the found serializer is of type `UnwrappingBeanSerializer`
* [#2079](../../jackson-databind/issues/2079): NPE when visiting StaticListSerializerBase
* [#2082](../../jackson-databind/issues/2082): `FactoryBasedEnumDeserializer` should be cachable
* [#2096](../../jackson-databind/issues/2096): `TreeTraversingParser` does not take base64 variant into account
* [#2109](../../jackson-databind/issues/2109): Canonical string for reference type is built incorrectly

### Changes, datatypes

#### [Hibernate](../../jackson-datatype-hibernate)

* [#111](../../jackson-datatype-hibernate/issues/111): Class cast exception on hibernate5 module (with Hibernate 5.1+)

#### [Joda](../../jackson-datatype-joda)

* [#99](../../jackson-datatype-joda/issues/99): Binary compatibility broken in 2.9.x in `DateTimeSerializer`
