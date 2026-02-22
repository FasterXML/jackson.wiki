Patch version of [2.21](Jackson-Release-2.21), under development as of February 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1548](../../jackson-core/issues/1548): `StreamReadConstraints.maxDocumentLength` not checked when creating parser with fixed buffer
* [#1555](../../jackson-core/pull/1555): Enforce `StreamReadConstraints.maxNumberLength` for non-blocking (async) parser

#### [Databind](../../jackson-databind)

* [#5184](../../jackson-databind/issues/5184): `@JsonIgnore` on record method applied to record matching field at deserialization
    * Also fixed duplicate issue [#5624](../../jackson-databind/issues/562)
* [#5616](../../jackson-databind/issues/5616): `ObjectWriter` serializes reference types (like `AtomicReference`, `Optional`) with subtypes incompletely
* [#5674](../../jackson-databind/pull/5674): Fix NPE when deserializing `Throwable` with `null` "stackTrace"
* [#5706](../../jackson-databind/issues/5706): `TokenBuffer` serialization fails when buffer contains integer encoded as String

### Changes, data formats

#### Avro

* [#645](../../jackson-dataformats-binary/issues/645): Remove use of Avro `Schema.Parser().setValidate()` to allow use of Avro core 1.12.1 (2.x)

#### CBOR

* [#649](./../jackson-dataformats-binary/issues/649): `StreamReadConstraints.maxDocumentLength` not checked when creating parser with fixed buffer
* [#652](./../jackson-dataformats-binary/issues/652): Ensure CBOR backend supports `StreamReadConstraints.maxTokenCount`

#### Smile

* [#649](./../jackson-dataformats-binary/issues/649): `StreamReadConstraints.maxDocumentLength` not checked when creating parser with fixed buffer
* [#651](./../jackson-dataformats-binary/issues/651): Ensure Smile backend supports `StreamReadConstraints.maxTokenCount`

#### YAML

* [#610](../../jackson-dataformats-text/pull/610): Update to SnakeYAML 2.5
