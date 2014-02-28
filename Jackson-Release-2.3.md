## General

Version 2.3 was released in November, 2013. It is a "minor" release following 2.2, meaning that it adds new functionality but be backwards compatible with earlier 2.x releases.

Regarding compatibility: while initial decision had been made to require JDK 1.6 as the baseline, team decided to make an exception for version `2.3.2`, so that old Android versions could use it -- basically this means that some changes were reverted for just that version. 2.4 will not have such work-arounds.

Another packaging change was to reduce amount of debug information for core (streaming, annotations, databind) packages. While this did result in significant reduction in jar sizes (20-25% smaller), it did lead to problems with developers: 2.4 will revert to full debug information for the default jars, and we will try to figure out a way to offer alternative 'minimal' packages with no debug information.

## Major functional changes

### Core: annotations

* [#13](https://github.com/FasterXML/jackson-annotations/issues/13): Add `@JsonPropertyDescription` (mostly to support descriptions in JSON Schema)

### Core: streaming

* [#8](https://github.com/FasterXML/jackson-core/issues/8) Add methods in `JsonParser`/`JsonGenerator` for reading/writing "native" Object Ids (initially, to support YAML anchors, aliases)
* [#47](https://github.com/FasterXML/jackson-core/issues/47): Support YAML-style comments with `JsonParser.Feature.ALLOW_YAML_COMMENTS`
* [#60](https://github.com/FasterXML/jackson-core/issues/60): Add feature `JsonParser.Feature.STRICT_DUPLICATE_DETECTION` to allow strict verification of uniqueness of property names during streaming parsing.
* [#91](https://github.com/FasterXML/jackson-core/issues/91): Add methods in `JsonParser`/`JsonGenerator` for reading/writing "native" Type Ids (initially, to support YAML "tags") 

### Core: databind

## Change list

(TO BE COMPLETED FROM INDIVIDUAL RELEASE NOTES)

