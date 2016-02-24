Patch version of [2.6](Jackson Release 2.6), not yet released

### Changes, core

#### [Databind](../../jackson-databind)

* [#1088](../../jackson-databind/1088): NPE possibility in `SimpleMixinResolver`
* [#1099](../../jackson-databind/1099): Fix custom comparator container node traversal
* [#1108](../../jackson-databind/1108): Jackson not continue to parse after `DeserializationFeature.FAIL_ON_INVALID_SUBTYPE` error
* [#1112](../../jackson-databind/1112): Detailed error message from custom key deserializer is discarded

### Changes, dataformats

#### [CBOR](../../jackson-dataformat-cbor)

* [#18](../../jackson-dataformat-cbor/issues/18): Correct parsing of zero length byte strings

#### [Smile](../../jackson-dataformat-smile)

* [#34](../../jackson-dataformat-smile/issues/34): Deserialize error "Invalid type marker byte" for 'long' field names (57 characters or longer)
