# Informations sur une facture (Dossier '[facture](https://github.com/GitMahalo/mahalo-php-v3/tree/master/facture)')

## Affichage de la facture au format pdf
[getFacturePdf.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/facture/getFacturePdf.php) : exemple pour voir la facture au format pdf en fonction d'une **refFacture**

Dans ce cas dans le Header de l'appel WS, il faut mettre : 'Accept: application/pdf' (cf [resttbs.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/resttbs.php méthode _callApiGetTypePdf_)

## Données de la facture au format json
[getFacture.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/facture/getFacture.php) : exemple pour voir les données de la facture en fonction d'une **refFacture**

Dans ce cas dans le Header de l'appel WS, il faut mettre : 'Accept: application/json' (cf [resttbs.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/resttbs.php méthode _callApiGet_)

## Recherche d'une facture
### Numéro de commande (**noCommande**)
[getFactureByNoCommande.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/facture/getFactureByNoCommande.php) : exemple pour rechercher une facture en fonction du numéro de commande (**noCommande**). Dans un premier temps, il faut récupérer tous les abonnements liés à ce numéro de commande qui permet de récupérer la **refFacture**.

Remarque, il n'est pas possible de récupérer les lignes de facture en fonction de : **noCommande**.