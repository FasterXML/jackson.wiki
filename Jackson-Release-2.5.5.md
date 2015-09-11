Patch version of [2.5](Jackson Release 2.5), not yet released as of July 2015.

### Changes, core

#### [Databind](../../jackson-databind)

* [#844](../../jackson-databind/issues/844): Using `@JsonCreator` still causes invalid path references in JsonMappingException
* [#852](../../jackson-databind/issues/852): Accept scientific number notation for quoted numbers too
* [#878](../../jackson-databind/issues/878): `serializeWithType` on `BeanSerializer` does not `setCurrentValue`
