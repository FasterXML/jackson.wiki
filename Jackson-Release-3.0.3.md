Patch version of [3.0](Jackson-Release-3.0), under development as of Nov, 2025.

Following fixes will be included in this patch release.

## Changes, core

### [Streaming](../../jackson-core)

* [#1418](../../jackson-core/issues/1418): `TokenFilter#includeEmptyArray()` causes an error in some cases where an object element is filtered

### [Databind](../../jackson-databind)

* [#5368](../../jackson-databind/issues/5368): Optimize performance of `ObjectMapper.convertValue()` when `TokenBuffer` passed as `fromValue`
* [#5393](../../jackson-databind/issues/5393): `@JsonAnyGetter` property gets included in generated schema
* [#5398](../../jackson-databind/issues/5398): `@JsonProperty.value` + `@JsonIgnore` on setter does not work anymore since 2.18.4
* [#5401](../../jackson-databind/issues/5401): Regression with `@JsonCreator` that returns `null` for empty strings
* [#5407](../../jackson-databind/issues/5407): Jackson 3 `JsonNode#required(java.lang.String)` throws `JsonNodeException` different from JavaDoc
* [#5414](../../jackson-databind/issues/5414): `NullPointerException` in `AnnotatedMember.annotations()` when no annotations are present
* [#5416](../../jackson-databind/issues/5416): Annotations on an interface that's part of a JDK proxy are not honored with Jackson 3
* [#5429](../../jackson-databind/issues/5429): Formatting and Parsing of Large ISO-8601 Dates is inconsistent
* [#5432](../../jackson-databind/issues/5432): Jackson 3 ignores `@JsonProperty` when Enum value is used as Map key

## Changes, data formats

### CSV

* [#10](../../jackson-dataformats-text/issues/10): Missing `null` writes when writing `Object[]` values

### YAML

* [#154](../../jackson-dataformats-text/issues/154): YAML file with no content throws `MismatchedInputException` when binding to Object type (POJO etc)

## Changes, data types

### Collections (Eclipse-collections, Guava, ...)

* [#205](../../jackson-datatypes-collections/issues/205): Restore SPI metadata for non-module apps

### Misc (org.json, joda-money, ...)

* [#78](../../jackson-datatypes-misc/issues/78): Restore SPI metadata for non-module apps


## Changes, other modules

### Base Modules (Afterburner, Blacbkird, ...)

* [#323](jackson-modules-base/issues/323): Restore SPI metadata for non-module apps
