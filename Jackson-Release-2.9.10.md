Patch version of [2.9](Jackson-Release-2.9), released on May 16th 2019.
Likely the last full 2.9.x release.

Following fixes are included.

### Changes, core

#### [Streaming](../../jackson-core)

#### [Databind](../../jackson-databind)

* [#2334](../../jackson-databind/issues/): Block one more gadget type (CVE-2019-12384)
* [#2341](../../jackson-databind/issues/): Block one more gadget type (CVE-2019-12814)
* [#2374](../../jackson-databind/issues/): `ObjectMapper. getRegisteredModuleIds()` throws NPE if no modules registered

### Changes, dataformats

#### [XML](../../jackson-dataformat-xml)

* [#336](../../jackson-dataformat-xml/issues/336): WRITE_BIGDECIMAL_AS_PLAIN Not Used When Writing Pretty
* [#340](../../jackson-dataformat-xml/issues/340): Incompatible woodstox-core and stax2-api dependencies (upgrade to `woodstox-core` 5.3.0)

