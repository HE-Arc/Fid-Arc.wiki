# Documentation des endpoints de l'API
Cette page donne une description supplémentaire des principaux endpoints de l'API. La documentation de tous les autres endpoints de l'API se trouve dans le dossier ``Fid-Arc/public/docs``. Plus d'informations [ici](Génération-automatique-de-la-documentation).

Dans chacunes des requetes faites à l'API, il ne faut pas oublier de préciser le champs ``Accept : application/json`` dans l'en-tête de la requete afin de bien avoir un résultat au format ``JSON``.
## Token d'accès
Obtention du token d'accès au format json
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/oauth/token
* **Method :** ``POST``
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
    "access_token":"AAAbbb",
    "refresh_token": "aaaBBB"
}
```
* **Response params :**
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
* **Success response :**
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
* **Response params :**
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
* **Response params :**
  * data=[array] : tableau qui contient les données des entreprises
  * company_name=[string] : nom de l'entreprise
  * total_number_of_points=[integer] : nombre total de points de la carte de fidélité
  * current_number_of_points=[integer] : nombre de point actuel sur la carte de fidélité
  * card_color_id=[integer] : id de la couleur de la carte [1 -> red, 2 -> blue, 3-> green, 4 -> yellow, 5 -> black, 6 -> white]

## Information d'un utilisateur
Obtention des informations d'un utilisateur ou d'une entreprise. 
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
  "email_verified_at" : "2019-12-12 11:29:29"
  "created_at" : "2019-12-12 11:29:29",
  "updated_at" : "2019-12-12 11:29:29",
  "roles_names": [
     "client"
  ],
  "company":null
}
```
* **Response params :**
  * id=[integer] : identifiant de l'utilisateur
  * name=[string] : prenom de l'utilisateur
  * lastname=[string] : nom de l'utilisateur
  * email=[string] : email de l'utilisateur
  * email_verified_at=[datetime] : date de verification de l'email
  * created_at=[datetime] : date de création de l'utilisateur
  * updated_at=[datetime] : date de modification de l'utilisateur
  * roles_names=[string] : tableau de rôles de l'utilisateur [company -> pour une entreprise, client -> pour un client]
  * company=[object] : Information de l'entreprise si le client est une entreprise, si le client est un utilisateur retourne ``null``.

## Ajout de points de fidélités
Permet de créer une carte de fidélité entre une entreprise et un client. Si le le lien entre l'entreprise existe déjà, ajoute un point de fidélité de à l'utilisateur. Si l'utilisateur à atteint le nombre de point maximum, son nombre de point est mis à 0 et un flag ``has_reward`` passe à true dans la base de données. Tant que ce flag est à true l'utilisateur ne peut plus incrémenter ces points sur sa carte de fidelité. L'entreprise peut passer le flag a false à l'aide de la méthode API ``userGotHisReward``. Cette méthode ne peut être que par une entreprise connectée.
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/api/addFidelityPoint
* **Method :** ``POST``
* **URL params :**  Aucun
* **Data params :**
   * token=[string] : token d'autentification
   * scanned_user_id=[integer] : id de l'utilisateur scanné.
* **Success response :**
   * Code : 201
   * Information : Ce message survient lorsque l’entreprise scanne pour la première fois un client.
   * Content : 
```json
{
   "status":"The relation between user and company is created.",
   "number_of_points":1
}
```

  * Code : 202
  * Information : Ce message survient lorsque l'entreprise ajoute un point de fidelité en plus a l'utilisateur
  * Content : 
```json
{
   "status":"Number of point is updated.",
   "number_of_points":4
}
```

  * Code : 202
  * Information : Ce message survient quand l'utilisateur à atteint le nombre maximum de point.
  * Content : 
```json
{
   "status":"The user can reclaim his reward.",
   "number_of_points":0
}
```

* **Error response:**
  * Code: 401
  * Information : Message d'erreur lorsqu'un utilisateur est connecté. Il faut une entreprise connecté !
  * Content : 
```json
{ 
   "status":"The user must to be a company."
}
```

   * Code: 401 
   * Content : 
```json
{
   "status":"Please send the correct parameter."
}
```
  
   * Code : 409
   * Information : Message d'erreur quand une entreprise veut ajouter un point à un utilisateur, mais que l'utilisateur est en attente de son cadeau.
   * Content : 
```json
{
  "status":"Impossible to increment user point. The company must notify user claim is reward.", 
  "number_of_points":0
}
```

* **Response params :**
   * status=[string] : message d'information ou d'erreur sur la requete.
   * number_of_points=[integer] : nombre de point de fidelité actuel de l'utilisateur. ``-1`` indique qu'il y a eu une erreur avec la requete. 

## Reception du cadeau par l'utilisateur
Permet à une entreprise autentifié d'indiquer qu'un utilisateur à bien reçu le cadeau qu'il lui était dû après avoir le nombre de point maximum. Renvoie une erreur si la relation entre une entreprise et un client n'existe, si l'utilisateur autentifié est bien une entreprise ou si les paramàtres de la requete ne sont pas corrects.

* **URL :** https://fidarc.srvz-webapp.he-arc.ch/api/userGotHisReward
* **Method :** ``POST``
* **URL params :**  Aucun
* **Data params :**
   * token=[string] : token d'autentification
   * scanned_user_id=[integer] : id de l'utilisateur scanné.
* **Success response :**
   * Code : 202
   * Information : L'entreprise a débloqué le flag qui bloquait l'incrémentation de point de fidelités suplémentaires. 
   * Content : 
```json
{
  "status":"User got his reward."
}
```

* **Error response:**
   * Code : 401
   * Information :  La relation entre l'entreprise et le client n'existe pas.
   * Content : 
```json
{
   "status":"the relation between the user and the company doesn't exist."
} 
```
   * Code : 401
   * Information :  L'utilisateur autentifié n'est pas une entreprise.
   * Content : 
```json
{
   "status":"The user must to be a company."
} 
```
   * Code : 401
   * Information :  Les paramètres de la requete sont incorects
   * Content : 
```json
{
   "status":"Please send the correct parameter."
} 
```

* **Response params :**
  * status=[string] : message d'information ou d'erreur sur la requete.