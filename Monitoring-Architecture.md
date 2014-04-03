![Monitoring Architecture](img/archiMonitoring2.png)

Some of the tools have been assessed at [[Monitoring Component Assessment]]

##Riemann

[Riemann](http://riemann.io/) can aggregate data coming from events.
It should be possible to calculate the number of time each query has been requested during a period of time.

It would also be possible to measure an average CPU load (or other relevant metrics) - for each component of a datacore instance?.

##Logstash

We will have two different type of [Logstash](http://logstash.net/): shipper and indexer.
Shippers will read logs from each mongo process and/or other relevant log files and send data to the indexer. The logstash responsible for indexing logs will receive logs coming from the other logstash and process them to Elasticsearch.
Performance Test
Other possibility, each Logstash directly send data to Atol's Elasticsearch.

##Elasticsearch

[Elasticsearch](http://www.elasticsearch.org/) will store logs and other monitoring data. It provides a powerful query API to search for data. Besides, it can scale.

##Kibana

[Kibana](http://www.elasticsearch.org/overview/kibana/) is an HTML/CSS/JS interface to visualize data coming from Elasticsearch. It provides a simple way to analyse data. It is possible to configure and save dashboards. Data can be seen over different time periods (last 15 minutes, last hour, last day, ...).

##Redis

A [Redis](http://redis.io/) might be needed before the logstash indexer, so that shippers do not send logs directly to the indexer. It acts as a broker.

##Mongo Tools

####mongostat

[Mongostat](http://docs.mongodb.org/manual/reference/program/mongostat/) provides informations about a each cluster's node, like number of query, insert, delete, page fault, ... Comes with the built-in possibility to get results over a period.
Current version has a bug when using parameter *--rowcount* with --discover. This has been corrected on master.

####mongosniff

[Mongosniff](http://docs.mongodb.org/manual/reference/program/mongosniff/) provides access to all activities for a given mongo. So it is possible to see every query passing through a query router (mongos).
However, possible outputs are just sdout or logging everything to a file.
In addition, it is not included in any package (to check) and should be build using MongoDB source code.

####Mongo Monitoring Service (MMS)

[MMS](https://mms.mongodb.com/) provides a clear view of the state of a cluster. Data similar to what mongostat offers can be accessed in a web interface for each node. It is possible to configure email alerts.

##Java Probes

We'll have probes in Java, particularly in LdpEntityQueryServiceImpl and/or in ResourceService.
One probe in LdpEntityQueryServiceImpl sends queries done by users to Riemann so that it can be aggregate.
The other probes sends data to the AuditLog Endpoint like Resource/Entity requested, scopes, user rights, user id, request method...

##Metrics

####Cluster related:
* Storage
* Memory
* CPU
* Network
* Application Metrics

####System Performance:
* Peak Usage
* Min/avg Usage

## Indicators
**TODO** alerts : scripted in Riemann, else where ? web components to display & configure them  ??

**TODO** live indicators : might be maintained live in Riemann, ready to be accessed by web display component

**TODO** web components to display indicators : graphite... ?

**TODO** indicators history : i.e. long term storage, stats & display : where, by what ?

##Benchmarking the Architecture
Using tools assets at [[Performance Test]]
By using realistic scenario.
**TODO**: Define them with the help of service providers and users. Inspired by initial KPI to be gathered in June.

##Deployment

To deploy our full architecture easily, we will probably use Puppet.
