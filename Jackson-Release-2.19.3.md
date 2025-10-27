Patch version of [2.19](Jackson-Release-2.19), under development.

Following fixes will be included in this patch release.

### Changes, core

#### [Databind](../../jackson-databind)

-

### Changes, data formats

#### Avro

* [#601](../../jackson-dataformats-binary/issues/601): Jackson subtype Avro schema unions are non-deterministic and therefore incompatible with each other

#### CBOR

* [#599](../../jackson-dataformats-binary/pull/599): (cbor) Unable to deserialize stringref-enabled CBOR with ignored properties
* [#616](../../jackson-dataformats-binary/issues/616): CBOR text gets truncated on decoding

#### Ion

* [#623](../../jackson-dataformats-binary/pull/623): (ion) Upgrade `ion-java` dep to 1.11.11 (from 1.11.10)
