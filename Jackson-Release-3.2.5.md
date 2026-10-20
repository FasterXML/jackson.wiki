Potential patch version of [3.2](Jackson-Release-3.2), open for development as of October 2026.
May or may not be released before non-LTS branch closes with 3.3.0 release.

Following fixes would be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1782](../../jackson-core/issues/1782): Overlong 2- and 3-byte UTF-8 sequences in String values and comments are decoded instead of rejected
* [#1784](../../jackson-core/issues/1784): UTF-8 parsers may return wrong cached property name for names containing 0xFF bytes
* [#1787](../../jackson-core/issues/1787): `CharTypes#charToHex` handles non-ASCII incorrectly

#### [Databind](../../jackson-databind)

None

### Changes, data types

