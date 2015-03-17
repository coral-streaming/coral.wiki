# StatsActor
The StatsActor (statistics actor) is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that gathers a single real valued measurement from a stream of events. It saves a number of statistics as state.

## Creating a StatsActor
The creation JSON of the stats actor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `type: "stats"`.
The `params` value is a JSON with a single field:

field  | type     | description
------ | -------- | -------------
field  | required | the name of the field in the trigger-JSON to monitor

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
This will create a statistics component monitoring the field _amount_. Each different value for the field _tag_ will have a separate state.

