[Jackson Version](Jackson-Releases) 2.15 is being planned as of November 2022.

This wiki page gives a list of links to all changes (with brief descriptions) that will be included, as well as about some of the active plans for changes and fixes to include.

-----

## Patches

No release yet

## Documentation

None written yet.

## Changes, compatibility

None yet

### Compatibility: JDK requirements

None yet

-----

Changes to be included in the release.

## Full Change list

### Changes, core

#### [Annotations](../../jackson-annotations)

No changes yet

#### [Streaming](../../jackson-core)

* [#851](../../jackson-core/pull/851): Add `StreamReadFeature.USE_FAST_BIG_NUMBER_PARSER` to enable faster `BigDecimal`, `BigInteger` parsing

#### [Databind](../../jackson-databind)

* [#3654](../../jackson-databind/issues/3654): Infer `@JsonCreator(mode = Mode.DELEGATING)` from use of `@JsonValue`)
* [#3676](../../jackson-databind/issues/3676): Allow use of `@JsonCreator(mode = Mode.PROPERTIES)` creator for POJOs with "empty String" coercion
* [#3680](../../jackson-databind/issues/3680): Timestamp in classes inside jar showing 02/01/1980
* [#3682](../../jackson-databind/issues/3682): Transient `Field`s are not ignored as Mutators if there is visible Getter

### Changes, datatypes

#### [Hibernate](../../jackson-datatype-hibernate)

* [#158](../../jackson-datatype-hibernate/issues/158): Add `jackson-datatype-hibernate6` for Hibernate 6
