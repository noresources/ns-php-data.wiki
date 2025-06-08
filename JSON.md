JSON serializer and deserializer
===============================

The JsonSerializer uses PHP json extension functions to serialize or deserialize data to/from JSON format.

## Prerequisites

The json PHP extension is required to use this serializer.
It is generally embedded in PHP distribution on most systems.

## Media types

* `application/json`
* Any media type with a `+json` subtype syntax suffix

## Media type parameters

* `preprocess-depth` (int) Collection data pre-serialisation transformation depth limit
* `style` Data presentation style
  Possible values:
  * `pretty`


