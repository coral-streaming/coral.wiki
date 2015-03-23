# <ActorName>
The `<name>` (...) is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that ...

## Creating a ...
The creation JSON of the ... actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `type: "<type>"`.
The `params` value is a JSON with a single field:

field  | type | required | description
:----- | :---- | :--- | :------------
`<name>` | int, string, |yes or no| 

#### Example
```json
{
  "type": "stats",
  "params": {
    "field": "amount"
  },
  "group": {
    "by": "tag"
  }
}
```
...

## Trigger
The `StatsActor` only does useful work if the trigger is connected.
The actor gathers values supplied by the field specified in the parameters.

## Emit
The `StatsActor` emits nothing. Only the state provides information.

## State
The `<name>` keeps the following as state:

field |type| description
:--- | :--- | :---
`count` | integer | number of values processed
`avg` | float | the average value

The state is updated every time a value for the specified field is encountered in the trigger.
Note that when no events have occurred the count is zero, and other fields are undefined. This is represented as `null` in the JSON representation of the state.

## Collect
The `StatsActor` does not collect state from other actors.