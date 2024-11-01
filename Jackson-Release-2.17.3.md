Patch version of [2.17](Jackson-Release-2.17), released on Nov 1st, 2024.
It may be the last patch to be released from 2.17 branch.

Following fixes are included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1331](../../jackson-core/pull/1331): Update to FastDoubleParser v1.0.1 to fix `BigDecimal` decoding problem
* [#1340](../../jackson-core/pull/1340): Missing `JsonFactory` "provides" SPI with JPMS in `jackson-core` module
* [#1352](../../jackson-core/pull/1352): Fix infinite loop due to integer overflow when reading large strings

#### [Databind](../../jackson-databind)

* [#4718](../../jackson-databind/issues/4718): Should not fail on trying to serialize `java.time.DateTimeException`

### Changes, data formats

#### [Ion](../../jackson-dataformats-binary)

* Upgrade `ion-java` to 1.11.9 (from 1.11.8)

#### [Protobuf](../../jackson-dataformats-binary)

* [#506](../../jackson-dataformats-binary/issues/506): Cannot deserialize `UUID` values

#### [YAML](../../jackson-dataformats-text)

* [#499](../../jackson-dataformats-text/pull/499): SnakeYAML upgrade to 2.3
