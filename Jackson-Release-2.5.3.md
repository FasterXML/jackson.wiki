Patch version of [2.5](Jackson Release 2.5). Not yet released (as of April 2015).

### Changes, core

#### [Core Databind](../../jackson-databind)

* [#731](../../jackson-databind/issues/731): `XmlAdapter` result marshaling error in case of ValueType==`Object.class`
* [#742](../../jackson-databind/issues/742): Allow deserialization of `null` Object Id	(missing already allowed)
* [#744](../../jackson-databind/issues/744): Custom deserializer with parent object update failing
* [#745](../../jackson-databind/issues/745): `EnumDeserializer.deserializerForCreator()` fails when used to deserialize a Map key

### Changes, datatypes

#### [JSR-310](../../jackson-datatype-jsr310)

* [#21](../../jackson-datatype-jsr310/issues/21): `ClassNotFoundException` in OSGi

### Changes, data formats

#### [CSV](../../jackson-dataformat-csv)

* [#75](../../jackson-dataformat-csv/issues/75): Support escapes at beginning of the file

### Changes, other modules

#### [Scala](../../jackson-module-scala)

* [#135](../../jackson-module-scala/issues/135): `@JsonScalaEnumeration` doesn't apply inside an `Option`
* [#138](../../jackson-module-scala/issues/138): `JsonTypeInfo` for classes inside a Seq
* [#139](../../jackson-module-scala/issues/139): Failed serialization of objects with collections of objects when using a custom `TypeResolverBuilder`

