# CassandraActor
The `CassandraActor` is a [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors) that enables communication with a Cassandra database. The actor receives queries in the trigger field, and emits data through its emit function. All valid CQL queries can be executed, including creating keyspaces and inserting, deleting and updating values.

## Creating a CassandraActor
The creation JSON of the CassandraActor (see [Coral Actor](https://github.com/coral-streaming/coral/wiki/Coral-Actors)) has `type: cassandra"`.
The `params` value is a JSON with a single field:

field  | type |    | description
:----- | :---- | :--- | :------------
`seeds` | List[String] | required | A JSON list of the IP addresses of seed nodes
`keyspace` | String | required | The name of the keyspace to connect to initially

#### Creation example
```json
{
  "type": "cassandra",
  "seeds": ["10.0.0.1", "10.0.0.2"],
  "keyspace": "keyspacename"
}
```
This will create a CassandraActor connecting to any of the nodes 10.0.0.1 or 10.0.0.2 to keyspace "keyspacename".

## Trigger
The `CassandraActor` only executes CQL statements on request through the shunt procedure (a single trigger-emit redirected to a requesting actor).

## Emit
The `CassandraActor` emits a JSON object which format depends on the type of query and the result of the query.
When the query is 

## State
The `CassandraActor` returns its state as follows:

field |type| description
:--- | :--- | :---
`connected` | boolean | Whether there is still an active connection to the Cassandra database at the time of collecting the state.
`keyspace` | String | The name of the keyspace the actor is currently connected to.
`schema` | Array | A JSON representation of the schema of the keyspace currently connected to.

An example of a schema is as follows:
```json
{
  "connected": true,
  "keyspace": "keyspacename",
  "schema": [{
     "table1": [
       { "column1": "text" },
       { "column2": "int" },
       { "column3": "float" }], 
     { "table2": [
       { "col1": "float" },
       { "col2": "int" }]
  }]
}
```
