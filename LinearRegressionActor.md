# LinearRegressionActor
The `LinearRegression` is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) which performs prediction on the streaming data, based on the behavior of past observations. 

## Creating a LinearRegressionActor
The creation JSON of the LinearRegression actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `"type": "LinearRegression"`.
The `params` value contains the following fields:

field  | type | required | description
:----- | :---- | :--- | :------------
`features` | Array[JObject] | yes | An array containing the feature names and coefficients of the model. 
`intercept` | Double | yes | The intercept of the linear regression model.

#### Example
```json
{
  "type": "linearregression",
  "params": {
    "features": [
      {"intercept": 3.972},
      {"salary": 0.47353},
      {"tnxcount1month": 1.86766},
      {"age": 4.52352}
    ]
}
```

## Trigger
The `LinearRegressionActor` accepts JSON objects that contain the fields that were defined in the constructor. 
An example of a JSON object that comes in is as follows:

```json
{
  "salary": 3000,
  "tnxcount1month": 25,
  "age": 30
}
```

Based on this input object, the LinearRegressionActor would calculate the following:
The score that is calculated is .

## Emit
The `LinearRegressionActor` emits the predicted score. It looks like the following:

```json
{
   "score": 1.49376
}
```

## State
The `LinearRegressionActor` does not keep any state.

field |type| description
:--- | :--- | :---
`score` | Double | the prediction score of the streaming data


## Collect
The `LinearRegressionActor` does not collect state from other actors.
