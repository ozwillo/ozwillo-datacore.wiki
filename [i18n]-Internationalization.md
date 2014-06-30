## General

The i18n field should give the ability to look for data using a string in a given language. Example: looking for Turin or Torino should display the same results.

We should be able not to use it.

Could be possible to look for data in a particular language.

Requests could be made with a default language enabled based on user preferences/locality/... .

## I18N Structure

i18nFieldName: ```[ {l: "language", v: "value"}, {l: "otherLanguage", v: "otherValue"} ]```

An index is applied on i18nfieldName.v.  
Other possible compound index: {i18nfieldName.l, i18nfieldName.v}.

## Requests

* Mongo:
```
db.sample.city.city.find({"_p.i18Name.v": "Moscow"});
db.sample.city.city.find({"_p.i18Name.l": "ru"});
```
* Http:
```
http://localhost:8080/dc/type/sample.city.city?start=0&limit=10&i18Name.v=Moscow
```

## Datacore Output
Today, an i18n field looks like:
```
"i18Name": [
  {
    "l":"fr",
    "v":"Moscou"
  },
  {
    "l":"en",
    "v":"Moscow"
  },
  {
    "l":"ru",
    "v":"Moskva"
  }
]
```

## In Json-ld

Different ways of implementing i18n: [String Internationalization](http://www.w3.org/TR/json-ld/#string-internationalization).  
In Example 34, language configuration is done in @context. It results in the i18n field containing simple json rather than @prefixed one.



I18n tests in [Json-ld Playground](http://json-ld.org/playground/index.html#startTab=tab-normalized&json-ld={%22%40context%22%3A{%22dc%22%3A%22http%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%22%2C%22ex%22%3A%22http%3A%2F%2Fexample.org%2Fvocab%23%22%2C%22xsd%22%3A%22http%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%22%2C%22ex%3Acontains%22%3A{%22%40type%22%3A%22%40id%22}%2C%22%40language%22%3A%22en%22%2C%22dc%3Acreator%22%3A{%22%40container%22%3A%22%40language%22}}%2C%22%40graph%22%3A[{%22%40id%22%3A%22http%3A%2F%2Fexample.org%2Flibrary%22%2C%22%40type%22%3A%22ex%3ALibrary%22%2C%22ex%3Acontains%22%3A%22http%3A%2F%2Fexample.org%2Flibrary%2Fthe-republic%22}%2C{%22%40id%22%3A%22http%3A%2F%2Fexample.org%2Flibrary%2Fthe-republic%22%2C%22%40type%22%3A%22ex%3ABook%22%2C%22dc%3Acreator%22%3A{%22en%22%3A%22Plato%22%2C%22fr%22%3A%22Platon%22}%2C%22dc%3Atitle%22%3A{%22%40value%22%3A%22The%20Republic%22%2C%22%40language%22%3A%22en%22}%2C%22dc%3Atitle1%22%3A[{%22%40value%22%3A%22The%20Republic%22%2C%22%40language%22%3A%22en%22}%2C{%22%40value%22%3A%22La%20R%C3%A9publique%22%2C%22%40language%22%3A%22fr%22}]%2C%22ex%3Acontains%22%3A%22http%3A%2F%2Fexample.org%2Flibrary%2Fthe-republic%23introduction%22}%2C{%22%40id%22%3A%22http%3A%2F%2Fexample.org%2Flibrary%2Fthe-republic%23introduction%22%2C%22%40type%22%3A%22ex%3AChapter%22%2C%22dc%3Adescription%22%3A%22An%20introductory%20chapter%20on%20The%20Republic.%22%2C%22dc%3Atitle%22%3A%22The%20Introduction%22}]}&frame={%22%40context%22%3A{%22dc%22%3A%22http%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%22%2C%22ex%22%3A%22http%3A%2F%2Fexample.org%2Fvocab%23%22}%2C%22%40type%22%3A%22ex%3ALibrary%22%2C%22ex%3Acontains%22%3A{%22%40type%22%3A%22ex%3ABook%22%2C%22ex%3Acontains%22%3A{%22%40type%22%3A%22ex%3AChapter%22}}}&context={%22%40context%22%3A{%22dc%22%3A%22http%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%22%2C%22ex%22%3A%22http%3A%2F%2Fexample.org%2Fvocab%23%22%2C%22xsd%22%3A%22http%3A%2F%2Fwww.w3.org%2F2001%2FXMLSchema%23%22%2C%22ex%3Acontains%22%3A{%22%40type%22%3A%22%40id%22}}})