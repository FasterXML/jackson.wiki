Patch version of [3.0](Jackson-Release-3.0), under development as of Nov, 2025.

Following fixes will be included in this patch release.

## Changes, core

### [Streaming](../../jackson-core)

None

### [Databind](../../jackson-databind)

None

## Changes, data formats

### CSV

* [#10](../../jackson-dataformats-text/issues/10): Missing `null` writes when writing `Object[]` values

### YAML

* [#154](../../jackson-dataformats-text/issues/154): YAML file with no content throws `MismatchedInputException` when binding to Object type (POJO etc)

## Changes, data types