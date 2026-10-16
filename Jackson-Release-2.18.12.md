Possible patch version of [2.18](Jackson-Release-2.18), open for development as of October 2026.

Following fixes would be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None yet

#### [Databind](../../jackson-databind)

* [#5967](../../jackson-databind/pull/5967): Renamed `@JsonIgnore`d setters can deserialize via private fields [CVE-2026-54516]
* [#6827](../../jackson-databind/pull/6827): Validate type parameters and array element types of type ids [CVE-2026-110879]

### Changes, dataformats

#### Avro

* [#819](../../jackson-dataformats-binary/issues/819): Avro `bytes` value allocated to declared length before checking available content [CVE-2026-104015]

#### CBOR

* [#821](../../jackson-dataformats-binary/issues/821): `CBORParser.TagList` should grow its backing array geometrically [CVE-2026-106554]

#### Protobuf

* [#817](../../jackson-dataformats-binary/pull/817): Improve length validation for length-prefixed values in `ProtobufParser` [CVE-2026-104016][CVE-2026-104017]

#### Smile

* [#770](../../jackson-dataformats-binary/pull/770): Fix async parser decoding of short ASCII values split across input feeds
* [#825](../../jackson-dataformats-binary/issues/825): Non-blocking Smile parser should validate raw binary length and not pre-allocate full buffer [CVE-2026-104895]
* [#830](../../jackson-dataformats-binary/issues/830): Non-blocking Smile parser silently drops truncated root-level value at end-of-input
* [#833](../../jackson-dataformats-binary/issues/833): Non-blocking `_decodeShortUnicodeText()` reads past declared String length on truncated UTF-8 sequence
