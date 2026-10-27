Patch version of [2.21](Jackson-Release-2.21), under development as of October 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

None yet

#### [Databind](../../jackson-databind)

* [#6315](../../jackson-databind/issues/6315): Map key deserializers should apply same type checks as bean deserializers
* [#6329](../../jackson-databind/pull/6329): Add JDK-bundled RowSet gadget siblings to deserialization deny-list

### Changes, dataformats

#### CBOR

* [#870](../../jackson-dataformats-binary/issues/870): Reject 0xFF lead byte in last quad of property names

#### Protobuf

* [#881](../../jackson-dataformats-binary/issues/881): Known field after a skipped unknown field gets wrong wire type / state / location, differently per `nextToken()` / `nextName*()`

#### Smile

* [#871](../../jackson-dataformats-binary/issues/871): Reject 0xFF lead byte in last quad of property names
