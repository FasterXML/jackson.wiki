Patch version of [2.20](Jackson-Release-2.20), under development (October 2025).

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1473](../../jackson-core/issues/1473): Bug with Surrogates + Segments in the `UTF8JsonGenerator`

#### [Databind](../../jackson-databind)

* [#5292](../../jackson-databind/issues/5292): `MapperFeature.FIX_FIELD_NAME_UPPER_CASE_PREFIX` does not work with Constructor parameters

### Changes, data formats

#### Avro

* [#601](../../jackson-dataformats-binary/issues/601): Jackson subtype Avro schema unions are non-deterministic and therefore incompatible with each other

#### CBOR

* [#599](../../jackson-dataformats-binary/issues/599): (cbor) Unable to deserialize stringref-enabled CBOR with ignored properties
* [#616](../../jackson-dataformats-binary/issues/616): CBOR text gets truncated on decoding

#### Ion

* [#623](../../jackson-dataformats-binary/pull/623): (ion) Upgrade `ion-java` dep to 1.11.11 (from 1.11.10)
