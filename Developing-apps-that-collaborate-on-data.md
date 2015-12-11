## Levels of Datacore adoption
There are several increasing levels of adoption of the Datacore by an application, as said in the Sept. 2013 workshop slides.

1. merely replacing lists of values, especially in the case of (almost) constant data types, such as cities. This is very easy to do, typically by using a very heavily cached HTTP client instead of a properties file reading library, but not yet true Datacore adoption since local data is not **linked** i.e. reconciled to Datacore data.

2. referring to existing Datacore data Resources, in the case of some data types outside the application's core business. This case differs from the previous one in that the application's database contains, in addition to said value and next to it, the URI of the corresponding Datacore data Resource. In other words, this is **reusing data**. This notably allows to analyze local data according to any other Datacore data that is now indirectly linked to it.

3. replacing application data by Datacore data Resources, at least in the case of some core business data types. Or more truthfully **merging both**, so that application data becomes a cache of the Datacore's data Resource or a draft of its next version waiting to be synchronized. This allows to share and **collaborate** on data, which is typically the application's core business data.

Obviously, an application never fully adopts the Datacore, in that there are always some fields, such as technical ones, or even some data types that are not shared.


## Reusing existing data
Have a look at examples of [most common use cases' queries](https://data.ozwillo-preprod.eu/dc-ui/index.html#commonQueries) in the live Playground.


## Collaborating on data
Last but not least, besides the business and technical details of using the Datacore APIs, it is very important for applications consuming the Datacore API to adapt the way they work with data - their data and work flow - correspondingly. And especially so when they not only reuse but share and collaborate on data.

In short, the way to do it is to

- [design a **collaborative** data workflow](https://github.com/ozwillo/ozwillo-datacore/wiki/Developing-apps-that-collaborate-on-data) that not only minds other users but also other apps,
- [design the rights policy](https://github.com/ozwillo/ozwillo-datacore/wiki/Permissions,-rights-and-governance) that goes with it and [setting it up](https://github.com/ozwillo/ozwillo-datacore/wiki/Configuring-Projects-and-Default-Rights).

And when interacting with data always **"think Datacore"**, that is at all times having the Datacore's data in mind in addition to the application-local data :

- taking in to account the facts that current, local data might not be up-to-date or in sync with the Datacore's,
- and that there may be more data in the Datacore.


## Thinking Datacore - the example of Agrilocal and the Portal
Les données org d'Agrilocal deviennent donc un cache de celles du Datacore, ou / et l'inverse.
Il faut donc appeler le Datacore pour être sûr d'avoir les derniers changements. Ca peut être fait efficacement en utilisant bien le GET avec la version en header i.e. utilisation du cache client HTTP par Entity Tag (ETag) : https://data.ozwillo-dev.eu/dc-ui/index.html#!/dc/getData_get_7
=> la seule question est : quand / à quel fréquence appeler le Datacore ?
Au minimum :
- lors de tout usage nécessitant les données à jour (ex. recopie d'un champ d'une org dans une autre donnée)
- lors de tout PUT, catcher les erreurs "version obsolète", et mettre alors à jour les données locales, en disant à l'utilisateur "désolé, il y avait une version plus récente, merci de refaire vos changements par-dessus".
- Ou lui faciliter alors la vie, ex. en faisant un diff et en mettant dans chaque champ changé LES DEUX VALEURS récupérer et sienne.
- Et si possible éviter ce cas en vérifiant dans le Datacore plus souvent, par exemple au moment où il passe en mode édition, voire toutes les minutes en fond de tâche quand il est en mode édition.


## Data consistency
Pour la synchro, penser à mettre en header le projet et la version, voir le Playground technique Swagger https://data.ozwillo-dev.eu/dc-ui/index.html#!/dc/putDataInType_put_6 et au-dessus dans la FAQ "Access Denied" et "Version of data resource to update is required".

La version permet le optimistic locking et garantit l'atomicité d'un changement sur une org et l'intégrité des données. La cohérence au-delà d'une seule data Resource (org...) doit bien sûr être par contre vérifiée par les applications.