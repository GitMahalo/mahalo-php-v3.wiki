# Dossier 'Adresse'


## Lecture des adresses d'un contact
_getAdressesNonPrincipales.php_ : exemple pour récupérer les adresses non principales d'un contact en fonction du **codeClient** (Obligatoire)
Il existe différents type d'adresse (**typeAdresse**) :
- 1 : adresse de livraison
- 2 : adresse de relance
- 3 : adresse de facturation
- 4 : adresse de vacances
- 5 : adresse ponctuelle

### Remarque
Lorsqu'on crée une commande via les WS avec **typeAdresseLiv** = 5 (c'est à dire une nouvelle adresse de livraison temporaire), cette adresse n'est pas visible dans la liste adresse ci-dessus.

## Mise à jour d'une adresse
_majAdresse.php_ : Exemple pour la mise à jour d'une adresse non principale.

majAdresseTemporaireLiv.php : Exemple pour la mise à jour d'une adresse qui a été crée lors d'une commande avec **typeAdresseLiv** = 5