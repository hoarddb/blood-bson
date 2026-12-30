# blood-bson

A BSON codec for [Blood](https://github.com/anomalyco/blood), for drivers
and tools that speak BSON on the wire. Zero dependencies beyond `std`.

## Add it to a project

```sh
blood pkg add github:hoarddb/blood-bson@v0.1.0
```

## Use it

Build a document field by field, then render it:

```blood
let doc: bson.Doc = bson.Doc.new()
doc.field_string("name", "ada")
doc.field_i64("age", 36)
doc.field_bool("admin", true)
let bytes: Vec<u8> = doc.finish()
```

Read fields back by name. Unknown fields are skipped by type, and malformed
input reads as `.None`, never a trap:

```blood
let name: Option<str> = bson.get_string(bytes.view_of(), "name")
let age: Option<i64> = bson.get_i64(bytes.view_of(), "age")   // int32 and double widen too
```

A typed scalar for a keyed field (type byte + value bytes) is one call:
`bson.value_string("x")`, `bson.value_i64(36)`, `bson.value_oid(id)`, and so
on for every covered type.

## Covered types

double, string, embedded document, array, binary, ObjectId, bool, datetime,
null, timestamp, int32, int64, and Decimal128 (as its raw 16 bytes —
`field_decimal128`/`get_decimal128`). Regex, JavaScript and code-with-scope
values are skipped correctly when decoding but are not built by this codec.

`bson.doc_text(bytes)` renders a document as one line for logs and smoke
programs.

## Licence

Apache-2.0. See `LICENSE`. This is an independent implementation of the
public BSON format; it is not affiliated with or endorsed by MongoDB, Inc.
