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
* [#714](../../jackson-dataformats-binary/issues/714): Packed repeated field fails to decode when array spans an input buffer reload
* [#715](../../jackson-dataformats-binary/issues/715): ProtobufGenerator._reportWrongWireType() always reports `string`, ignoring actual type

#### Smile

* [#720](../../jackson-dataformats-binary/issues/720): `SmileGenerator` writes past output buffer (`ArrayIndexOutOfBoundsException`) for very long Strings due to int overflow in maxLen

#### TOML

* [#702](../../jackson-dataformats-text/pull/702): Expand TOML dotted key nesting checks
