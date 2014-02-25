**TODO fully translate it**

## Concepts
The Rights API (see also its Swagger online doc UI) allows to set ACLs (Access Control List) on each Resource.

Those ACLs may contain u_[username] or groups defined in Kernel using User Directory or Social API or (DEV MODE ONLY) mock auth conf.

Said groups are provided in "sub_groups" in [the Introspection endpoint's reponse that validates the token](https://github.com/pole-numerique/oasis-datacore/wiki/How-to-authenticate-to-kernel-oauth2). In Spring / Java, they are [the OAuth token's GrantedAuthorities](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-core/src/main/java/org/oasis/datacore/core/security/DCUserImpl.java).

To create such groups, you must use the User Directory API (or Social API, but it's not ready yet) provided by the OASIS Kernel.

Sinon il y a également des ["raccourcis de droits" configurables Model-wide](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-core/src/main/java/org/oasis/datacore/core/meta/model/DCSecurity.java), pour traiter efficacement les cas par défaut [en skippant les permissions Resource-level](https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-core/src/main/java/org/oasis/datacore/core/security/EntityPermissionEvaluator.java).


## Examples
voici aussi une aide pour l'API des droits :

https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-rest-server/src/test/java/org/oasis/datacore/rest/server/RightsTest.java

Regarde la méthode testAddRightAndVerify, cela devrait t'aider.

Pour te faire une explication simple, voici comment cela fonctionne avec un exemple.

Un utilisateur Bob a une liste de droits sur lui au niveau du Kernel.
Cette liste de droit n'est ni plus ni moins à notre niveau qu'une liste de String.
Partons du principe que Bob a la liste de droit suivant : [ "group_a", "group_b" ]

Maintenant passons côté Datacore.
Il y a 2 types de droits, les droits sur les Model (haut niveau), les droits sur les ressources (bas niveau).
L'API de droit permet pour l'instant de ne gérer que les droits sur les ressources.
Au niveau d'une ressource tu as 3 listes : readers, writers, owners.
Ces 3 listes correspondent à 3 listes de String que tu peux définir à ta guise via l'API des droits (pas encore possible de le faire au moment ou tu insères une ressource).
Ces listes sont finalement les mêmes que celle que tu peux trouver sur l'utilisateur, je m'explique.
Ce que va faire le datacore c'est matcher que chaque droit sur l'utilisateur (e.g. "group_a") est ou non dans une des listes de la ressource (readers, writers, owners).
Si par exemple une ressource a "group_a" dans sa liste writers, et que Bob a "group_a" dans sa liste de droits, alors Bob aura le droit d'écrire sur cette ressource.

Pour revenir à ta question sur le u_"utilisateur", c'est un droit mis par défaut par le datacore lorsque l'on crée une ressource.
Si Bob ayant pour ID 3454-4343-590954 crée une ressource dans le datacore, cette ressource aura dans sa liste owners ceci : [ "u_3454-4343-590954" ].
Au niveau du kernel il n'y aura pas besoin de définir "u_3454-4343-590954" dans la liste de droit de Bob, cela sera fait automatiquement par le datacore au moment ou l'on complète les infos de l'utilisateur.
https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-core/src/main/java/org/oasis/datacore/core/security/DCUserImpl.java <= ligne 56
Dans le datacore on identifie les users par leur champ "sub" récupéré via le kernel.

Pour revenir au niveau des models, tu as différentes listes aussi qui vont contenir des droits (celle ci sont sur le DCSecurity du DCModel) :
Je te laisse regarder la dessus : https://github.com/pole-numerique/oasis-datacore/blob/master/oasis-datacore-core/src/main/java/org/oasis/datacore/core/meta/model/DCSecurity.java
Tu as en commentaire exactement ce que permet de faire chaque liste de droit !
