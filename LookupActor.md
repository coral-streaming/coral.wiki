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
The `function` of the `LookupActor` determines what is emitted.

##### enrich
The function `enrich` always emits the originig JSON. If lookup values are found these are added to the original JSON.

function | action
:------- | :-----
filter   | If a lookup value was found the emit the (unenriched) original JSON. Otherwise, nothing is emitted.
check    | If a lookup value was found the emit the lookup value only. Otherwise, nothing is emitted.

## State
The `LookupActor`does not keep a state.

## Collect
The `LookupActor` does not collect from other actors.

## Timer
The `LookupActor` does not provide timer actions.