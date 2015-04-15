# MLActor
The `MLActor` is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) which perfoms prediction on the streaming data, based on the behavior of past observations. 

## Creating a MLActor
The creation JSON of the MLActor actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "ML"`.
The `params` value contains the following fields:

field  | type | required | description
:----- | :---- | :--- | :------------
`model ` | Vector[Double] | yes | 
`` | Double  | yes | 
`` | Double | yes | 

The `` field in the constructor defines the behavior of the `MLActor`.

#### Example
```json
{
  "type": "ML",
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


## Trigger
The `MLActor` accepts any JSON as trigger. 

## Emit
The `MLActor` emits nothing. Only the state provides information..

## State
The `MLActor` keeps the prediction score as state.

field |type| description
:--- | :--- | :---
`amount` | Double | the amount 


## Collect
The `MLActor` does not collect state from other actors.
