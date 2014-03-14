##Riemann

[Riemann](http://riemann.io/) can aggregate data coming from events.
It should be possible to calculate the number of time each query has been requested during a period of time.

It would also be possible to measure an average CPU load (or other relevant metrics) - for each component of a datacore instance?.

##Logstash

We will have two different type of [Logstash](http://logstash.net/): shipper and indexer.
Shippers will read logs from each mongo process and/or other relevant log files and send data to the indexer. The logstash responsible for indexing logs will receive logs coming from the other logstash and process them to Elasticsearch.

Other possibility, each Logstash directly send data to Atol's Elasticsearch.

##Elasticsearch

[Elasticsearch](http://www.elasticsearch.org/) will store logs and other monitoring data. It provides a powerful query API to search for data. Besides, it can scale.

##Kibana

[Kibana](http://www.elasticsearch.org/overview/kibana/) is an HTML/CSS/JS interface to visualize data coming from Elasticsearch. It provides a simple way to analyse data. It is possible to configure and save dashboards. Data can be seen over different time periods (last 15 minutes, last hour, last day, ...).

##Redis

A [Redis](http://redis.io/) might be needed before the logstash indexer, so that shippers do not send logs directly to the indexer. 