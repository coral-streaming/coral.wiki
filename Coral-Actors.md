# Coral Actors
The following Coral Actors for stream transformations are defined:
* GroupByActor
* HttpClientActor
* HttpServerActor
* LookupActor
* [StatsActor](https://github.com/coral-streaming/coral/wiki/StatsActor)
* ThresholdActor
* ZscoreActor

## Creating a Coral Actor
The JSON to create a Coral Actor contains the following fields:

field     | type     | description
:-------- | :------- | :------------
`type`    | required | value="stats"
`params`  | required | _depends on the actor_
`timeout` | optional | _timeout JSON_
`group`   | optional | _group by JSON_

The _timeout JSON_ is defined as follows:

field | type | description
:---- | :--- | :---------
`mode`     | required | "continue" for continuing timer events; "exit" for act-once timer behavior
`duration` | required | the duration of the timer in seconds

The _group by JSON_ is defined with a single field:

field | type | description
:---- | :--- | :---------
`by` | required | the value is the name of a field in the stream JSON

### Example
Create the statistics actor with a timer action every 60 seconds.
Group the statistics by the value of the trigger-field `tag`.
```JSON
{ "type":"stats",
  "timeout": { "duration":60, "mode":"continue" },
  "params": { "field": "amount" },
  "group": { "by": "tag" }
}
```

## Trigger
#### Example
```json
{ "input":
  { "trigger":
    { "in":
      { "type": "actor",
        "source": 1
      }
    }
  }
}
```