
Here's a Datacore quickstart tutorial using  the existing sample (country and city) :

Using a web browser, go to http://srv2-polenum.fingerprint-technologies.net and use the online UI to do the following HTTP operations :

GET http://srv2-polenum.fingerprint-technologies.net/dc/model
lists existing models (for now only country and city), with a sample data resource in their "documentation" field

GET http://srv2-polenum.fingerprint-technologies.net/dc/type/country
lists data resources that are of the country type (there are 5 example ones for now)

GET http://srv2-polenum.fingerprint-technologies.net:80/dc/type/city
lists data resources that are of the city type (there are 3 example ones for now)

PUT http://srv2-polenum.fingerprint-technologies.net/dc/type/city/France/Lyon
updates the Lyon city with the information provided in request body, ex. :
{
    "uri": "http://data.oasis-eu.org/dc/type/city/France/Lyon",
    "version": 1, /* must be the latest one */
    "inCountry": "http://data.oasis-eu.org/dc/type/country/France",
    "name": "Lyon",
    "populationCount": 500001
}

GET http://srv2-polenum.fingerprint-technologies.net/dc/type/city/France/Lyon
shows the updated version of Lyon.
