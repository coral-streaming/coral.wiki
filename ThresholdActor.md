# ThresholdActor
The `ThresholdActor` (threshold actor) is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that emits the received JSON when for the specified field the associated value is at least the specified threshold.

## Creating a ThresholdActor
The creation JSON of the threshold actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `type: "threshold"`.
The `params` value is a JSON with two fields:

field  | type |    | description
:----- | :---- | :--- | :------------
`key` | string | required | the name of the threshold field in the trigger-JSON
`threshold` | number | required | the value in the trigger-JSON for the threshold field should be at least this value to emit

#### Example
```json
{
  "type": "threshold",
  "params": {
    "key": "amount",
    "threshold": 100
  }
}
```
This will create a threshold actor for the field _amount_ with threshold _100_.

## Trigger
The `ThresholdActor` only does useful work if the trigger is connected.
The actor gathers values supplied by the field specified in the parameters.

## Emit
The `ThresholdActor` emits the received JSON with the addition of the _thresholdReached_ field with as value the specified field when the value is at least the threshold. Otherwise, nothing is emitted.

## State
The `ThresholdActor` doesn't keep state.

## Collect
The `ThresholdActor` doesn't collect.