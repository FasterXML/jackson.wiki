Patch not yet released

### Changes, core

#### [Streaming API](../../jackson-core)

* [#143](../../jackson-core/issues/143): Flaw in `BufferRecycler.allocByteBuffer(int,int)` that results in performance regression (at least for CBOR format module).

#### [Core Databind](../../jackson-databind)

* [#479](../../jackson-databind/issues/479): NPE on trying to deserialize a `String[]` from JSON Array that contains a `null` value (regression from 2.3)
