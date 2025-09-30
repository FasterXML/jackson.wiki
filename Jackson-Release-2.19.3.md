Patch version of [2.19](Jackson-Release-2.19), under development.

Following fixes will be included in this patch release.

### Changes, core

#### [Databind](../../jackson-databind)

-

### Changes, data formats

#### Avro

* [#601](../../jackson-dataformats-binary/issues/601): Jackson subtype Avro schema unions are non-deterministic and therefore incompatible with each other

#### CBOR

* [#616](../../jackson-dataformats-binary/issues/616): CBOR text gets truncated on decoding
