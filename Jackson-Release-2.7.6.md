Patch version of [2.7](Jackson Release 2.7), not yet released as of 22-Jun-2016

Following fixes will be included.

### Changes, core

#### [Databind](../../jackson-databind/)

* [#1215](../../jackson-databind/issues/1215): Problem with type specialization for Maps with `@JsonDeserialize(as=subtype)`
* [#1277](../../jackson-databind/issues/1277): Inefficient resolution of parametrized types
* [#1279](../../jackson-databind/issues/1279): Ensure DOM parsing defaults to not expanding external entities

### Changes, other modules

#### [Base](../../jackson-modules-base)

* [#7](../../jackson-modules-base/issues/7): (afterburner) Afterburner excludes serialization of some `null`-valued Object properties
* [#12](../../jackson-modules-base/issues/12): (mrbean) Problem deserializing Long into Calendar with mrBean
* [#13](../../jackson-modules-base/issues/13): (paranamer) Make `ParanamerAnnotationIntrospector` serializable
