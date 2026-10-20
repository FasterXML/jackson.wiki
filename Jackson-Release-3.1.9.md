Patch version of [3.1](Jackson-Release-3.1), under development as of October 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1782](../../jackson-core/issues/1782): Overlong 2- and 3-byte UTF-8 sequences in String values and comments are decoded instead of rejected
* [#1784](../../jackson-core/issues/1784): UTF-8 parsers may return wrong cached property name for names containing 0xFF bytes
* [#1787](../../jackson-core/issues/1787): `CharTypes#charToHex` handles non-ASCII incorrectly

#### [Databind](../../jackson-databind)

None

### Changes, data types

