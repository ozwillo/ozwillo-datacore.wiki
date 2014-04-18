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

##Issues
No indexes on historized collection resulting in an increase in request time as the collection grows.

See [oasis-datacore#40](https://github.com/pole-numerique/oasis-datacore/issues/40)

##Tools
* JMeter
* Netbeans Profiler
* mongostat
* top
* cgroups