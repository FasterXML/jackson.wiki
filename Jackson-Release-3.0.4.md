Patch version of [3.0](Jackson-Release-3.0), under development as of Dec, 2025.

Following fixes will be included in this patch release.

## Changes, core

### [Streaming](../../jackson-core)

None so far

### [Databind](../../jackson-databind)

* [#5481](../../jackson-databind/issues/5481): `JsonMapper.Builder.modules(...)` ignores changes after `build()` due to internal saveState

## Changes, data formats

### CBOR

* [#640](../../jackson-dataformats-binary/issues/640): CBOR throws ArrayIndexOutOfBoundsException with long ASCII text

### [XML](../../jackson-dataformat-xml)

* [#793](../../jackson-dataformat-xml/issues/793): `XmlSerializationContext`: NPE _writeCapabilities not set for `SerializationContext`
