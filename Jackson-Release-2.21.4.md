Patch version of [2.21](Jackson-Release-2.21), released on May 28, 2026.

Following fixes are included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

* [#1611](../../jackson-core/pull/1611): Apply number-length validator on streaming integer path of async parser

#### [Databind](../../jackson-databind)

* [#5931](../../jackson-databind/pull/5931): Fix `AtomicLongDeserializer` value truncation on coerced values
* [#5950](../../jackson-databind/pull/5950): Improve `UUIDDeserializer` error handling
* [#5951](../../jackson-databind/pull/5951): Improve `InetSocketAddress` deserialization [CVE-2026-54514]
* [#5967](../../jackson-databind/pull/5967): Renamed `@JsonIgnore`d setters can deserialize via private fields [CVE-2026-54516]
* [#5969](../../jackson-databind/pull/5969): `@JsonView` by-passed for some "setterless" creator properties [CVE-2026-54517]
* [#5971](../../jackson-databind/pull/5971): `@JsonView` by-passed for unwrapped creator parameters [CVE-2026-54518]
* [#5974](../../jackson-databind/pull/5974): `@JsonIgnore` on Record property ignored with `PropertyNamingStrategy` [CVE-2026-59888]
* [#5981](../../jackson-databind/issues/5981): `BasicPolymorphicTypeValidator` setting `allowIfSubTypeIsArray()` should validate element type [CVE-2026-54513]
* [#5988](../../jackson-databind/pull/5988): `PolymorphicTypeValidator` needs to validate generic type parameters too [CVE-2026-54512]
* [#5993](../../jackson-databind/issues/5993): `UPPER_SNAKE_CASE` / `LOWER_CASE` `NamingStrategyImpls` fold case using JVM default locale (Turkish-I bug)

### Changes, data formats

#### Avro

* [#693](../../jackson-dataformats-binary/issues/693): Incomplete number length validation in Avro decoder (for `BigDecimal`)

#### CBOR

* [#691](../../jackson-dataformats-binary/pull/691): Add parameterized tests covering all ASCII-optimization exit paths in CBORParser

#### Ion

* [#696](../../jackson-dataformats-binary/issues/696): Incomplete number length validation in Ion decoder (for `BigDecimal` and/or `BigInteger`)

#### TOML

* [#679](../../jackson-dataformats-text/pull/679): Validate integer length for hex/octal/binary radix literals

#### [XML](../../jackson-dataformat-xml)

* [#863](../../jackson-dataformat-xml/pull/863): Fix to support Woodstox 7.2.0 (but no dep version bump)
