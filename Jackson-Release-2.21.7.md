Patch version of [2.21](Jackson-Release-2.21), under development as of August 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1649](../../jackson-core/issues/1649): Optimize `NumberInput.looksLikeValidNumber` [CVE-2026-89407]
* [#1668](../../jackson-core/issues/1668): `WriterBasedJsonGenerator` throws `ArrayIndexOutOfBoundsException` when a zero-length custom escape ends exactly at the output buffer boundary
* [#1698](../../jackson-core/pull/1698): Honor `maxErrorTokenLength` in `UTF8DataInputJsonParser` [CVE-2026-89425]
* [#1713](../../jackson-core/issues/1713): `UTF32Reader` corrupts or drops the low surrogate when a supplementary character splits across a read() boundary

#### [Databind](../../jackson-databind)

* [#6185](../../jackson-databind/issues/6185): Unresolved IPv6 InetSocketAddress serialized without brackets, losing port on round-trip
* [#6203](../../jackson-databind/pull/6203): Prevent unbounded growth of type id cache in `TypeDeserializer` [CVE-2026-91776]
* [#6204](../../jackson-databind/pull/6204): Avoid quadratic forward-reference resolution in Collection/Map deserializers [CVE-2026-91777]
* [#6205](../../jackson-databind/pull/6205): Avoid quadratic forward-reference resolution in `ObjectArrayDeserializer`

### Changes, dataformats

#### Avro

* [#785](../../jackson-dataformats-binary/issues/785): Support `StreamReadConstraints.maxDocumentLength` and `maxTokenCount` in Avro parser

#### Ion

* [#803](../../jackson-dataformats-binary/pull/803): Support `StreamReadConstraints.maxNestingDepth` in Ion parser
* [#805](../../jackson-dataformats-binary/pull/805): Support `StreamReadConstraints.maxDocumentLength` in Ion parser

#### Properties

* [#738](../../jackson-dataformats-text/pull/738): Support `StreamReadConstraints.maxDocumentLength()` in Properties parser

#### Protobuf

* [#776](../../jackson-dataformats-binary/pull/776): Fix `writeString(char[],int,int)` writing enum values twice
* [#783](../../jackson-dataformats-binary/issues/783): Support `StreamReadConstraints.maxDocumentLength` in `ProtobufParser`

#### Smile

* [#761](../../jackson-dataformats-binary/issues/761): Async Smile parser misses #312 NUL-padding: short property name collides with NUL-prefixed longer one
* [#770](../../jackson-dataformats-binary/pull/770): Fix async parser decoding of short ASCII values split across input feeds

#### TOML

* [#723](../../jackson-dataformats-text/pull/723): Fix `TomlGenerator.writeNumber(short)` writing an extra empty line
* [#736](../../jackson-dataformats-text/pull/736): Support `StreamReadConstraints` maxNameLength/maxDocumentLength in TOML parser

#### YAML

* [#737](../../jackson-dataformats-text/pull/737): Support `StreamReadConstraints` maxNameLength/maxDocumentLength in YAML parser
