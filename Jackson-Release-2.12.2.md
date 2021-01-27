Patch version of [2.12](Jackson-Release-2.12), under development as of January 2021.

Following fixes will be included.

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#3022](../../jackson-databind/issues/3022): Property ignorals cause `BeanDeserializer `to forget how to read from arrays (not copying `_arrayDelegateDeserializer`)
* [#3025](../../jackson-databind/issues/3025): UntypedObjectDeserializer` mixes multiple unwrapped collections
