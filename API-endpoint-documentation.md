# API endpoint documentation
## Get access token
Get the access token for a user.
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/oauth/token
* **URL params :** None
* **Data params :** 
  * grant_type=[string] : type of connection
  * client_id=[integer] : id of the connection client service
  * client_secret=[string] : password of client connection service
  * username=[string] : username of the user
  * password=[string] : password of the user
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
## Get companies informations
Return all companies informations in json format.
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/api/companies
* **Method :** ``GET``
* **URL params :** None
* **Data params :** None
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

* Error response : None

## Get user fidelity cards
Get fidelity cards for a logged user.
* **URL :** https://fidarc.srvz-webapp.he-arc.ch/api/fidelityCards
* **Method :** ``GET``
* **URL params :** None
* **Data params :** 
  * token=[string] 
* **Success response :**
  * Code : 200
  * Content : 