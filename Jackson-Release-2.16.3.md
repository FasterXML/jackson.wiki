Possible patch version of [2.16](Jackson-Release-2.16), open for development as of July 2024.

Following fixes will be included in this patch release, if released.

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#4564](../../jackson-databind/issues/4564): Possible 2.16.0 Enum-as-JSON-Object serialization regression
* [#4581](../../jackson-databind/issues/4581): Incompatible Constructor Parameter Type in `EnumDeserializer`
* [#4787](../../jackson-databind/issues/4787): Wrong `String.format()` in `StdDelegatingDeserializer` hides actual error

### Changes, data formats

#### [Protobuf](../../jackson-dataformats-binary)

* [#506](../../jackson-dataformats-binary/issues/506): Cannot deserialize `UUID` values

#### [XML](../../jackson-dataformat-xml)

* [#509](../../jackson-dataformat-xml/issues/509): Exception when parsing `List`s of mixed content (since 2.13.0)
