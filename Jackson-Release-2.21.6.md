Patch version of [2.21](Jackson-Release-2.21), under development as of July 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

N/A

#### [Databind](../../jackson-databind)

N/A

### Changes, dataformats

#### Protobuf

* [#708](../../jackson-dataformats-binary/issues/708): Proto3 fields without label fail to parse
* [#714](../../jackson-dataformats-binary/issues/714): Packed repeated field fails to decode when array spans an input buffer reload
* [#715](../../jackson-dataformats-binary/issues/715): ProtobufGenerator._reportWrongWireType() always reports `string`, ignoring actual type
