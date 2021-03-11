# Informations sur une facture

## Affichage au format pdf
_getFacturePdf.php_ : exemple pour voir la facture au format pdf en fonction d'une **refFacture**

## Recherche d'une facture
### Numéro de commande (**noCommande**)
_getFactureByNoCommande.php_ : exemple pour rechercher une facture en fonction du numéro de commande (**noCommande**). Dans un premier temps, il faut récupérer tous les abonnements liés à ce numéro de commande qui permet de récupérer la **refFacture**.

Remarque, il n'est pas possible de récupérer les lignes de facture en fonction de : **noCommande**.