Patch version of [2.21](Jackson-Release-2.21), under development as of February 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1541](../../jackson-core/issues/1541): Unexpected Illegal surrogate character when parsing field names
* [#1570](../../jackson-core/issues/1570): Fail parsing from `DataInput` if `StreamReadConstraints.getMaxDocumentLength()` set [GHSA-2m67-wjpj-xhg9]

#### [Databind](../../jackson-databind)

* [#5729](../../jackson-databind/issues/5729): ISO-8601 change prevents parsing negative timestamps (dates before 1970)
* [#5814](../../jackson-databind/issues/5814): Enum deserialization does not respect `JsonFormat.Feature.ACCEPT_CASE_INSENSITIVE_VALUES` override

### Changes, data formats

#### CSV

* [#615](../../jackson-dataformats-text/issues/615): Feature `CsvReadFeature.EMPTY_UNQUOTED_STRING_AS_NULL` ignored

### Changes, JVM Languages

#### [Kotlin](../../jackson-module-kotlin)

* [#1135](../../jackson-module-kotlin/pull/1135): Compatibility with Kotlin 1.9 is provided (see [kotlin#1129](../../jackson-module-kotlin/issues/1129))
