Patch version of [2.10](Jackson-Release-2.10), not yet released.

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

* [#580](../../jackson-core/issues/580): FilteringGeneratorDelegate writeRawValue delegate to `writeRaw()` instead of `writeRawValue()`
* [#582](../../jackson-core/issues/582): `FilteringGeneratorDelegate` bug when filtering arrays (in 2.10.1)

#### [Databind](../../jackson-databind)

* [#2544](../../jackson-databind/issues/2544): `java.lang.NoClassDefFoundError` Thrown for compact profile1
* [#2553](../../jackson-databind/issues/2553): JsonDeserialize(contentAs=...) broken with raw collections
