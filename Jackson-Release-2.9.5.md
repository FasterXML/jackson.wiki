Patch version of [2.9](Jackson-Release-2.9), not yet released (as of January 2018).

Following fixes are included.

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#1911](../../jackson-databind/issues/1911): Allow serialization of `BigDecimal` as String, using
`@JsonFormat(shape=Shape.String)`, config overrides
