![Monitoring Architecture](img/archiMonitoring2.png)

Some of the tools have been assessed at [[Monitoring Component Assessment]]

##Riemann

[Riemann](http://riemann.io/) can aggregate data coming from events.
It should be possible to calculate the number of time each query has been requested during a period of time.

It would also be possible to measure an average CPU load (or other relevant metrics) - for each component of a datacore instance?.

~~As said [here](https://groups.google.com/forum/#!msg/riemann-users/O__GiHQ2PAA/CaefnZZ9h2oJ), Riemann needs to be restarted to apply a new configuration.~~

Riemann will reload its config on SIGHUP.
It's also possible to ```sudo service riemann reload``` or even ```kill -HUP <RiemannPID>```.

It should also be possible to ```lein repl :connect localhost:5557``` and then ```(riemann.bin/reload!) ```.
Explanation in the [doc](http://riemann.io/howto.html#changing-the-config).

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

##Collectd

>Collectd est un démon qui collecte à intervalles réguliers des statistiques sur les performances d’un système et qui offre les mécanismes pour stocker les valeurs récupérées de plusieurs façons, comme par exemple des fichiers RRD. 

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


## (draft) architecture of monitoring event flow
collect data :
- in VM hypervisor (or overall network entry point), network-level, by hosting provider
- (in Apache, protocol data ex. mod_status stats, collected using Collectd Apache plugin https://collectd.org/wiki/index.php/Plugin:Apache)
- in application (CXF - ResourceService - EntityService), business-level
- in MongoDB, db-level, ex. using mongostats(/snif)

extract business-level data (*) :
- in CXF In interceptor, set (request event) start time in CXF context, possibly in dedicated LogEvent object (similar to SAM MessageInfo)
- in Resource Service (and EntityService, LdpEntityQueryService), call and code fillLogContext() which adds business info in dedicated fields the (CXF) context ex. "written/readResource" ("entity"), "query(Result)" with its model, and IF REQUIRED other info about the operation ex. C/R/U/D
- also add transversal info to context, such as user & groups (DCUserImpl) by calling and coding fillLogContext() in TODO ProxyDaoAuthenticationProvider.authenticate() ??
- in CXF Out interceptor, set (request event) end time in (Event object in) CXF context
- there or / and in CXF main event loop, after an optional conf'd first filter (ex. only t>5s) or aggregate (ex. put in queue and send in batch as SAM does it),
- format the actual log message out of (CXF) context info (ex. DCUserImpl => name and not token, client IP, host/VM...) (see how SAM MessageToEventMapper builds MessageInfo),
- and send it outside in async (without waiting for ack) manner : to local riemann, using its already async client, where info can be locally aggregated (which implies send to be async i.e. done from another thread ex. scheduler, as done in SAM by EventCollector), before sending it to collectd
- make configurable and disablable how much is extracted (?), how much is sent (filters, request/response contents or not), OPT what (log message template) ; LATER make it dynamically updatable. **PRINCIPLE** : don't log more (finer) information that is displayed (ex. 1 pixel in cube **averages** time series) (but miss none in the computing of averages) BUT allow to refine it if needed, ALWAYS log and display **worse** cases information (ex. t>5s)

What we extract from CXF interceptor :
* Headers (request + response)
* Uri
* Query, parsed & unparsed
* in (write) & out Resource(s) and / or Entity(ies)
* Response code
* Operation name
* User ID
* is guest
* is admin

 

(*) see how Talend SAM extension of CXF does it (with in & out messages correlated by message id rather than being in the same thread), possibly use it but then send to riemann rather than SAM REST server :
https://github.com/easysoa/EasySOA/wiki/Talend-service-activity-monitoring

global aggregation, display & alert :
- global aggregation : collectd
- display of "last value" ex. per min or "average on hour - day - month" : if required computed by riemann first. Simple global (over all VMs) indicators are better aggregated by cube rules, but those that are complex or trigger alerts need another global riemann to produce them
- stored ex. in mongodb like cube does. Not too much : ex. one averages indicator per VM & second, and / or drop finer ones after a few days...
- displayed in cube(ism) time series
- alerts : TODO (cabot BUT on cube data rather than graphite's ? or alts ex. serverdensity, pingdom which pings, pagerduty, nagios which checks services using plugins and triggers alerts ?)
- **WARNING** monitoring system as to be redundant and monitored as well !!

## Monitoring categories

We can divide what we'd like to monitor in 3 categories.
* Log and text based information
* Metrics and numeric values : averages, worse cases
* Supervision (alerting)