CSV serializer and deserializer
===============================

The CsvSerializer uses PHP built-in function to serialize or deserialize objects and arrays to/from CSV file format.

## Media types

* `text/csv`
* `application/csv`

## Media type parameters

* `collection` 
  If not empty, indicates the data is a collection of elements or objects.
  See section [#Object and collection deserialization](Object and collection deserialization)
* `enclosure` (string) Characters tu use to encluse field values if needed
  Default: '"'
* `eol` (string) End of line character
  Default: \n (LF)
* `heading`
  Indicates if first colum and/or row represents the object property names or collection keys.
  Possible values:
  * `auto` Auto-dected headings depending on data profile
  * `none`
  * `row`
  * `column`
  * `both`
* `preprocess-depth` (int) Collection data pre-serialisation transformation depth limit
* `separator` (string) Field separator

## Object and collection deserialization

Since the CSV content represents a 2D table, you need to specify several parameter value
to deserialize content to the expected data structure format.

The following CSV data represents a collection of objects
with 3 properties: "id", "name", and "gender".
```csv
id,name,gender
1,Neo,Male
2,Trinity,Female
3,Morpheus,Male
```

The first line represents the object property name.
Other lines represents the objects.

To deserialize this content to a list of hash map, you need to specify the following media type to the `unserialize*` function:

  text/csv;heading=column;collection=1



