Possible patch version of [2.13](Jackson-Release-2.13), not yet released.

Following fixes would be included in this patch release.

### Changes, core

#### [Databind](../../jackson-databind)

* [#3590](../../jackson-databind/issues/3590): Add check in primitive value deserializers to avoid deep wrapper array nesting wrt `UNWRAP_SINGLE_VALUE_ARRAYS` [CVE-2022-42003]

### Changes, data formats

#### XML

* Upgrade Woodstox to 6.4.0 for a fix to [CVE-2022-40152]

### Changes, other

#### [Jackson-jr](../../jackson-jr)

* [#98](../../jackson-jr/issues/98): `module-info.java` of `jr-stree` refers to module `com.fasterxml.jackson.jr.ob.api`, which is not defined
