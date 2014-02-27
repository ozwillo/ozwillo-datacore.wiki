A pragmatic Semantic Web approach
---------------------------------
Goals :

* RDF compatible
to allow optimal data modeling flexibility (i.e. be able to model any business and support any change), data compatibility (i.e. data homogenization)

 - thanks to an “almost” JSON-LD representation which is natively RDF-compatible,

 - W3C LDP-like REST query filters. For instance, to get all cities of France sorted by name with a population of more than 500000 (with a default maximum of 50 results) :

http://data.oasis-eu.org/dc/type/sample.city.city?inCountry=http://data.oasis-eu.org/dc/type/sample.city.country/France&name=+&population=>500000

 - but also a “mini-SPARQL” built on these last ones


* But at the same time, to optimally support the collaborative linked data business, it has to handle the following differences from a native RDF implementation :

 - all data are not equal : each data Resource has a “primary”, “Model”, “collaboration” type (the first “rdf:type” of JSON-LD resources) which corresponds to its collaborative data business use. Such a “Model” type is born each time a community of service providers agrees on collaborating together on a given kind of data, and will follow the specific governance rules decided by this community. If a new service provider wants to contribute to the same kind of data, either it subscribes to the existing community and rules, possibly even only partly (such as its contributions having to undergo approval before being accepted), or manages to get the community to change them, or it has to do it all separately, which OASIS discourages though. 

 - granularity of the RDF triple is too fine to be efficient, easily handled, modeled or understood by service providers. Therefore an intermediate “Mixin” / aspect-like granularity is promoted, which roughly corresponds to a an RDF predicate's namespace.

 - allow complex properties (lists and maps)


* In order to allow use cases shown at the Valence workshop :

 - URI as id
 - predicate attribute / property values of the required types : string / text (including textual format such as Well-Known Text (WKT) for geolocalization info), boolean, int, float, long, double, date, map (allowing internationalized text), list, resource / reference (including cross container ; allowing classification in categories...)
 - multiple typing, shared types (ex. address), data layers (ex. Cityhalls patching INSEE / IGN data) (allowing having different sources providing different values)
 - per Resource-authorization : each having its own readers, writers, owners Access Control Lists (ACLs) (allowing for personal / confidential data, and granting rights management right)
 - data quality...
