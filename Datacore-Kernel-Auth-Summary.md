## Citizens :

#### Alice
* ID : alice@example.com
* Password: alice

#### Bob
* ID : bob@example.net
* Password : bob


## Organization

#### openwide-dc
* Open Wide Service Provider
* ID : f58c235f-f6e2-4641-a482-37419ef18d27
* client_id: 29ef97c0-bb33-4f96-be22-3fd480e05d5f

## Application

#### Data Core
* ID : e64425f0-3b0a-44ab-b5bc-1f1c52b099f8
* **Data Provider**
  + ID : 8274888e-ecd6-42bc-8393-e62dba7212c4
  + Scope : datacore
  + client_id : 8274888e-ecd6-42bc-8393-e62dba7212c4

## Notes

> Si besoin, tu peux créer via Swagger un service provider pour l'application; dans ce cas, tu peux ne donner que le "name"; l'ID généré sera son client_id (pour l'authorization endpoint et le token endpoint).
> Il faut toujours demander obligatoirement le scope "openid" (on lèvera sûrement la restriction plus tard) au minimum, et les seuls scopes existants sont les scopes d'OpenID Connect, et un scope "datacore" (note: l'introspection endpoint ne devrait te renvoyer que le scope "datacore": on filtre selon le dataprovider authentifié).

> On a ajouté un champ sub_groups dans la réponse de l'introspection endpoint qui donne les "groupes" auxquels l'utilisateur ("sub") appartient. Ces groupes sont à la fois les groupes définis dans une organisation, et des groupes "virtuels" définis par types de relations entre individus (identités).
From T. Broyer, December 2013