# LookupActor
The `LookupActor` is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that can enrich data via the lookup table provided in its constructor.

## Creating a LookupActor
The creation JSON of the LookupActor actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "lookup"`.
The `params` value contains the following fields:

field  | type | required | description
:----- | :---- | :--- | :------------
`key` | string |yes| name of the key field
`lookup` | JSON object | yes | the lookup table
`function` | string | yes | "enrich", "filter" or "check"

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

This `LookUpActor` will now wait for any incoming trigger messages and will look at the "city" field. 
It will merge the "country" and "population" fields into the output message since "function" is set to "enrich":

```json
{
  "city": "amsterdam",
  "otherdata": "irrelevant",
  "somevalue": 10
}
```

enrich: 

```json
{
   "city": "amsterdam",
   "otherdata": "irrelevant",
   "somevalue": 10,
   "country": "netherlands",
   "population": 800000
}
```

filter:

```json
{
  "city": "amsterdam",
  "otherdata": "irrelevant",
  "somevalue": 10
}
```

check:
```json
{
   "country": "netherlands",
   "population": 800000
}
```

## Trigger
The `LookupActor` accepts any JSON as trigger. If a key-field is encountered the fields corresponding to the value in that field will be used to look up additional data (from the lookup table).

## Emit
The `function` of the `LookupActor` determines what is emitted.

##### enrich
The function `enrich` always emits the originig JSON. If lookup values are found these are added to the original JSON.

##### filter
The function `filter` emits the unenriched, original JSON when it is found in the lookup table. If it is not found, nothing is emitted.

##### check
The function `check` emits the lookup value when it is found, otherwise, nothing is emitted.

## State
The `LookupActor`does not keep state.

## Collect
The `LookupActor` does not collect any data from other actors.

## Timer
The `LookupActor` does not provide timer actions.