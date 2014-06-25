## Datacore Json

```
[
  {
    "uri":"http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London",
    "version":0,
    "rdf:type":["sample.city.city"],
    "created":"2014-06-19T14:10:29.867Z",
    "lastModified":"2014-06-19T14:10:29.867Z",
    "createdBy":"admin",
    "lastModifiedBy":"admin",
    "founded":"-0043-04-01T00:00:00.000Z",
    "inCountry":"http://data-test.oasis-eu.org/dc/type/sample.city.country/UK",
    "name":"London",
    "populationCount":10000000
  }
]
```
Produces only: ```_:c14n0 <rdf:type> "sample.city.city" .```

## Json-ld

With modifications:
```
[
  {
    "@id":"http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London",
    "o:version":0,
    "@type":["sample.city.city"],
    "rdf:type":["sample.city.city"],
    "dc:created":"2014-06-19T14:10:29.867Z",
    "dc:modified":"2014-06-19T14:10:29.867Z",
    "dc:creator":"admin",
    "dc:contributor":"admin",
    "city:founded":"-0043-04-01T00:00:00.000Z",
    "city:inCountry":"http://data-test.oasis-eu.org/dc/type/sample.city.country/UK",
    "n:name":"London",
    "city:populationCount":10000000,
    "dc:title":"London",
    "dc:identifier":"UK/London"
  }
]
```
It gives us:
```
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <city:founded> "-0043-04-01T00:00:00.000Z" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <city:inCountry> "http://data-test.oasis-eu.org/dc/type/sample.city.country/UK" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <city:populationCount> "10000000"^^<http://www.w3.org/2001/XMLSchema#integer> .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <dc:contributor> "admin" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <dc:created> "2014-06-19T14:10:29.867Z" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <dc:creator> "admin" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <dc:identifier> "UK/London" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <dc:modified> "2014-06-19T14:10:29.867Z" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <dc:title> "London" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://json-ld.org/playground/sample.city.city> .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <n:name> "London" .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <o:version> "0"^^<http://www.w3.org/2001/XMLSchema#integer> .
<http://data-test.oasis-eu.org/dc/type/sample.city.city/UK/London> <rdf:type> "sample.city.city" .
```
## Changes

To go from json datacore to valid json-ld:
* Add prefix to field name (founded -> city:founded).
* Transform the id field into an @id one (uri -> @id).
* Change the rdf:type for a @type (rdf:type -> @type).

Summary: prefix, @id, @type.

## Internationalization

See wiki: [[[i18n] Internationalization]]