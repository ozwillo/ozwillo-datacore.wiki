On a single development server.

##Configuration
* In *log4j.properties*
Disable full logging in console: ```log4j.rootCategory=R```.

* In */oasis-datacore-core/src/main/resources/oasis-datacore-core-context.xml*
```
<mongo:options
  connections-per-host="100"
  threads-allowed-to-block-for-connection-multiplier="4"
/>
```
Disable validation for mongo mapping-converter.

##Comments

* Page Faults

Given the number of documents wich fit in RAM just before the very first page faults and call it N. With it, we can interpolate the approximate size of the dataset for 10% request failure. Our results shows that before having 10% failures, it is possible to increment our actively requested document pool by 40%.

* Insert

The number of inserted documents doesn't impact performance when we are just doing insertion.

(Confirmation Needed)
It seems that disabling historization on a model make it possible to almost double the number of request per second.

##Issues
No indexes on historized collection resulting in an increase in request time as the collection grows.

See [oasis-datacore#40](https://github.com/pole-numerique/oasis-datacore/issues/40)

##Tools
* JMeter
* Netbeans Profiler
* mongostat
* top
* cgroups