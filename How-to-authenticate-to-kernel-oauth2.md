## Introduction
reference : Atol worskhop slides https://docs.google.com/presentation/d/1v3bFXRlW4xQ6nFv99eV9e6BhIx3i6T0sDBcqR9Pq3tw/edit#slide=id.ge7563015_121


## How to get an access token manually
(from tbroyer mail answer to agiraudon, TODO translate & clean)

Je pourrais créer des access tokens "à la main" pour les tests (et qui n'expirent jamais, par exemple), mais je pense que le mieux serait de les générer à l'aide du Service Provider que je vous avais créé. À savoir:

    ouvrir https://oasis-demo.atolcd.com/a/auth?response_type=code&client_id=29ef97c0-bb33-4f96-be22-3fd480e05d5f&scope=openid%20datacore&redirect_uri=http://example.net dans un navigateur, s'authentifier et autoriser l'accès au besoin, et récupérer le "code=" dans l'URL vers laquelle OASIS redirige
    Faire une requête vers /a/token pour échanger le code contre un token, e.g.
    curl --include --basic --user 29ef97c0-bb33-4f96-be22-3fd480e05d5f:password \
         --data-urlencode grant_type=authorization_code                         \
         --data-urlencode redirect_uri=http://example.net                       \
         --data-urlencode client_id=29ef97c0-bb33-4f96-be22-3fd480e05d5f        \
         --data-urlencode code=${code}                                          \
         https://oasis-demo.atolcd.com/a/token

Note: redirect_uri doit être strictement identique dans les 2 requêtes; et le code retourné par la première requête n'est valide que pendant 1 minute. L'access token est ensuite valide pendant 1 heure.

Retour (repris de la présentation Auth sept workshop google doc) :

    {
       "active": true, // is valid
       "sub": "113945685385052458154", // user id
       "sub_groups" : ..., // (organization and user ?) groups NOT YET
       "aud": "s6BhdRkqt3",
       "iat": 1370271794, // creation date, convert it on http://www.unixtime.fr
       "exp": 1370275694, // expires, convert it on http://www.unixtime.fr
       "scope": "openid profile",
       "client_id": "s6BhdRkqt3", // application
       "token_type": "s6BhdRkqt3",
    }


## How to refresh an (expirable, not expired) access token
(from tbroyer mail answer to agiraudon, TODO translate & clean)
Vous pouvez demander un refresh token avec le scope "offline_access", ça simplifie la récupération d'un nouvel access token une fois le premier expiré:

    curl --include --basic --user 29ef97c0-bb33-4f96-be22-3fd480e05d5f:password \
         --data-urlencode grant_type=refresh_token                              \
         --data-urlencode refresh_token=${refresh_token}                        \
         https://oasis-demo.atolcd.com/a/token

Ça permet aussi de demander des access tokens avec moins de "scopes" que l'access token initial (e.g. sans "datacore"):

    curl --include --basic --user 29ef97c0-bb33-4f96-be22-3fd480e05d5f:password \
         --data-urlencode grant_type=refresh_token                              \
         --data-urlencode refresh_token=${refresh_token}                        \
         --data-urlencode scope=openid                                          \
         https://oasis-demo.atolcd.com/a/token

## Response from introspection endpoint (with sub_groups)

{ \
    "active": true, \
    "exp": 1389630073, \
    "iat": 1389626473, \
    "scope": "datacore", \
    "client_id": "29ef97c0-bb33-4f96-be22-3fd480e05d5f", \
    "sub": "bb6ef3d9-a2b2-47d8-92ac-a59001e45ed3", \
    "token_type": "Bearer", \
    "sub_groups": [ \
        "ec6452d5-d852-4f76-a82a-3bd67d748ddd" \
    ] \
} \

## Tools
Postman / request manager (POST&GET) via Google Chrome (extension) : https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm
RequestBin / if you need to get the result of a webhook or oauth2 request : http://requestb.in/