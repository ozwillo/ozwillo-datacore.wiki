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

See it in [Json-ld Playground](http://json-ld.org/playground/index.html#startTab=tab-nquads&json-ld=[{%22uri%22%3A%22http%3A%2F%2Fdata-test.oasis-eu.org%2Fdc%2Ftype%2Fsample.city.city%2FUK%2FLondon%22%2C%22version%22%3A0%2C%22rdf%3Atype%22%3A[%22sample.city.city%22]%2C%22created%22%3A%222014-06-19T14%3A10%3A29.867Z%22%2C%22lastModified%22%3A%222014-06-19T14%3A10%3A29.867Z%22%2C%22createdBy%22%3A%22admin%22%2C%22lastModifiedBy%22%3A%22admin%22%2C%22founded%22%3A%22-0043-04-01T00%3A00%3A00.000Z%22%2C%22inCountry%22%3A%22http%3A%2F%2Fdata-test.oasis-eu.org%2Fdc%2Ftype%2Fsample.city.country%2FUK%22%2C%22name%22%3A%22London%22%2C%22populationCount%22%3A10000000}]&context={%22%40context%22%3A{%22name%22%3A%22http%3A%2F%2Frdf.data-vocabulary.org%2F%23name%22%2C%22ingredient%22%3A%22http%3A%2F%2Frdf.data-vocabulary.org%2F%23ingredients%22%2C%22yield%22%3A%22http%3A%2F%2Frdf.data-vocabulary.org%2F%23yield%22%2C%22instructions%22%3A%22http%3A%2F%2Frdf.data-vocabulary.org%2F%23instructions%22%2C%22step%22%3A{%22%40id%22%3A%22http%3A%2F%2Frdf.data-vocabulary.org%2F%23step%22%2C%22%40type%22%3A%22xsd%3Ainteger%22}%2C%22description%22%3A%22http%3A%2F%2Frdf.data-vocabulary.org%2F%23description%22%2C%22xsd%22%3A%22http%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%22}}).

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

See it in [Json-ld Playground](http://json-ld.org/playground/index.html#startTab=tab-nquads&json-ld=[{%22%40id%22%3A%22http%3A%2F%2Fdata-test.oasis-eu.org%2Fdc%2Ftype%2Fsample.city.city%2FUK%2FLondon%22%2C%22o%3Aversion%22%3A0%2C%22%40type%22%3A[%22sample.city.city%22]%2C%22rdf%3Atype%22%3A[%22sample.city.city%22]%2C%22dc%3Acreated%22%3A%222014-06-19T14%3A10%3A29.867Z%22%2C%22dc%3Amodified%22%3A%222014-06-19T14%3A10%3A29.867Z%22%2C%22dc%3Acreator%22%3A%22admin%22%2C%22dc%3Acontributor%22%3A%22admin%22%2C%22city%3Afounded%22%3A%22-0043-04-01T00%3A00%3A00.000Z%22%2C%22city%3AinCountry%22%3A%22http%3A%2F%2Fdata-test.oasis-eu.org%2Fdc%2Ftype%2Fsample.city.country%2FUK%22%2C%22n%3Aname%22%3A%22London%22%2C%22city%3ApopulationCount%22%3A10000000%2C%22dc%3Atitle%22%3A%22London%22%2C%22dc%3Aidentifier%22%3A%22UK%2FLondon%22}])

## Changes

To go from json datacore to valid json-ld:
* Add prefix to field name (founded -> city:founded).
* Transform the id field into an @id one (uri -> @id).
* Change the rdf:type for a @type (rdf:type -> @type).

Summary: prefix, @id, @type.

## Internationalization

See wiki: [[[i18n] Internationalization]]