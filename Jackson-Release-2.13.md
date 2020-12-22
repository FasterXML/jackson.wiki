Version 2.13 of Jackson will be the next 2.x minor version being developed.
Development has not yet started as of December 2020.

This wiki page gives a list of links to all changes (with brief descriptions) that will be included.

## Status

Being planned; development not yet started (no separate branch for all components yet)

## Major focus areas planned

### Java 8 baseline

One proposed change is to increase JDK baseline to Java 8 for `jackson-databind` and other components that so far
(up until 2.12) have only required Java 7 (but not including 2 that only require Java 7 -- `jackson-annotations` and `jackson-core`).
Benefits include:

1. Ability to embed one or both of "Java 8 datatypes" (`Optional` and related) and "Java 8 parameter names" (auto-discovery of constructor parameters)
2. Convergence with 3.0 plans: can add configuration methods that take closures (modifications of "Config Overrides" and "Coercion Configs" in particular)
3. Ability to use Java 8 functional aspects in API in general for both 2.x and 3.0

### (Finally) Rewrite Creator Detection wrt Property Discovery

A class of impossible-to-fix problems related to Creator methods (constructors, factory methods)




