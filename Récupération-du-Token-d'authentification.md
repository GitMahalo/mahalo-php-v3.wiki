# Récupération du Token d'authentification

## URL d'appel 
En preprod : l'url d'appel du token d'authentification est : https://portal-preprod.mahalo-app.io/oauth/token 

En prod : l'url d'appel du token d'authentification est : https://portal.mahalo-app.io/oauth/token

## Paramètres d'entrée
**username** : votre login (par exemple : admin.webservices@XXXX.com)

**password** : votre mot de passe

Il faut aussi ajouter obligatoirement dans le Header : _'Authorization: Basic YWJvd2ViOg=='_

## En sortie
On récupère le token. Il permet d'utiliser l’authentification bearer token pour les autres appels WS.

## Exemple d'appel
Cf le fichier [resttbs.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/resttbs.php) la méthode **getToken**