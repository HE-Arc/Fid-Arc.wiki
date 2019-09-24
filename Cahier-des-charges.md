# Cahier des charges - App Web et Android

## Description

Le but est de réalisé une application permettant de faciliter la création de programme de fidélité pour les PME tout en limitant l'impression de cartes de fidélité. L'application offrirait 2 angles différents, l'un axé pour les entreprises et l'autres pour les clients. Le but ici est aussi de limité le nombre d'inscription qu'un client aura besoin de faire en limitant son identifiant à quelque chose d'unique qui l'identifierai auprès de touts les partenaires.

Les entreprises et client disposerait d'une application Android, elle permettrai au client d'avoir leur id et les détails des différents programmes de fidélité ainsi que la possibilité de trouver sur une carte intéractive la position des entreprises participantes. Pour les entreprises elle permetrait de consulter leur base de client et de scanner l'id des clients, afin d'incrémenter leur compteur de "points", soit en inscrivant le montant, soit en incrémentant automatiquement. Si le client se rend dans un établissement sans avoir de carte de fidelité sur son téléphone et qu'il effectue un scan avec son smartphone la carte est automatiquement ajouté sur son portable.

Les entreprises auraient aussi accès à une interface de gestion plus complètes sur leur site web avec la possibilité d'envoyer des mails au clients qui en aurait fait la demande (mise à jour des produits d'une petite épicerie en vrac, retour de stock, remerciements, etc...). Le client pourrait également consulter ses cartes de fidelité via l'interface web.

## Détails des tâches

### Web
#### Objectifs principaux
- Système de compte pour les utilisateurs
    - Création de l'API
    - Inscription
    - Connexion

- Compte client
    - Visualisation des cartes de fidelité
    - Visualisation des informations personnel

- Système de compte pour les entreprises
    - Création de l'API
    - Inscription 
       - Indication de la localisation de l'entreprise
       - Renseignement des informations à propos de la carte de fidelité (nombre de points maximum, couleur, message personnalisé, etc)
    - Connexion

- Interface de gestion pour les entreprises
    - Envoi de mail
    - Information à propos de l'entreprise

#### Objectifs secondaires
- Système de payement pour les comptes entreprises
- Visualisation de tous les clients abonné à une entreprise
- Ajout de l'autentification/connexion avec Twitter, FaceBook et Google
   - Utilisation de OAuth 2.0
- Ajout d'une photo de profil pour l'entreprise
- Ajout s'une photo de profil pour l'utilisateur
- Visualisation des entreprises sur une carte Google Maps
- Visualisation des dernières entreprises inscrite sur le site
- Visualisation des entreprises avec le plus de scan de carte de fidelité

### Android

- Partie client
    - Détails de compte
    - Carte interactive
    - Écran de connexion et création de compte
- Partie entreprise
    - Scan des clients (NFC ou QRCode)
    - Détails de compte
    - Liste client