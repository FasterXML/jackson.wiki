Patch version of [3.3](Jackson-Release-3.3), under development as of December 2026.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1911](../../jackson-core/issues/1911): `ByteArrayBuilder.release()` returns the overflow block to `BufferRecycler`, so the first block is reallocated on every use
* [#1914](../../jackson-core/issues/1914): `TextBuffer` gives a smaller segment back to the `BufferRecycler` after trimming trailing spaces
* [#1931](../../jackson-core/pull/1931): Enforce `maxDocumentLength` on every byte read for `DataInput` parser [GHSA-6m9w-vw28-xv3p]
* [#1933](../../jackson-core/pull/1933): Remove obsolete Boost attribution for shaded FastDoubleParser
* [#1936](../../jackson-core/pull/1936): Improve `ByteQuadsCanonicalizer` hash mixing for 2-quad property names [GHSA-xxg7-vcww-wc3q] 
* [#1938](../../jackson-core/pull/1938): Improve `ByteQuadsCanonicalizer` hash mixing for names of 3 or more quads

#### [Databind](../../jackson-databind)

* [#6493](../../jackson-databind/issues/6493): `FloatNode.canConvertToExactIntegral()` returns `false` for integral values outside of `int` range
* [#6632](../../jackson-databind/issues/6632): `DoubleNode` accepts 2^63 as a `long` and `FloatNode` accepts 2^31 as an `int`
* [#6638](../../jackson-databind/issues/6638): `Locale` deserializer does not read `Locale.toString()` form with script or extensions (`"zh_TW_#Hant"`), as written by 2.x (3.x regression)
* [#6644](../../jackson-databind/pull/6644): Reduce stack frames per nesting level in `BeanDeserializer`
* [#6645](../../jackson-databind/pull/6645): Reduce stack frames for polymorphic Creator-based beans in `BeanDeserializer.deserialize()`
* [#6648](../../jackson-databind/issues/6648): `RawValue` wrapping a `String` writes nothing under polymorphic typing, producing invalid JSON
* [#6651](../../jackson-databind/issues/6651): Merging duplicate properties into a `List` loses an earlier `null` value (`UntypedObjectDeserializerNR`)
* [#6652](../../jackson-databind/issues/6652): Integral input uses the delegating creator even when a `long` creator exists
* [#6653](../../jackson-databind/issues/6653): `ORDER_MAP_ENTRIES_BY_KEYS` fails with NPE for a `null` key in a non-`HashMap` map
* [#6654](../../jackson-databind/issues/6654): `ClassUtil.getRootCause()` loops forever on an exception cause cycle
* [#6656](../../jackson-databind/issues/6656): `NamedType.setName()` leaves the cached `hashCode` stale, breaking the `equals`/`hashCode` contract
* [#6682](../../jackson-databind/pull/6682): Apply type ids, filters and inclusion to `null`-keyed Map entry with `ORDER_MAP_ENTRIES_BY_KEYS`
* [#6698](../../jackson-databind/pull/6698): Fix `AnnotatedClass._fields()` to cache collected Fields
* [#6715](../../jackson-databind/pull/6715): Fix serialization of `EnumSet` with unknown element type, content inclusion `NON_DEFAULT`

### Changes, data formats

#### CSV

* [#816](../../jackson-dataformats-text/issues/816): `YAMLFactory` takes an extra `BufferRecycler` from the pool per parser and never gives it back

#### YAML

* [#829](../../jackson-dataformats-text/issues/829): `YAMLAnchorReplayingParser` resolves aliases against anchors of earlier documents
* [#833](../../jackson-dataformats-text/pull/833): Limit total events replayed for aliases in `YAMLAnchorReplayingParser` [GHSA-69r6-pqjf-63xx]
* [#834](../../jackson-dataformats-text/pull/834): Allow configuring limits of `YAMLAnchorReplayingParser` via `YAMLAnchorReplayingFactory.builder()` 
* [#836](../../jackson-dataformats-text/issues/836): `YAMLFactory` constructed with builder is not JDK serializable (since 3.2)
