Patch version of [3.1](Jackson-Release-3.1), under development as of March 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None

#### [Databind](../../jackson-databind)

* [#5857](../../jackson-databind/issues/5857): `TypeFactory._fromParamType` `StackOverflowError` with mutually recursive generic bounds (regression in 3.1.0)
