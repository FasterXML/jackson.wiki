Patch version of [2.21](Jackson-Release-2.21), under development as of March 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None

#### [Databind](../../jackson-databind)

* [#5840](../../jackson-databind/issues/5840): Jackson 2.21 throws Conflicting property-based creators if both default (0-arg) and multi-arg constructor annotated
* [#5870](../../jackson-databind/issues/5870): `EnumMap` and `EnumSet` properties ignore `@JsonDeserialize(contentConverter)`

### Changes, Other modules

#### Blackbird

* [#339](../../jackson-modules-base/issues/339): `@JsonView` deserialization filtering is broken when `BlackbirdModule` is registered
