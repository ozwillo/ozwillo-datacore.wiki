Here are Datacore adoption references, along with simpler demonstration samples.

## Service provider references
Here is a list of Service Providers that have started adopting Datacore.

### Open Wide's Citizen Kin
Status (20131125) : consumes Datacore through CXF client, sample models & data

Screenshot of Citizen Kin application :

Backoffice app - Election List form - Home
[[img/20131127 gru/OsasisGRUBackElecHome.png]]
(lists backoffice agents that are allowed to process the form)

Backoffice app - Election List form - looking up users to add as backoffice agents
[[img/20131127 gru/OsasisGRUBackElecSearchAgent.png]]
(queries the Datacore for users that might be added, using Javascript, [see source](https://github.com/pole-numerique/oasis-gru/blob/master/oasis-gru-parent/oasis-gru-webapps/oasis-gru-webapps-back/src/main/webapp/WEB-INF/jsp/permissions.jsp))

Models of test forms :
* sample.citizenkin.procedure : forms / procedures
* sample.citizenkin.user : backoffice agents

Model definitions :
* JSON definition : (put it there)
* [Java definition]([MarkaInvestModel](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/CitizenKinModel.java) and [some sample data](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/CitizenKinData.java)

### Marka's Investment Promotion
Status (20131120) : sample models & data

Models, as defined by Open Wide :
* JSON definition : (put it there)
* [Java definition]([MarkaInvestModel](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/MarkaInvestModel.java) and [some sample data](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/MarkaInvestData.java)

## Sample Models
Here is a list of example Models (defined in Java) and their sample data.

* [Car & motorcycle Brands](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/BrandCarMotorcycleModel.java) and [some sample data](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/BrandCarMotorcycleModel.java)
* [City and Country](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/main/java/org/oasis/datacore/sample/CityCountrySample.java)