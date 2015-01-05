Here are guidelines to follow when it comes to shaping and naming things in the Datacore: models, mixins, fields. They will help forge a better discoverable, understandable, queryable and thus reusable repository of linked data.

Please note that namespaces do not follow these rules, since they are typically abbreviations chosen so that namespace+model pairs remain short enough.

### Fields

Here are the rules:

* name things in English
* name things using camelCase starting with a lower case letter (for example atecoCode) even for acronyms
* don't repeat the name of the model within a field: prefer "name" over "companyName" within a company resource

We also provide a list of classical preferred naming in case a concept can be written in a variety of ways: phone (rather than telephone), zipCode, uri...

### Models

For models, the same rules apply, except that a model can be made of an "English based" abstract model plus an in-context and native locale extension (thus not necessarily in English).