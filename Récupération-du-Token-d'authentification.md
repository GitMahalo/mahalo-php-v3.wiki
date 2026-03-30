# Récupération du Token d'authentification

## Information
Il n'est désormais plus nécessaire de récupérer le token d'authentification via la méthode **getToken**
Le bearer Token permanent de votre environnement vous est communiqué par Opper sur demande auprès de notre support

## Paramètres d'entrée
**bearerToken** : Votre bearer token, il est permanent et vous est communiqué par Opper sur demande auprès de notre support

Il faut aussi ajouter obligatoirement dans le Header : _'Authorization: Basic YWJvd2ViOg=='_

## Exemple d'appel
Cf le fichier [resttbs.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/resttbs.php) la méthode **getToken**
-> Cette méthode est désormais deprecated, vous pouvez la remplacer directement par votre bearer token permanent.