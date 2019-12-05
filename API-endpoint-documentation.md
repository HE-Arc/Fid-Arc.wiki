# Documentation des endpoints de l'API
## Token d'accès
Obtention du token d'accès au format json
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/oauth/token
* **URL params :** Aucun
* **Data params :** 
  * grant_type=[string] : type de connexion
  * client_id=[integer] : id de connexion du service client
  * client_secret=[string] : mot de passe du service client
  * username=[string] : nom d'utilisateur
  * password=[string] : mot de passe de l'utilisateur
* **Success response :** 
  * Code : 200
  * Content : 
```json
{
    "token_type": "Bearer",
    "expires_in": 31622400,
    "access_token":AAAbbb",
    "refresh_token": "aaaBBB"
}
```
* **Response params : **
  * token_type=[string] : type du token
  * expires_in=[timestamp] : date d'expiration du token
  * access_token=[string] : token d'accès client
  * refresh_token=[string] : token de rafraichissement client

## Informations entreprises
Obtentions de toutes les informations entreprises au format json
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/api/companies
* **Method :** ``POST``
* **URL params :** Aucun
* **Data params :** Aucun
* **Success response : **
  * Code: 200
  * Content: 
```json
{
    "data": [
        {
            "company_name": "Bosco, Herzog and Lowe",
            "company_description": "Gryphon, before Alice could not even get her head on her lap as if he had taken his watch out of.",
            "latitude": "46.9938050",
            "longitude": "6.9315520"
        },
        {
            "company_name": "Bogan, Schiller and Miller",
            "company_description": "How queer everything is queer to-day.' Just then she had but to get through was more and more.",
            "latitude": "47.0184040",
            "longitude": "6.9310230"
        }]
}
```
* **Response params : **
  * data=[array] : tableau contenant les données des entrepises
  * company_name=[string] : nom de l'entreprise
  * company_description=[string] : description de l'entreprise
  * latitude=[double] : latitude de l'entreprise
  * longitude=[double] : longitude de l'entreprise

## Cartes de fidélités d'un utilisateur
Obetention des cartes de fidelités pour un utilisateur connectés
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/api/fidelityCards
* **Method :** ``GET``
* **URL params :** Aucun
* **Data params :** 
  * token=[string] 
* **Success response :**
  * Code : 200
  * Content : 
```json
{
    "data": [
        {
            "company_name": "Bosco, Herzog and Lowe",
            "message_to_user": "This is a great company ! ",
            "total_number_of_points" : 3,
            "current_number_of_points" : 0,
            "card_color_id" : 6
        },
        {
            "company_name": "Bogan, Schiller and Miller",
            "message_to_user": "Thanks you for your fidelity !",
            "total_number_of_points" : 5,
            "current_number_of_points" : 2,
            "card_color_id" : 4
        }]
}
```
* **Response params : **
  * data=[array] : tableau qui contient les données des entreprises
  * company_name=[string] : nom de l'entreprise
  * total_number_of_points=[integer] : nombre total de points de la carte de fidélité
  * current_number_of_points=[integer] : nombre de point actuel sur la carte de fidélité
  * card_color_id=[integer] : id de la couleur de la carte [1 -> red, 2 -> blue, 3-> green, 4 -> yellow, 5 -> black, 6 -> white]

## Information d'un utilisateur
Obtention des informations d'un utilisateur.
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/api/user
* **Method :** ``GET``
* **URL params :** Aucun
* **Data params :** 
  * token=[string] : token de d'autentification
* **Success response :**
  * Code : 200
  * Content : 
```json
{
  "id": 2,
  "name": "John",
  "lastname": "Rambo",
  "email": "john@rambo.com",
  "roles_names": "client"
}
```
* **Response params**
  * id=[integer] : identifiant de l'utilisateur
  * name=[string] : prenom de l'utilisateur
  * lastname=[string] : nom de l'utilisateur
  * email=[string] : email de l'utilisateur
  * roles_names=[string] : role de l'utilisateur [company -> pour une entreprise, client -> pour un client]
## Ajout de points de fidélités
Permet de créer une carte de fidélité entre une entreprise et un client. Si le le lien existe déjà ajoute un point de fidélité. 