## General

Jackson follows [Apache versioning](https://apr.apache.org/versioning.html) convention, which means that

1. Major version upgrades (only one so far, 1.x -> 2.x) can include all kinds of changes. However, we do this so that:
    * Neither Java nor Maven package names are reused (that is, we use different packages): this allows different major versions to co-exist
2. Minor version upgrades can contain additions, new methods, and may deprecate existing functionality
    * Our goal is to support all existing **public** functionality (public methods, constants) with minor versions
    * We do reserve the right to remove deprecated public methods as long as they have existed in deprecated form for at least two minor versions. We try to minimize such removals, but they are nonetheless made in cases where deprecated methods are problematic for future development (can not be supported, or prevent fixing other issues)
3. Patch releases need to fully replaceable and have no changes to source or binary compatibility

## Jackson 2.x releases

## Older releases

For full listing of all old releases, check out [Old Jackson Wiki](http://wiki.fasterxml.com/JacksonDocumentation). Here are quick links for convenience:

* 2.x:
    * [2.0](http://wiki.fasterxml.com/JacksonRelease20Features), [2.1](http://wiki.fasterxml.com/JacksonRelease21), [2.2](http://wiki.fasterxml.com/JacksonRelease22)


