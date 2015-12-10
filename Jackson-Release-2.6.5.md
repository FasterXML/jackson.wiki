Patch version of [2.6](Jackson Release 2.6), not yet released.

### Changes, dataformats

#### [CBOR](../../jackson-dataformat-cbor)

* [#15](../../jackson-dataformat-cbor/issues/15): `CBORParser.getNumberType()` returns `DOUBLE` even if the generator has been fed with a float

#### [Smile](../../jackson-dataformat-smile)

* [#30](../../jackson-dataformat-smile/issues/30): Problem decoding "empty" Map key (String with length 0) with `nextFieldName()`
