Patch release has not yet been made (as of 28-Feb-2014).

Here are the changes scheduled for this patch release.

### Changes, core

#### [Core Streaming](../../jackson-core)

* [#126](../../jackson-core/issues/126): Revert some 1.6 back to make core lib work with Android 2.2 (FroYo) (NOTE: temporary; not merged in 2.4)
* [#129](../../jackson-core/issues/129): Missing delegation method, `JsonParserDelegate.isExpectedStartArrayToken()`

#### [Core Databind](../../jackson-databind)

* [#378](../../jackson-databind/issues/378): Fix a problem with custom `Enum` deserializer construction
* [#379](../../jackson-databind/issues/379): Fix a problem with (re)naming of Creator properties; needed to make [Paranamer](../../jackson-module-paranamer/) module work with `NamingStrategy`
* [#398](../../jackson-databind/issues/398): Should deserialize empty (not null) URI from empty String
* [#406](../../jackson-databind/issues/406): `@JsonTypeIdResolver` not working with external type ids
* [#411](../../jackson-databind/issues/411): `NumberDeserializers` throws exception with `NaN` and +/- Infinity
* [#412](../../jackson-databind/issues/412): `ObjectMapper.writerWithType()` does not change root name being used
* Added `BeanSerializerBase._serializeObjectId()` needed by modules that override standard BeanSerializer; specifically, XML module.
