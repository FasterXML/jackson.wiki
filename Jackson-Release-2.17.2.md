Patch version of [2.17](Jackson-Release-2.17), is the next patch to be released from 2.17 branch.

Following fixes will be included in this patch release.

### Changes, core

#### [Streaming](../../jackson-core)

-

#### [Databind](../../jackson-databind)

* [#4561](../../jackson-databind/issues/4561): Issues using `jackson-databind` 2.17.1 with Reactor (wrt `DeserializerCache` and `ReentrantLock`)
* [#4575](../../jackson-databind/issues/4575): StdDelegatingSerializer does not consider a Converter that may return null for a non-null input

### Changes, data formats

#### [Ion](../../jackson-dataformats-binary)

* [#497](../../jackson-dataformats-binary/issues/497): Failed copy(): `IonValueMapper` does not override copy()
* [#501](../../jackson-dataformats-binary/issues/501): Upgrade `ion-java` dependency to 1.11.8
