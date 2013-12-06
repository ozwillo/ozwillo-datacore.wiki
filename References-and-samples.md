Here are Datacore adoption references, along with simpler demonstration samples.

To try them out using the Datacore API Swagger user interface, enter one of the given Model names as "type" parameter of a GET /dc/type/{type} request and click on the "Try it out" button below. This will list instances that are of this Model type.


## Service provider references
Here is a list of Service Providers that have started adopting Datacore.

### Open Wide's Citizen Kin
Status (20131125) : consumes Datacore through CXF client, sample models & data

Screenshot of Citizen Kin application :

Backoffice app - Election List form - Home (lists backoffice agents that are allowed to process the form)
[[img/20131127 gru/OsasisGRUBackElecHome.png]]

Backoffice app - Election List form - looking up users to add as backoffice agents (queries the Datacore for users that might be added, using Javascript, [see source](https://github.com/pole-numerique/oasis-gru/blob/master/oasis-gru-parent/oasis-gru-webapps/oasis-gru-webapps-back/src/main/webapp/WEB-INF/jsp/permissions.jsp))
[[img/20131127 gru/OsasisGRUBackElecSearchAgent.png]]

Models of test forms :
* sample.citizenkin.procedure : forms / procedures
* sample.citizenkin.user : backoffice agents

Model definitions :
* JSON definition : (put it there)
* [Java definition](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/CitizenKinModel.java) and [some sample data](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/CitizenKinData.java)

### Marka's Investment Promotion
Status (20131120) : sample models & data

Models :
* sample.marka.company > field, city, country
* sample.marka.field
* sample.marka.sector
* sample.marka.country
* sample.marka.city > country
* sample.marka.user > companies
* sample.marka.investor > user, types, sectors
* sample.marka.investor_type
* sample.marka.cost
* sample.marka.planned_investment_assistance_request > company, sectors

Models, as defined by Open Wide :
* JSON definition : (put it there)
* [Java definition](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/MarkaInvestModel.java) and [some sample data](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/MarkaInvestData.java)

### IGN Commune, land plot & cityhalls
Status (20131206) : sample models but not fully linked, a little bit enriched by cityhalls (as data layers), data only for Departement & Commune

Models :
* ign.departement
* ign.canton
* ign.commune > ign.departement
* ign.arrondissement > ign.commune
* ign.division (cadastrale)
* ign.localisant (parcellaire)
* ign.parcelle
* cityhall.ign.parcelle (mixin type added to model type ign.parcelle)

Models, as defined by Open Wide :
* JSON definition : (put it there)
* [Java Model definition and some sample data](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/IgnCityhallSample.java)

### Alternative Tourism, another App's Place and shared address mixin type
Status (20131206) : only small subset of models & data, to show how to share fields using a mixin type.

Models :
* oasis.address (mixin)
* altTourism.placeKind ex. hotel, winery, monastery
* altTourism.place
* my.app.place

Models, as defined by Open Wide :
* JSON definition : (put it there)
* [Java Model definition and some sample data](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/AltTourismPlaceAddressSample.java)


## Sample Models
Here is a list of example Models (defined in Java) and their sample data.

* [Car & motorcycle Brands](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/BrandCarMotorcycleModel.java) and [some sample data](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/BrandCarMotorcycleModel.java)
* [City and Country](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/CityCountrySample.java)