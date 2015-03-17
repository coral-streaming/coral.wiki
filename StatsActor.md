# StatsActor
The StatsActor (statistics actor) gathers a single real valued measurement from a stream of events. It saves a number of statistics as state.

## Creating a StatsActor
The following JSON fields can be used to create the StatsActor:

field  | type     | description
------ | -------- | -------------
type   | required | value="stats"
params | required | _parameter JSON_
group  | optional | _group by JSON_


### Example

    { "type": "stats",
      "params": { "field": "amount" },
      "group": { "by": "tag" }
    }
This will create a statistics component monitoring the field _amount_. Each different value for the field _tag_ will have a separate state.