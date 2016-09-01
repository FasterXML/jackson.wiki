Patch version of [2.7](Jackson Release 2.7), not yet released.

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

* [#317](../../jackson-core/issues/317): `ArrayIndexOutOfBoundsException`: 200 on floating point number with exactly 200-length decimal part

#### [Databind](../../jackson-databind)

* [#1359](../../jackson-databind/issues/1359): Improve `JsonNode` deserializer to create `FloatNode` if parser supports
