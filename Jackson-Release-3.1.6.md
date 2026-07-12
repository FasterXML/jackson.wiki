Patch version of [3.1](Jackson-Release-3.1), under development as of July 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1630](../../jackson-core/issues/1630): `UTF8StreamJsonParser.nextName()` ignores `JsonReadFeature.ALLOW_LEADING_DECIMAL_POINT_FOR_NUMBERS`

#### [Databind](../../jackson-databind)

None

### Changes, dataformats

#### Protobuf

* [#708](../../jackson-dataformats-binary/issues/708): Proto3 fields without label fail to parse
