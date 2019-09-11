Version 2.11 is not yet being developed, as of September 2019, but this page collects ideas of things left over from 2.10 that could use work.

## Improve handling of `java.util.UUID`, binary types

Need to properly serialize/deserialize `UUID`s in Avro was determined late, but will also affect Protobuf.
Beyond more compact binary representation, generating usable schema, it would be nice to also allow Shape
overrides in case textual representation is needed.


