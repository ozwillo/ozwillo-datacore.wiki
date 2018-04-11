# Playground quickstart

## Enter the playground

* If you don't have yet, ask for an access to the "Ozwillo Datacore Playground" app to the Ozwillo team
* When you have it, click on the app icon on your dashboard
* At the bottom of the page, click on the "Go to old version" link

## Browse models and resources

* In the top dropdown menu, choose a project you want to work into (eg "grant_0"), then :
  * If you click on a model's name (eg "grant:association_0", also directly accessible if you GET /dc/type/dcmo:model_0/grant:association_0), you can see its definition (fields definition, rights, ...)
  * If you click on the "all their resources" link next to a model's name, you can browse all the resources for this given model

## Interact with the Swagger API

### GETing resources

* Click on the "GET /dc/type/{type}" entry
* Fill (following the grant example used above) :
  * type : grant:association_0
  * X-Datacore-Project : grant_0 (or simply leave oasis.sandbox)
* Click on "Try it out !"

