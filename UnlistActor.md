# UnlistActor
The `UnlistActor` is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that has as input a list (JArray) of JSON objects and emits these objects separately in order without delay.

## Creating a UnlistActor
The creation JSON of the UnlistActor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "unlist"`.
The `params` value is a JSON with a single field:

field  | type | required | description
:----- | :---- | :--- | :------------
`field` | string | yes| The name of the array field in the JSON trigger object to unlist.

#### Example
```json
{
  "type": "unlist",
  "params": {
    "field": "data"
  }
}
```

This will create an `UnlistActor` monitoring the field _data_. Each JSON object in the field data will be emitted separately every time the _UnlistActor_ is triggered.

## Trigger
The `UnlistActor` is triggered by an object that contains an array, as follows:

```json
{ 
   "data": [
      { "name1": "object1" },
      { "name2": "object2" },
      { "name3": "object3" },
      { "name4": "object4" }
   ] 
}
```
## Emit
The `UnlistActor` emits all objects that are in the array separately, so in the example above it first emits

```json
{ "name": "object1" }
```

then 

```json
{ "name": "object2" }
```
 then

```json
{ "name": "object3" }
```

and then 

```json
{ "name": "object4" }
```

without delay between emits.

## State
The `UnlistActor` does not maintain any state.

## Collect
The `StatsActor` does not collect state from other actors.