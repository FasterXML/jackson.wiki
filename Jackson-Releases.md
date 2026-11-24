## Public releases

NOTE: branching strategy is explained in [VERSIONING.md](https://github.com/FasterXML/jackson/blob/main/VERSIONING.md).

### Under development

Following versions are under development without official .0 release (but possibly with Release Candidates)

* [3.4](Jackson-Release-3.4): under development (November 2026)
    * Likely to become LTS since 3.1 is the previous one.
* [2.24](Jackson-Release-2.24): starting development (November 2026)
    * Likely to become LTS since 2.21 is the previous one.

### Open branches

Following versions have public releases, and are considered "Open" with possible new patch releases in future.

* [3.3](Jackson-Release-3.3): open branch (3.3.0 was released on November 7, 2026)
    * Latest Release Branch (LRB) for 3.x, not LTS
* [3.1](Jackson-Release-3.1): open branch (3.1.0 was released on February 23, 2026)
    * **Long-Term Support (LTS)** version
    * Open at least until end of February 2028
    * Backports accepted for fixes
* [2.23](Jackson-Release-2.23): open branch (2.23.0 was released on November 7, 2026)
    * Latest Release Branch (LRB) for 2.x, not LTS
* [2.21](Jackson-Release-2.21): open branch (2.21.0 was released on January 18, 2026)
    * **Long-Term Support (LTS)** version
    * Open at least until end of January 2028
    * Backports accepted for CRITICAL fixes
* [2.18](Jackson-Release-2.18): open branch (2.18.0 was released on September 26, 2024)
    * **Long-Term Support (LTS)** version
    * Open until end of December 2026
    * Backports accepted for CRITICAL SECURITY fixes

### Closed branches (EOL)

These are branches for which new patch releases are no longer planned: it is possible that in some rare cases micro-patches of components might get released.

* [3.2](Jackson-Release-3.2): closed in November 2026 with release of 3.3.0
    * 3.2.0 was released in June 2026; last release [3.2.4](Jackson-Release-3.2.4)
* [3.0](Jackson-Release-3.0): closed in February 2026 with release of 3.1.0
    * 3.0.0 was released in October 2025
* [2.22](Jackson-Release-2.22): closed in November 2026 with release of 2.23.0
    * 2.22.0 was released in May 2026; last release [2.22.4](Jackson-Release-2.22.4)
* [2.20](Jackson-Release-2.20): closed in January 2026 with release of 2.21.0
    * 2.20.0 was released in August 2025; last release [2.20.2](Jackson-Release-2.20.2)
* [2.19](Jackson-Release-2.19): closed in October 2025 with release of 2.19.4
    * 2.19.0 was released in April 2025
* [2.17](Jackson-Release-2.17): closed branch (2.17.0 was released in March 2024)
    * Closed in August 2025 with release of 2.20.0
* [2.16](Jackson-Release-2.16)
    * Closed in April 2025 with release of 2.19.0
* [2.15](Jackson-Release-2.15)
    * Closed in September 2024 with release of 2.18.0
* [2.14](Jackson-Release-2.14)
    * Closed in November 2023 with release of 2.16.0
* [2.13](Jackson-Release-2.13)
    * Closed in November 2023 with release of 2.16.0
    * Last branch where JDK 6 is baseline for streaming `jackson-core`
    * Last branch for Android SDK 21+ (SDK 26 minimum for 2.14)
* [2.12](Jackson-Release-2.12) 
    * Closed in 2022/04 when `2.15.0` was released
* [2.11](Jackson-Release-2.11):
    * Closed on 2022/11 when `2.14.0` was released
* [2.10](Jackson-Release-2.10)
    * Closed on 2021-09-30 when `2.13.0` was released
* [2.9](Jackson-Release-2.9)
    * Closed on 2021-01-06 after release of `jackson-databind` micro-patch `2.9.10.8`
* [2.8](Jackson-Release-2.8)
* [2.7](Jackson-Release-2.7)
* [2.6](Jackson-Release-2.6)
* [2.5](Jackson-Release-2.5)
* [2.4](Jackson-Release-2.4)
* [2.3](Jackson-Release-2.3)
* 2.2
* 2.1
* 2.0

### Legacy

Jackson 1.x branches are not supported; source code can be found from:

https://github.com/FasterXML/jackson-1

but there is no currently working mechanism for making new releases (original sources were migrated from Codehaus SVN, build used Ant with Maven task which does not appear to work with Sonatype OSS Nexus any more).

### Support

Support available for Jackson versions is explained on [Version Support](https://github.com/FasterXML/jackson#version-support) section of main README.md: generally:

* "Open" branches (only) are supported by the Community (Jackson Project)
* Commercial support exists for "Closed" branches (non-LTS versions, very old LTS versions)

## General

Jackson follows [Apache versioning](https://apr.apache.org/versioning.html) convention, and is similar to [Semantic Versioning](http://semver.org/) from external user perspective (but does not strictly follow the SemVer specification). The full model is documented in [VERSIONING.md](https://github.com/FasterXML/jackson/blob/main/VERSIONING.md); in brief:

1. Major version upgrades (two so far: 1.x -> 2.x, 2.x -> 3.x) can include all kinds of changes. To make this possible, each major version uses different Java packages and Maven groupIds, so that different major versions can co-exist on the same classpath
2. Minor version upgrades can contain additions, new methods, and may deprecate existing functionality
    * Our goal is to support all existing **public** functionality (public methods, constants) with minor versions
    * We do reserve the right to remove deprecated public methods as long as they have existed in deprecated form for at least two minor versions. We try to minimize such removals, but they are nonetheless made in cases where deprecated methods are problematic for future development (can not be supported, or prevent fixing other issues)
3. Patch releases must be fully replaceable, with no changes to source or binary compatibility

#### 2.20.0 (most) vs 2.20 (jackson-annotations)

Starting with Jackson 2.20, one of components -- `jackson-annotations` -- is versioned with just "major.minor" version, with NO PATCH version (in normal cases).
See [JSTEP-1](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-1) for explanation of this difference.

NOTE: before 2.20, `jackson-annotations` versions did use patch level as well -- but all variations were identical (no changes in patch releases).

### Public vs Internal APIs

Public API in this context means methods and class override mechanism meant for end-users to use.
Generally this means public methods and fields, but does not necessarily include all method overrides: that is, sub-classing implementations allows one to use both public and internal APIs.
Unfortunately it is difficult to give hard and fast rules on this division, as there are currently no mechanisms to indicate which methods fall into which category.

Further, parts of Internal API are designed to be used by third-party Jackson extension components; both ones developed by Jackson core team (but that are not one of 3 core components) and ones developed by others. It would be good to have specific term for such "semi-public API", but as of now there is no official term.

But the important difference regarding compatibility is:

* Only Public API follows Apache/SemVer versioning.

### Internal API versioning

Internal API -- parts that can be used by extensions modules, but usually NOT called by other application code -- will offer reduced guarantees regarding compatibility.
Specifically, the main user-facing guarantee is:

* Extension modules are ONLY guaranteed to work with core components that have same minor version.
    * Jackson team will try to minimize changes that break compatibility, so that it is OFTEN (but not always) possible to use a LATER minor version of core components with an extension module: for example, `Joda` module version 2.3 with `jackson-core` and `jackson-databind` version 2.4.
    * Unfortunately it is not possible to know in advance what the compatibility changes in Internal API are, so it is not possible to define forward-looking rules before actual releases of new minor versions.

So why is there looser definition between Internal than External APIs? Simply because in many cases, extending functionality, and even some of bug fixes require changing of internal call sequences or argument passing. Without allowing for such changes in parts of code that are not end-user facing, we would need to do more frequent full major version upgrades. And since our firm belief is that Major Releases should go with both Maven and Java package name change (to allow for co-existence of different versions) -- belief supported by experience from relatively nice 1.x to 2.x upgrades -- these changes are much more disruptive than minor upgrades.

Having said that, what Jackson team tries to do with regard to Internal APIs is this:

* We will try to maintain Internal API compatibility between ADJACENT Minor Versions, so that extension modules of an earlier minor versions SHOULD be usable with the next minor release of core components.
    * For example, `Guava` extension module version of 2.3 should be usable with `jackson-core` and `jackson-databind` versions of 2.4
    * Note that Jackson core components (annotations, streaming, databind) MUST have same minor version.

So, if you encounter a case where this looser invariant is violated (upgrading of core components to the next minor version breaks extension modules of current minor version), you should report this.
We can not guarantee it can be fixed -- there have been cases where unfortunately it is very difficult to make this happen -- but in most cases it is possible.

### Long-Term Support (LTS) versions

As defined by [JSTEP-13](https://github.com/FasterXML/jackson-future-ideas/wiki/JSTEP-13), Jackson versioning adopted LTS concept similar to how JDK handles versions.
Basically:

* At most one non-LTS version branch (per major version) is kept open: the "Latest Release" branch
    * Since 2.18 was designated LTS, branch 2.19 (non-LTS) was kept open once released, but closed when 2.20.0 (non-LTS) was released; 2.20 branch in turn was closed when 2.21(.0) (LTS) was released
* LTS (or non-LTS) designation is determined at time of initial .0 (like, 2.21.0) release.
* Typically every 3rd minor version is designated as LTS, but this is not a rule; it is based on timing and general contents of releases (more experimental changes ideally going in NON-LTS versions).
* LTS versions are kept open for minimum of 2 years (rounded up to quarter, typically)

## Older releases (from Old Jackson Wiki)

For full listing of all old releases, check out [Old Jackson Wiki](http://wiki.fasterxml.com/JacksonDocumentation). Here are quick links for convenience (note -- for notes on patch versions, go to major version notes, follow links from there)

* 1.x: 
    * [1.9](JacksonRelease1.9)
    * [1.8](JacksonRelease1.8)
    * [1.7](JacksonRelease1.7)
    * [1.6](JacksonRelease1.6)
    * [1.5](JacksonRelease1.5)
    * [1.4](JacksonRelease1.4)
    * [1.3](JacksonRelease1.3)
    * [1.2](JacksonRelease1.2)
    * [1.1](JacksonRelease1.1)
    * [1.0](Jackson-Release-1.0)
