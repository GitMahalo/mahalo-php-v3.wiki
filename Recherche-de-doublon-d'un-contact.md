# Recherche de doublon d'un contact

Il existe 2 façons de rechercher un contact en doublon :
- en utilisant les filtres
- via un appel WS 

## Recherche de doublon à l'aide des filtres
Il est possible de rechercher les contacts en faisant une recherche de client avec différents critères (**nom**, **prenom**, **email**, **cp**, ...). cf [rechercheClientCriteresMultiples.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/client/rechercheClientCriteresMultiples.php)

## Recherche de doublon via un appel WS
[listeClientsEnDoublon.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/client/listeClientsEnDoublon.php) : exemple pour rechercher une liste de contact en doublon en fonction des critères de doublon définis sur la société. 

En paramètre d'entrée la **refSociete** et le **contact** sont obligatoires. Dans **contact**, il faut y mettre les valeurs qui seront testées.

En retour :
- soit on récupère une liste vide donc pas de correspondance.
- soit on a une liste avec 1 seule résultat qui probablement correspond au contact passé en paramètre. 
- soit on a une liste avec plusieurs résultats et donc il n'est pas possible de déterminer lequel est le bon.
