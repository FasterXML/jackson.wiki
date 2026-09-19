Possible patch version of [2.18](Jackson-Release-2.18), open for development as of August 2026.

Following fixes would be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1649](../../jackson-core/issues/1649): Optimize `NumberInput.looksLikeValidNumber` [CVE-2026-89407]
* [#1698](../../jackson-core/pull/1698): Honor `maxErrorTokenLength` in `UTF8DataInputJsonParser` [CVE-2026-89425]

#### [Databind](../../jackson-databind)

* [#6185](../../jackson-databind/issues/6185): Unresolved IPv6 InetSocketAddress serialized without brackets, losing port on round-trip
* [#6203](../../jackson-databind/pull/6203): Prevent unbounded growth of type id cache in `TypeDeserializer` [CVE-2026-91776]
* [#6204](../../jackson-databind/pull/6204): Avoid quadratic forward-reference resolution in Collection/Map deserializers [CVE-2026-91777]

### Changes, dataformats

#### Avro

* [#785](../../jackson-dataformats-binary/issues/785): Support `StreamReadConstraints.maxDocumentLength` and `maxTokenCount` in Avro parser

#### Ion

* [#803](../../jackson-dataformats-binary/pull/803): Support `StreamReadConstraints.maxNestingDepth` in Ion parser
* [#805](../../jackson-dataformats-binary/pull/805): Support `StreamReadConstraints.maxDocumentLength` in Ion parser

#### Properties

* [#738](../../jackson-dataformats-text/pull/738): Support `StreamReadConstraints.maxDocumentLength()` in Properties parser

#### Protobuf

* [#783](../../jackson-dataformats-binary/issues/783): Support `StreamReadConstraints.maxDocumentLength` in `ProtobufParser`

#### TOML

* [#736](../../jackson-dataformats-text/pull/736): Support `StreamReadConstraints` maxNameLength/maxDocumentLength in TOML parser

#### YAML

* [#737](../../jackson-dataformats-text/pull/737): Support `StreamReadConstraints` maxNameLength/maxDocumentLength in YAML parser
