# Playground quickstart

## Enter the playground

* If you don't have yet, ask for an access to the "Ozwillo Datacore Playground" app to the Ozwillo team
* When you have it, click on the app icon on your dashboard
* At the bottom of the page, click on the "Go to old version" link

## Browse models and resources

* In the top dropdown menu, choose a project you want to work into (eg "grant_0"), then :
  * If you click on a model's name (eg "grant:association_0", also directly accessible if you GET /dc/type/dcmo:model_0/grant:association_0 in the live editor), you can see its definition (fields, rights, ...)
  * If you click on the "all their resources" link next to a model's name, you can browse all the resources for this given model

## Interact with the Swagger API

### GETing resources

* Click on the "GET /dc/type/{type}" entry
* Fill (following the grant example used above) :
  * type : grant:association_0
  * X-Datacore-Project : grant_0 (or simply leave oasis.sandbox)
* Click on "Try it out !"

### POSTing a resource

* Click on the "POST /dc/type/{type}" entry
* Fill (still following the grant example) :
  * type: grant:association_0
  * X-Datacore-Project: grant_0
  * body :

```json
    {
      "@id":"http://data.ozwillo.com/dc/type/grant:association_0/FR/111222333/2018-04-11/Déploiement%20de%20la%20fibre%20optique",
      "grantassociation:nomAttribuant": "SICTIAM",
      "grantassociation:idAttribuant": "http://data.ozwillo.com/dc/type/orgfr:Organisation_0/FR/25060187900027",
      "grantassociation:dateConvention": "2018-04-11",
      "grantassociation:nomBeneficiaire": "Mairie de Benoit Orihuela",
      "grantassociation:idBeneficiaire": "http://data.ozwillo.com/dc/type/orgfr:Organisation_0/FR/111222333",
      "grantassociation:objet": "Déploiement de la fibre optique",
      "grantassociation:montant": 10432.50,
      "grantassociation:nature": ["aide en numéraire"],
      "grantassociation:conditionsVersement": "unique",
      "grantassociation:datesPeriodeVersement": "2018-04-20",
      "grantassociation:notificationUE": true,
      "grantassociation:pourcentageSubvention": 1
    }
```

* Click on "Try it out !"
* You should receive a 201 response
