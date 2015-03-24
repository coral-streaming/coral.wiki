# $name
The `$name` ... is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that ...

## Creating a $name
The creation JSON of the `$name` actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `type: "$type"`.
The `params` value is a JSON:

field  | type | required | description
:----- | :---- | :--- | :------------
`$name` | integer/float/string, |yes or no| 

#### Example
```json
{
  "type": "$type",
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
The `$name` only does useful work if the trigger is connected.
The actor ...

## Emit
The `$name` emits ...

## State
The `$name` keeps the following as state:

field |type| description
:--- | :--- | :---
`something` | integer/float/string | some description
`avg` | float | the average value

The state is updated every time a value for the specified field is encountered in the trigger ...

## Collect
The `$name` collects ...

## Timer
The `$name` 