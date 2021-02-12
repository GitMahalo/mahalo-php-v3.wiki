# Dossier 'Cartebancaire'

## Création d'une carte bancaire
_creationCarteBancaire.php_ : exemple d'appel WS pour la création d'une carte bancaire avec comme champs à renseigner :
- **token** : Obligatoire
- **dateVal** : date d'expiration de la cb au format 'yyMM' (Obligatoire pour les traitements de relance de CB expirés, et Obligatoire pour l'utilisation de Paybox)
- **firstNumbers** : premiers chiffres d'une cb
- **lastNumbers** : derniers chiffres d'une cb
- **titulaire** : nom prénom du titulaire de la cb
- **refPrestataire** : Référence du prestataire de paiement, si non présent, le prestataire sera déduit du paramétrage de la société
- **cbCode** : donnée obligatoire pour Paybox et correspond à la référence abonnée

## Modification d'une carte bancaire
_updateCarteBancaire.php_ : exemple d'appel WS pour la modification d'une carte bancaire. Il est possible de modifier les champs ci-dessus et la mise à jour d'une carte bancaire se fait sur la valeur : **cbCode**

## Activation d'une carte bancaire
_activationCarteBancaire.php_ : exemple d'appel WS pour activer une carte bancaire (**cbCode**) au client (**codeClient**).