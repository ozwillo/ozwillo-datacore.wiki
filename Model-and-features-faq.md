- How do you handle languages, do we have to define them in Models each time ?
Today, you have to create a Map field mapping languages (fr, en...) to translations.
Additional features can be done, depending on which ones are first useful : default language (specified at model or mixin type level, or even on each field definition ?), in a form closer to RDF quads… But beware, on our experience at Open Wide, too advanced internalization features bring more bad than good and are in the end never used.

- When a service provider wants to add a property to an object, is it mandatory to enrich the Model with it ? what is the impact on other users of this Model ?
No, it is not required to enrich the reified model (“model type”) to add a property (field) to an object, one can merely add a mixin (“mixin type” or aspect), which is not required to be declared at model level but only on each data resource (however, to allow only some mixins at model level could be an example of governance feature).
Note that Mixins are not fully working yet, nor demonstrated in examples available in the online API.
Note that Model changes will be handled using a version field, the same way Resource changes are. Models will also have a majorVersion field (or name suffix) for backward-incompatible changes, allowing Resources to specify which old Model it complies with (with backward compatible changes, old Resources can obviously use the new Model without problems).

- Dans l’exemple donnée pour les modèles, comment sont liés la propriété inCountry d’une city, et les objets du type country ?
A city’s inCountry field contains the URI of a data resource of the country type. Existence of this resource is checked, and its type will also be in the near future (meaning there will be an additional resourceType=country attribute in the Model of the city.inCountry field).
We plan to improve query performance by adding configurabl indexation. Fields of the external resource type will be especially indexed to ease query joins. For now, query joins must be done client-side, but such configuration could drive a simple efficient query join algorithm on the server.

- On a une propriété “required” pour les attributs : est-ce une information ou un motif de rejet ?
If a “required” field is not provided in a resource creation or update operation, it will be rejected.
However default is false, in the spirit of RDF, and most fields should not be required.

- N’a t-on pas la propriété de cardinalité d’une propriété ?
Multiple properties have to be designed using the List type : lists of Strings, of data resources…
0-1 cardinality is required=false, 1 cardinality is required=true, *cardinality is having a field of type List. 1-n (+) cardinality is not available right now (but could be, as a property of List model fields). Note that alternate versions of a same property do not reside in the 

- Quel est le lien entre les types des attributs et le modèle RDFS ?
For now, there is no automated mapping between Datacore Models and RDFS, or any other model definition format for that matter (save for rdf:type mapping to Model and Mixin types of a data resource). Reasons are that the metamodel (Model) has been designed first to support Datacore data resource features, and that compliance to other formats is not achieved until there is a covering compatibility test suite, which is a lot of work.
Model to RDFS mapping will be enriched step by step when needed, notably when developing support for SPARQL queries, and furthered if and when full JSON-LD compliance is asked for.
In any way, this question can’t be answered in a few lines, but I have a lot of material already (including about mapping of internationalization for instance), at least enough to say that such a mapping exists. To have a feeling of how JSON and JSON-LD are RDF-like, use the JSON-LD playground : got to http://json-ld.org/playground/ , clic on the "Place" sample, and then on the "N-Quads" representation.

- Dans l’exemple, la collection “pointOfInterest” a-t-elle un lien explicite avec l’attribut “pointOfInterest” de la city ?
Yes, as said in the “resource field type” and “list field type” questions : there should be an additional resourceType=PointOfInterest on the city.pointOfInterest.listElementField field, and it is an example of an * cardinality property. Alternatively, the relation could be inverse, with PointOfInterest having a relatedCity field. Both could even coexist, though it would be of the responsibility of the client applications to maintain them (for now, long term it might be an automatic behaviour).

- Comment lie-t-on les différents champs des modèles avec les ontologies standards, sur lesquelles nous devons forcément nous appuyer ?
Standard ontologies are tools and libraries to help design models. But they are far from complete, and usually only in a few select fields (for instance, book libraries). In each field, it is up to the business expert to review available standard ontologies to find standard fields he deems suitable for reuse, or to invent new ones as necessary.
As said in the “RDFS mapping” question, there is no automated mapping yet. Here is a possible one. By default, a model or mixin type t maps to the t rdf:type, except if t is overriden in an RDF-dedicated attribute (to be added) of the Model or Mixin type in the metamodel. By default, a field f in the Model or Mixin type t maps to an t:f rdf predicate, except if t and b are overriden in RDF-dedicated attributes (to be added) of the field in the metamodel.

- Comment utilise-t-on l’URL, les en-têtes HTTP et le contenu de la requête  pour gérer les différentes “meta-données “ (container, ticket d’accès, identification de l’utilisateur et de l’organisation qu’il représente, identification de l’appli et de la chaine fonctionnelle, référence pour la journalisation et la facturation, type et version du langage de requête, priorité de la requête, indicateur de gestion des doublons, gestion des droits, de la qualification, de la médiation) ?   (voir D1.2, paragraphe 5.6.15)

Container is identified by the URI prefix, as said in the online API’s doc :
“Datacore Data resource URIs are in the form $containerUrl/dc/type/$type/$iri, where $containerUrl is unique for a container (ex. http://data.oasis-eu.org), $type is among available model types and $iri is the resource's Internal Resource Identifier (IRI). IRIs have 3 constraints : they must be valid URL endings, unique (not enforced yet), and if possible readable and representative of the resource.”

Access ticket, user and organization id, application and business process id are contextual information that will be added when security is integrated (very soon).

Log and billing reference id are to be discussed, probably at the same time than transaction-like behaviours (diff history, approvable diffs, locks...). It probably is the diff set id, a diff being a list of changes on a resource identified by its URI and version.

Type of request language is an HTTP query parameter of the /dc/query… operations, , as said in the online API’s doc. Query language version is merely another type (or am I missing something ?).

Request priority is either provided by the client application, or decided on server side. In both cases it should have precise semantics. For instance on server side : according to how well optimized the query is (for instance, querying on a non-indexed field - something that will be definable on the model - should have a smaller priority), and possibly others (a field on the application registration in the catalog, analysis of previous requests history…) that have to be decided. For instance on client side : 1 = ServiceProviderBatch, 5 = ServiceProviderRealtime, 10 = DatacoreInternal.
Technically, how to implement it can’t be decided now : a message queue for sure, but implemented as a MongoDB collection ? using Redis, which is appropriate in this use case ? Using a messaging solution like RabbitMQ ? Concretely, we’ll first try to make the planned architecture scale up, before developing one or the other. Otherwise, even implementing the simplest one will be time lost but also additional complexity for the Datacore.

Rights management will be designed very soon. The basics are that rights-impacting relations in the Social Graph are used to compute resource-level permissions (though maybe there will be Model and Mixin type-level defaults to make it easier and more efficient)  that are set on each resource using a PerrmissionAdminService triggered when they change.

Deduplication has to be done by client applications, or as additional features on diffs from other Model types (or it could be a governance feature, as an alternative to approvable diffs, but we have to talk about that). In addition, note that different fields may say the same thing in different formats, in which case client applications have to handle their consistency, because mapping between formats requires business-specific knowledge and algorithms. A simple “deduplicationDone” attribute can be added, but beware of consistency : if someone adds a new data resource that duplicates an existing one, if this existing one has already been dedpulicated its “deduplicationDone” attribute will be false. Any generic attribute can be added in all Models, typically by defining it in its own Mixin type (and this Mixin could be made required on all Models, though not supported yet). Then if it use case implementations show it is the right one, and if it brings something (performance, features), it can be implemented as a native Datacore resource field, the trick being that it will still look the same in JSON(LD).

Data quality depends on data resource history (especially last change, but not only) according to algorithms that are Model type- (actually, governance-) specific. One such algorithm will be implemented, please specify it. Note that data quality can’t be finer than (Model or Mixin) type level (i.e. not per field, unless this field is alone in a Mixin type).
Data quality is busines-side, business use cases must therefore be specified. For instance, INSEE and townhalls have alternate values of owner of a given plot of land, but they exist in different Model types : indeed, since INSEE Model’s governance forbid changes, all townhalls have together copied INSEE’s Model into another one where they have the right to change data. It’s then to the data consumer to choose one data source or the other according to its need, by reading up their characteristics (especially governance ones, such as update frequency), or to do UNION query operations on both (for now they must be done on client side, however they could become automated on server side if deemed necessary). Alternatively, if a citizen wants to update an information managed by his townhall, said update will go in the approvable diff list, to be (if right) approved by a townhall agent.
Techically : allowing alternate values for each field separately (which is not enough, because alternate values for groups of fields are also required, and diffs and / or Mixins are ideas of solutions) will hamper performance but also query features. Indeed, simple criteria on fields become ORs rather than ANDs when they are below a list, even if there are workarounds. In any case, to be able to choose a technical solution, the detailed use case has to be described.
Data quality is business-side, therefore it’s up to business (governance of a given Model type) t define it (its storage fields, semantics and formal computing algorithm), because an integer field between 1 and 10 is too simple to answer all cases.
However, as said in “Deduplication” question, any attribute can be added to the Model.

Now about Mediation (approvable or reviewable diffs). The Moderator is and type of mediation of any are configured in the Model. If changes must first be approved by the Moderator, they are first put in a Model-specific alternative collection of approvable diffs (sets), until he approves them. If changes can be reviewed by the Moderator afterwards, either (to be decided) they still exist in the Model-speciific approvable diffs (sets) collection, or they have a “notYetModerated / toBeModerated” attribute.

There are other “transversal” topics not addressed here, such as :

API version (to be done using probably content negotiation),

automated behaviours : validation or other automated actions on data creation / update / etc., may be possible using “automated behaviours” hooked on Datacore events, which are however not planned nor costed yet. This has to be talked, including the uses, and possibly is related to lately notification discussions.

- Utilise-t-on les mêmes API entre les modules du Datacore, ou est-ce uniquement l’API externe sur le Requester (module REQ ? )
This API has been designed to be the one consumed by Service Providers. However internal services may use the same one, unless there are additional requirements. For instance, the Datacore will expose a PermissionAdminService to Social Graph as said in the “Rights Management” question, maybe there will be mass operations not available to outside...

- Peut-on pointer les fonctionnalités dans le D1.2 (donc le chapitre 4 et les API des modules du datacore dans le chapitre 5) en lien avec ces API ?
I’ll have a look.

- Pourquoi passer par l’arborescence du type pour le DELETE et le PUT, puisque la ressource est connue par une URI
Because the Model type decides the collaboration (of service providers) that is in charge and the governance policy that controls how data changes (in addition to being its true “root” type). Ex. AtReal use case : if townhalls want to patch INSEE data in their own Model that they have to copy INSEE’s into their own Model and enrich it, because INSEE forbids changes on its own.



