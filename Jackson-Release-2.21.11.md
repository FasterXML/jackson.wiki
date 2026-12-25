Patch version of [2.21](Jackson-Release-2.21), under development as of December 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1933](../../jackson-core/pull/1933): Remove obsolete Boost attribution for shaded FastDoubleParser
* [#1936](../../jackson-core/pull/1936): Improve `ByteQuadsCanonicalizer` hash mixing for 2-quad property names [GHSA-xxg7-vcww-wc3q] 
* [#1938](../../jackson-core/pull/1938): Improve `ByteQuadsCanonicalizer` hash mixing for names of 3 or more quads

#### [Databind](../../jackson-databind)

* [#6644](../../jackson-databind/pull/6644): Reduce stack frames per nesting level in `BeanDeserializer`

#### YAML

* [#829](../../jackson-dataformats-text/issues/829): `YAMLAnchorReplayingParser` resolves aliases against anchors of earlier documents
* [#833](../../jackson-dataformats-text/pull/833): Limit total events replayed for aliases in `YAMLAnchorReplayingParser` [GHSA-69r6-pqjf-63xx]
