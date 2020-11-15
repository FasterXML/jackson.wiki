## Acknowledgments for Jackson 2.12 release

This page outlines some of contributors that contributed to [Jackson 2.12](Jackson-Release-2.12): it is not an exhaustive list but summarizes some of larger features. List is no almost certainly incomplete (apologies to anyone whose contribution is accidentally left out) as well as subjective -- no feature is insignificant, and omission from here (intentional or accidental) is not meant as value judgment.

###  Module maintainers

Special thank you notes to following module maintainers (existing and new) for their contributions (in alphabetic module order):

* Java 8 date/time: [Michael O'Keeffe](https://github.com/kupci) (kupci@github) has helped unify Date/Time handling significantly for 2.12
* Kotlin: [Drew Stephens](https://github.com/dinomite) (@dinomite) and [Vyacheslav Artemyev](https://github.com/viartemev) (@viartemev) have further improved Kotlin module to use new extension points introduced by core databind module
* Scala: [PJ Fanning](https://github.com/pjfanning) (@pjfanning) has fixed many long-standing issues with Scala module and handled release responsibilities for the module

### Module metadata improvements

Jackson 2.12 significantly improves metadata included with modules, to support more advanced dependency management. Special thank you to following contributors:

* [Jendrik Johannes](https://github.com/jjohannes) (@jjohannes): contributed Gradle Module Metadata improvements (like [databind#2726](https://github.com/FasterXML/jackson-databind/issues/2726)
    * Can significantly improve dependency version handling with Gradle 6, see [this blog post](https://blog.gradle.org/alignment-with-gradle-module-metadata)
* [Marc Magon](https://github.com/GedMarc) (@GedMarc): contributed further improvements to Java Module System (JPMS) metadata (`module-info.class`) regarding dependencies to JavaEE dependencies (JAXB, JAX-WS)



