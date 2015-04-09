# Contents
1. [Home][home]
2. [Overview][overview]
  * [Why Coral?][whycoral]
  * [Coral Streaming Analytics][coralstreaming]
  * [Architecture][architecture]
3. [Actors][actors]
  * [CassandraActor][cassandraactor]
  * [GeneratorActor][generatoractor]
  * [GroupByActor][groupbyactor]
  * [HttpClientActor][httpclientactor]
  * [LookupActor][lookupactor]
  * [SampleActor][sampleactor]
  * [StatsActor][statsactor]
  * [ThresholdActor][thresholdactor]
  * [UnlistActor][unlistactor]
  * [WindowActor][windowactor]
  * [ZscoreActor][zscoreactor]
4. [Getting Started][gettingstarted]
  * [Downloading the Coral platform][downloading]
  * [Compiling the Coral platform][compiling]
  * [Starting the Coral platform][starting]
  * [Running examples][running]

[home]: https://github.com/coral-streaming/coral/wiki
[introduction]: https://github.com/coral-streaming/coral/wiki/Introduction
[overview]: https://github.com/coral-streaming/coral/wiki/Overview
[whycoral]: https://github.com/coral-streaming/coral/wiki#why-coral
[coralstreaming]: https://github.com/coral-streaming/coral/wiki#coral-streaming-analytics
[architecture]: https://github.com/coral-streaming/coral/wiki#architecture
[actors]: https://github.com/coral-streaming/coral/wiki/Actors
[cassandraactor]: https://github.com/coral-streaming/coral/wiki/CassandraActor
[generatoractor]: https://github.com/coral-streaming/coral/wiki/GeneratorActor
[groupbyactor]: https://github.com/coral-streaming/coral/wiki/GroupByActor
[httpclientactor]: https://github.com/coral-streaming/coral/wiki/HttpClientActor
[lookupactor]: https://github.com/coral-streaming/coral/wiki/LookupActor
[sampleactor]: https://github.com/coral-streaming/coral/wiki/SampleActor
[statsactor]: https://github.com/coral-streaming/coral/wiki/StatsActor
[thresholdactor]: https://github.com/coral-streaming/coral/wiki/ThresholdActor
[unlistactor]: https://github.com/coral-streaming/coral/wiki/UnlistActor
[windowactor]: https://github.com/coral-streaming/coral/wiki/WindowActor
[zscoreactor]: https://github.com/coral-streaming/coral/wiki/ZscoreActor
[gettingstarted]: https://github.com/coral-streaming/coral/wiki/GettingStarted
[downloading]: https://github.com/coral-streaming/coral/wiki/GettingStarted#Downloading
[compiling]: https://github.com/coral-streaming/coral/wiki/GettingStarted#Compiling
[starting]: https://github.com/coral-streaming/coral/wiki/GettingStarted#Starting
[running]: https://github.com/coral-streaming/coral/wiki/GettingStarted#Running

# Overview
Coral is a real-time analytics and data science platform. It transforms streaming events and extract patterns from data via RESTful APIs. Built on Spray, Akka and Spark. It can be used to collect and process events in realtime to provide key insights and enable systems to act in milliseconds. Coral provides a way to define event-driven dataflows by means of RESTful webapi calls. A library of ready-made processing elements (aka coral actors) is available for basic functions such as filtering, expressions, database accesses, and statistical operators. Event processing can be defined as a set of run-time coral actors. Coral scales to millions of events per second with high availability.

# Why Coral

Use just a single API to let you ingest data from multiple data sources. Leverage millions of events created daily across numerous data sources, both internally and (if required) externally. Fast, secure and robust. Over the past years batch-oriented data platforms like Hadoop have been used successfully for user behavior analytics. More recently, we have newer set of use cases that demand near real-time (within seconds) collection and processing of vast amount of events in order to derive actionable insights and generate signals for immediate actions. Example of use cases include:

* Marketing and advertising
* Fraud and bot detection
* Infrastructure monitoring
* Personalization

The coral platform is aiming to fulfil the following goals:

* Scalability - Scale to millions of events per second
* Latency - milli-seconds event processing engine
* Availability - No cluster downtime during software upgrade, stream processing rules and topology changes
* Flexibility - Easy to define and modify event dataflows and multi-tenancy support
* Productivity - Support for Complex event processing (CEP) and 
* Connectivity - Support for Cassandra, Elastic Search, Kafka and Spark 
* Cloud Deployable - Can distribute node across data centers on standard cloud infrastructure

Given our unique set of requirements we decided to develop our own distributed CEP framework. Coral CEP framework provides a Scala based CEP framework and tooling to build, deploy and management CEP applications in a cloud environment. 

# Coral Streaming Analytics

Coral's real time analytics data pipeline consists of loosely coupled [actors](https://github.com/coral-streaming/coral/wiki/Coral-Actors). An actor is a share-nothing processing element which receive and emits messages via messages mailboxes. Data is transfered between actors has binary json, and each actor interpret the relevant part of the message according to its given configuration.Each actor is functionally separate from its neighboring actors. Events are transported asynchronously across a pipeline of loosely coupled actors. This provides a better scaling model with higher reliability and scalability. The topology can be changed without restarting the cluster.


# Architecture

Here are some of the processing we perform in our real-time analytics pipeline:

* Enrichment - Decorate events with additional attributes. For example, we can add Geo location information to user interaction events based on the IP address range
* Filtering and Mutation - Filter out irrelevant attributes, events or transform content of a event
* Aggregation - Count number of events or add up metrics along a set of dimensions over a time window
* Stateful Processing - Group multiple events into one or generate a new event based on a sequence of events and processing rules. 

Coral dataflows can be integrated with different systems. For example, summarized events can be sent to a persistent metric stores to support ad-hoc queries. Events can also be sent to some form of visualization dashboard for real-time reportings or backend systems that can react to event signals.