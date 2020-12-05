Patch version of [2.11](Jackson-Release-2.11), being developed as of December 2020.

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

* [#647](../../jackson-core/issues/647): Fix NPE in `writeNumber(String)` method of `UTF8JsonGenerator`, `WriterBasedJsonGenerator`

#### [Databind](../../jackson-databind)

* [#2894](../../jackson-databind/issues/2894): Fix type resolution for static methods (regression in 2.11.3)
* [#2944](../../jackson-databind/issues/2944): `@JsonCreator` on constructor not compatible with `@JsonIdentityInfo`, `PropertyGenerator`

### Changes, data formats

#### CBOR

* [#186](../../jackson-dataformats-binary/issues/186): Eager allocation of byte buffer can cause `java.lang.OutOfMemoryError` exception
