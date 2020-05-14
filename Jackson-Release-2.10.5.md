Patch version of [2.10](Jackson-Release-2.10), not yet released.

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

[#616](../../jackson-core/issues/616): Parsing JSON with `ALLOW_MISSING_VALUE` enabled results in endless stream of `VALUE_NULL` tokens

#### [Databind](../../jackson-databind)

### Changes, data formats

#### [XML](../../jackson-dataformat-xml)

* [#395](../../jackson-dataformat-xml/issues/395): Namespace repairing generates xmlns definitions for xml: prefix (which is implicit)
