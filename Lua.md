Lua serializer and deserializer
===============================

The LuaSerializer can serialize PHP data to a Lua table or literal value.

## Media types

There is no official media type for lua. However
  `text/x-lua`
is the most common value reported by media type detection tools.

## Media type parameters

* `mode`
  Possible values:
  * `raw`
  * `module` Add the `return` keyword at the beginning of content.
* `preprocess-depth` (int) Collection data pre-serialisation transformation depth limit


