Possible patch version of [2.16](Jackson-Release-2.16), open for development as of November 2023.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1141](../../jackson-core/issues/1141): NPE in `Version.equals()` if snapshot-info `null`
* [#1161](../../jackson-core/issues/1161): NPE in "FastDoubleParser", method "JavaBigDecimalParser.parseBigDecimal()"
* [#1168](../../jackson-code/issues/1168): `JsonPointer.append(JsonPointer.tail())` includes the original pointer 

#### [Databind](../../jackson-databind)

* [#4200](../../jackson-databind/issues/4200): `JsonSetter(contentNulls = FAIL)` is ignored in delegating `@JsonCreator` argument
* [#4216](../../jackson-databind/issues/4216): Primitive array deserializer not being captured by `DeserializerModifier`
* [#4219](../../jackson-databind/issues/4219): `JsonNode.findValues()` and `findParents()` missing expected values in 2.16.0

### Changes, dataformats

#### [Ion]

* [#303](../../jackson-dataformats-binary/issues/303): `NullPointerException` in `IonParser.nextToken()`

#### [XML](../../jackson-dataformat-xml)

* [#616](../../jackson-dataformat-xml/pull/616): Fix mismatch in `setNextIsUnwrapped(boolean)` in `XmlBeanSerializerBase#serializeFieldsFiltered()`

#### YAML

* [#445](../../jackson-dataformats-text/issues/445): `YAMLParser` throws unexpected `NullPointerException` in certain number parsing cases

### Changes, datatypes

#### [Java 8 date/time](../../jackson-modules-java8/datetime)

* [#286](../../jackson-modules-java8/issues/286): Breaking change in `InstantDeserializer` API between 2.15 and 2.16
* [#288](../../jackson-modules-java8/issues/288): `LocalDateTime` serialization issue with custom-configured `LocalDateTimeSerializer`

### Changes, Other modules

#### Jakarta XML Bind Annotations

* [#231](../../jackson-modules-base/issues/231): Missed change of `javax.activation;resolution:=optional` to `jakarta.activation;resolution:=optional` in `jakarta-xmlbind/pom.xml`

### Changes, Providers

#### Jakarta-RS Providers

* [#178](../../jackson-jakarta-rs-providers/issues/23): Deprecate local `LRUMap`, use `jackson-databind` provided one instead

#### JAX-RS Providers

* [#178](../../jackson-jaxrs-providers/issues/178): Deprecate local `LRUMap`, use `jackson-databind` provided one instead
