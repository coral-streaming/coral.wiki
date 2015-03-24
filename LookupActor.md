# LookupActor
The `LookupActor` is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that can enrich data via the lookup table provided in it's creation.

## Creating a LookupActor
The creation JSON of the LookupActor actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "lookup"`.
The `params` value is a JSON:

field  | type | required | description
:----- | :---- | :--- | :------------
`key` | string |yes| name of the key field
`lookup` | map | yes | the lookup table
`function` | string | yes | enrich/filter/check

#### Example
```json
{
  "type": "lookup",
  "params": {
    "key": "city",
    "lookup": {
      "amsterdam": { "country": "netherlands", "population": 800000 },
      "vancouver": { "country": "canada", "population": 600000 }
    },
    "function": "enrich"
  }
}
```
...

## Trigger
The `LookupActor` accepts any JSON as trigger. If a key-field is encountered the fields corresponding to the value in that field will be used to lookup additional data (from the lookup table).

## Emit
The `function` of the `LookupActor` determines what is emitted...

## State
The `LookupActor` keeps the following as state:

field |type| description
:--- | :--- | :---
`something` | integer/float/string | some description
`avg` | float | the average value

The state is updated every time a value for the specified field is encountered in the trigger ...

## Collect
The `LookupActor` collects ...

## Timer
The `LookupActor`