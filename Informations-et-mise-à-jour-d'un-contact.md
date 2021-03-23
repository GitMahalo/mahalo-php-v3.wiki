# Dossier 'client' 
Partie donnant des exemples pour la création, modification ou consultation d'un contact.

### Recherche de contacts
_getClient.php_ : exemple d'une recherche en fonction du **codeClient**

_getClientCreatedToday.php_  : exemple pour récupérer les clients créés aujourd'hui depuis minuit

_rechercheClient.php_ : exemples de recherche de client en fonction d'un seul critère (**email**, **téléphone**, **portable**, **ancienCode**, **creation**)

_rechercheClientCriteresMultiples.php_ : exemples de recherche de client en fonction de plusieurs critères

_rechercheClientEnFonctionDuType.php_ : exemples de recherche en fonction du type de client **typeClient** (type 0 : client - 1 : tiers - 2 : payé par)

_Remarque _: pour la recherche avec le critère **creation**, il faut préciser la table car il peut y avoir confusion. Ainsi ca peut être : **adr.creation** pour une recherche sur la table des adresses, ou **c.creation** pour une recherche sur la table des clients.

### Création d'un contact
_creationClient.php_ : création d'un contact de type 'client'

_creationClientPayePar.php_ : création d'un contact de type 'payé par' (le code client du tiers **codeTiers** est obligatoire)

_creationClientTiers.php_ : création d'un contact de type 'tiers'


### Mise à jour d'un contact
Dans ce cas, on fait un appel PATCH avec **CodeClient** obligatoire et on ajoute uniquement les données qu'on veut modifier.

_majMdpClient.php_ : modification du mot de passe du contact

_modificationClient.php_ : exemple de donnée d'un contact qu'on peut modifier

_majTypeClient.php_ : exemples de modification du type client (client de type 'normal' devient client 'tiers' et client de type 'normal' devient client 'payé par'). Pour ce dernier cas, le champs **codeTiers** est obligatoire pour associé le contact tiers au contact payé par.


### Optin
_creationOptinClient.php_ : exemple pour créer un optin **refOptin** sur un contact

_getOptinClient.php_ : exemple pour récupérer la liste des optins d'un contact

