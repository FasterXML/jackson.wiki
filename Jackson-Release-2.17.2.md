Patch version of [2.17](Jackson-Release-2.17), released July 5, 2024.

Following fixes are included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1308](../../jackson-core/issues/1308): Relax validation by `NumberInput.looksLikeValidNumber()` to allow trailing dot (like `3.`)

#### [Databind](../../jackson-databind)

* [#4561](../../jackson-databind/issues/4561): Issues using `jackson-databind` 2.17.1 with Reactor (wrt `DeserializerCache` and `ReentrantLock`)
* [#4575](../../jackson-databind/issues/4575): StdDelegatingSerializer does not consider a Converter that may return null for a non-null input
* [#4577](../../jackson-databind/issues/4577): Cannot deserialize value of type `java.math.BigDecimal` from String "3." (not a valid representation)
* [#4595](../../jackson-databind/issues/4595): No way to explicitly disable wrapping in custom annotation processor
* [#4607](../../jackson-databind/issues/4607): `MismatchedInput`: No Object Id found for an instance of X to assign to property '@id'
* [#4610](../../jackson-databind/issues/4610): `DeserializationFeature.FAIL_ON_UNRESOLVED_OBJECT_IDS` does not work when
 used with Polymorphic type handling

### Changes, data formats

#### [CSV](../../jackson-dataformats-text)

* [#481](../../jackson-dataformats-text/issues/481): Fix issue in `setSchema()`

#### [Ion](../../jackson-dataformats-binary)

* [#497](../../jackson-dataformats-binary/issues/497): Failed copy(): `IonValueMapper` does not override copy()
* [#501](../../jackson-dataformats-binary/issues/501): Upgrade `ion-java` dependency to 1.11.8

#### [XML](../../jackson-dataformat-xml)

* [#657](../../jackson-dataformat-xml/issues/657): Nesting depth in `XmlReadContext` is not incremented/decremented on JsonToken.START_OBJECT/JsonToken.END_OBJECT
* Upgrade Woodstox dep to 6.7.0 

### Changes, datatypes

#### jakarta-jsonp

* [#46](../../jackson-datatypes-misc/issue/46): Invalid module info for `jakarta-jsonp`

### Changes, JVM Languages

#### [Kotlin](../../jackson-module-kotlin)

* [#799](../../jackson-module-kotlin/issues/799): Fixed problem with code compiled with 2.17.x losing backward compatibility.
