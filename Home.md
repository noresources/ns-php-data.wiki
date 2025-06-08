# ns-php-data

Data serialization library

## Features

Serialize/Unserialize content to/from
* Ascii art
* [CSV](CSV)
* [INI](INI dialects)
* [JSON](JSON)
* [Lua](Lua)
* Plain text
* URL-encoded [application/x-www-form-urlencoded](https://datatracker.ietf.org/doc/html/rfc3986)
* XML ([ApplePropertyList](Apple property list))
* [YAML(YAML)]

## Installation

```bash
composer require noresources/ns-php-data
```

## Basic usage

```
use NoreSources\Data\Serialization\SerializationManager;

$serializer = SerializationManager::getInstance();
$data = $serializer->unserializeFromFile ('foo.json');
$serializer->serializeToFile ('bar.yaml');
```
