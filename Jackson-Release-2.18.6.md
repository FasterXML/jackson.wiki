Patch version of [2.18](Jackson-Release-2.18), under development as of November 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1512](../../jackson-core/issues/1512): Number-parsing fix for `UTF8DataInputJsonParser`
* [#1548](../../jackson-core/issues/1548): `StreamReadConstraints.maxDocumentLength` not checked when creating parser with fixed buffer
