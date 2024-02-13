Possible patch version of [2.15](Jackson-Release-2.15), open for development as of December 2023.
If released is likely to be the last full patch release for 2.15 branch.

Following fixes will be included in this patch release, if released.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1146](../../jackson-core/issues/1146): `JsonParserDelegate` missing overrides for `canParseAsync()`, `getNonBlockingInputFeeder()`
* [#1161](../../jackson-core/issues/1161): NPE in "FastDoubleParser", method "JavaBigDecimalParser.parseBigDecimal()"

#### [Databind](../../jackson-databind)

* [#1172](../../jackson-databind/issues/1172): `@JsonView` doesn't work with `@JsonCreator`
* [#3133](../../jackson-databind/issues/3133): Map deserialization results in different numeric classes based on json ordering (BigDecimal / Double) when used in combination with @JsonSubTypes
* [#4185](../../jackson-databind/issues/4185): `@JsonIgnoreProperties` with `@JsonTypeInfo(include = JsonTypeInfo.As.EXTERNAL_PROPERTY)` does not work
* [#4303](../../jackson-databind/issues/4303): `ObjectReader` is not serializable if it's configured for polymorphism
* [#4378](../../jackson-databind/issues/4378): `TextNode.equals()` throws `NullPointerException` when `TextNode` constructed with `null`
