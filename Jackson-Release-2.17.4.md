Patch version of [2.17](Jackson-Release-2.17), is a possible patch to be released from 2.17 branch.
If it gets released, it will very likely be the last patch from the branch.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

### Changes, data formats

#### Smile

* [#541](../../jackson-dataformats-binary/issues/541): `SmileParser.getValueAsString()` FIELD_NAME bug (same for CBOR, Protobuf)

### Changes, datatypes

#### [Java 8 date/time](../../jackson-modules-java8/)

* [#124](../../jackson-modules-java8/issues/124): Issue serializing and deserializing `LocalDateTime.MAX` and `LocalDateTime.MIN`
