Possible patch version of [2.18](Jackson-Release-2.18), open for development as of September 2026.

Following fixes would be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None yet

#### [Databind](../../jackson-databind)

None yet

### Changes, dataformats

#### Avro

* [#819](../../jackson-dataformats-binary/issues/819): Avro `bytes` value allocated to declared length before checking available content [CVE-2026-104015]

#### Protobuf

* [#817](../../jackson-dataformats-binary/pull/817): Improve length validation for length-prefixed values in `ProtobufParser` [CVE-2026-104016][CVE-2026-104017]
