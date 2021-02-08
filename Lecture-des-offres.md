# Dossier 'tarif'
Partie donnant des exemples pour la création d'un abonnement et d'un article libre (AL), et pour la consultation d'une offre et la recherche d'un abonnement en fonction d'un ou plusieurs critères.

## Création d'une offre
L'exemple _creationTarif.php_ donne 2 exemples de création d'une offre.
Les principaux champs à compléter sont : 
- **refSociete** : Obligatoire
- **codeTarif** : Code technique du tarif - Il doit être unique
- **desiTarif** : Désignation de l'offre
- **type** : 0 pour un AL, 1 pour un abonnement
- **codeTva** : Code de la tva
- **arrondiTtc** : Arrondir sur TVA ou non => 1 par défaut
- **montantTtc** : Montant Ttc
- **servir** : Nombre d'exemplaire à servir
- **familleTarif** : Famille du tarif

## Consultation d'une offre
Pour rechercher une offre, il est possible de filtrer sur différents critères : **codeTarif**, **refTarif** (cf _rechercheTarif.php_), **refTitre**, **montantTtc**.
Dans _listeTarifs.php_, on a un exemple qui permet de récupérer les offres ayant pour origine de reabonnement (**pc2.paramCs1.refCs** = 506) **libelleCs2**= 'XXX'

