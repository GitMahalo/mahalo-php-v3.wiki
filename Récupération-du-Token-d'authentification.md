# Récupération du Token d'authentification

## Paramètres d'entrée
**bearerToken** : Votre bearer token, il est permanent et vous est communiqué par Opper sur demande auprès de notre support

Il faut aussi ajouter obligatoirement dans le Header : _'Authorization: Basic YWJvd2ViOg=='_

## En sortie
On récupère le token. Il permet d'utiliser l’authentification bearer token pour les autres appels WS.

## Exemple d'appel
Cf le fichier [resttbs.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/resttbs.php) la méthode **getToken**