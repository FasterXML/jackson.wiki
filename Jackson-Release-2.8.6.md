Patch version of [2.8](Jackson Release 2.8), not yet released.

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

* [#335](../../jackson-core/issues/335): Missing exception for invalid last character of base64 string to decode using `Base64Variant.decode()`

#### [Databind](../../jackson-databind/)

* [#1453](../../jackson-databind/issues/1453): `UntypedObjectDeserializer` does not retain `float` type (over `double`)
