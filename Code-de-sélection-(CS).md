# Dossier '[codeSelection](https://github.com/GitMahalo/mahalo-php-v3/tree/master/codeSelection)' et '[aidesaisie](https://github.com/GitMahalo/mahalo-php-v3/tree/master/aidesaisie)'

**CS** = code de sélection

## Ensemble des CS disponibles
[getAideSaisie.php](https://github.com/GitMahalo/mahalo-php-v3/tree/master/aidesaisie/getAideSaisie.php) : exemple pour voir la liste complète des CS disponibles sur un éditeur.

## Lecture des CS
[getCodeSelection.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/codeSelection/getCodeSelection.php) : exemple d'appel WS pour récupérer les CS d'un client (**codeClient**).

Le champs **crm** : 
- 0 : par défaut, les CS ne font pas partie de la liste CRM
- 1 : les CS font partie de la liste CRM 

Si on veut la liste de tous les CS d'un client, il faut faire 2 appels WS l'un avec CRM = 0 et l'autre avec CRM = 1.


## Mise à jour et création d'un CS
[createCodeSelection.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/codeSelection/createCodeSelection.php) : exemple pour la mise à jour d'un CS.
Attention, ce WS annule et remplace les CS déjà présents. Il faut donc au préalable faire une lecture de tous les CS du client et repasser toute la liste. Les CS manquants seront supprimés pour le client.
