Patch version of [3.1](Jackson-Release-3.1), under development as of April 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None yet

#### [Databind](../../jackson-databind)

* [#5898](../../jackson-databind/issues/5898): `DoubleDeserializer` rejects "+INF"/"+Infinity" despite accepting "INF"/"Infinity" and "-INF"/"-Infinity"

### Changes, Other modules

#### Afterburner

* [#343](../../jackson-modules-base/issues/343): Deserialization Failed when an unknown property is added in JSON when using Afterburner Module
