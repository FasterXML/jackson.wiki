Patch version of [2.9](Jackson-Release-2.9), not yet released.

Following fixes are included.

### Changes, core

#### [Streaming](../../jackson-core)

* [#414](../../jackson-core/issues/414): Base64 MIME variant does not ignore white space chars as per RFC2045

#### [Databind](../../jackson-databind)

* [#1845](../../jackson-databind/issues/1845): NPE deserializing collection with `@JsonCreator` and `ACCEPT_CASE_INSENSITIVE_PROPERTIES`

### Changes, dataformats

#### [Textual formats](../../jackson-dataformats-text/)

* [#62](../../jackson-dataformats-binary/issues/62): (yaml) SnakeYAML base64Coder is not OSGI exported
