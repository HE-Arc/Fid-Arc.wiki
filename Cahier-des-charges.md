# Cahier des charges - App Web et Android

## Description

Le but est de réalisé une application permettant de faciliter la création de programme de fidélité pour les PME tout en limitant l'impression de cartes de fidélité. L'application offrirait 2 angles différents, l'un axé pour les entreprises et l'autres pour les clients. Le but ici est aussi de limité le nombre d'inscription qu'un client aura besoin de faire en limitant son identifiant à quelque chose d'unique qui l'identifierai auprès de touts les partenaires.

Les entreprises et client disposerait d'une application Android, elle permettrai au client d'avoir leur id et les détails des différents programmes de fidélité ainsi que la possibilité de trouver sur une carte intéractive la position des entreprises participantes. Pour les entreprises elle permetrait de consulter leur base de client et de scanner l'id des clients, afin d'incrémenter leur compteur de "points", soit en inscrivant de le montant, soit en incrémentant automatiquement. Les entreprises auraient aussi accès à une interface de gestion plus complètes sur leur site web avec la possibilité d'envoyer des mails au clients qui en aurait fait la demande (mise à jour des produits d'une petite épicerie en vrac, retour de stock, remerciements, etc...)

## Détails des tâches

### Web
#### Objectifs principaux
- Système de compte pour les utilisateurs
    - Inscription
    - Connexion
    - Visualisation de ses cartes de fidélité

- Système de compte pour les entreprises
    - Inscription (préciser la localisation)
    - Connexion

- Interface de gestion pour les entreprises
    - Liste de clients
    - Envoi de mail

#### Objectifs secondaires
- Système de payement pour les comptes entreprises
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