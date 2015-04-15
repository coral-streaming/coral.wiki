# LinearRegressionActor
The `LinearRegression` is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) which performs prediction on the streaming data, based on the behavior of past observations. 

## Creating a LinearRegressionActor
The creation JSON of the LinearRegression actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "LinearRegression"`.
The `params` value contains the following fields:

field  | type | required | description
:----- | :---- | :--- | :------------
`feature` | List[Double] | yes | 
`` |   | yes | 
`` | Double | yes | 

The `` field in the constructor defines the behavior of the `LinearRegressionActor`.

#### Example
```json
{
  "type": "LinearRegression",
  "params": {
    "salary": 1000,
    "transactions in 1-month": 200
    "age": 23
    }
} 
```


## Trigger
The `LinearRegressionActor` accepts any JSON as trigger. 

## Emit
The `LinearRegressionActor` emits nothing. Only the state provides information..

## State
The `LinearRegressionActor` keeps the prediction score as state.

field |type| description
:--- | :--- | :---
`score` | Double | the prediction score of the streaming data


## Collect
The `LinearRegressionActor` does not collect state from other actors.
