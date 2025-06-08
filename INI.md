INI serializer and deserializer
===============================

The IniSerializer serialize and deserialize data in various INI variants.

Since the INI format has no formal syntax, the parser options 
depends on the media type and parameters.

## Media types

* `application/x-wine-extension-ini` Microsoft Windows INI files
* `text/x-ini`, generic ini file
* `text/x-systemd-unit`, Linux systemd unit files (services, timers etc.)
* `text/x-dbus-service`, Linux D-BUS files

## Media type parameters

Default values may depends on media type.

* `indent` Indent key and values in sections
* `duplicated-key` Indicates how to treat duplicated keys (when unserializing)
  Possible values
  * `concatenate` Concatenate values
  * `list` Translate to an array of values
  * `override` Keep only the last value
* `list` Indicates how to treat list values when serializing.
  Possible values
  * `concatenate`
  * `duplicate-key`
* `list-separator` Character to use as list element delimiter.
* `preprocess-depth` (int) Collection data pre-serialisation transformation depth limit
* `section-glue' Character to use got implode data key tree when input data depth is greater than one.
