Patch version of [3.1](Jackson-Release-3.1), under development as of December 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None

#### [Databind](../../jackson-databind)

* [#6644](../../jackson-databind/pull/6644): Reduce stack frames per nesting level in `BeanDeserializer`
* [#6645](../../jackson-databind/pull/6645): Reduce stack frames for polymorphic Creator-based beans in `BeanDeserializer.deserialize()`
