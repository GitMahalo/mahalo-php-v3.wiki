## Dossier 'client' 
Partie donnant des exemples pour la création, modification ou consultation d'un contact.
### Recherche de contacts
getClient.php : exemple d'une recherche en fonction du codeClient
getClientCreatedToday.php  : exemple pour récupérer les clients créés aujourd'hui depuis minuit
rechercheClient.php : exemples de recherche de client en fonction d'un seul critère (email, téléphone, portable, ancienCode)
rechercheClientCriteresMultiples.php : exemples de recherche de client en fonction de plusieurs critères 
rechercheClientEnFonctionDuType.php : exemples de recherche en fonction du type de client (type 0 : client - 1 : tiers - 2 : payé par)

### Création d'un contact
creationClient.php : création d'un contact de type 'client'
creationClientPayePar.php : création d'un contact de type 'payé par' (le code client du tiers est obligatoire)
creationClientTiers.php : création d'un contact de type 'tiers'

### Mise à jour d'un contact
Dans ces cas, le CodeClient est obligatoire et on ajoute uniquement des données qu'on veut modifier
majMdpClient.php : modification du mot de passe du contact
modificationClient.php : exemple de donnée d'un contact qu'on peut modifier

### Optin
creationOptinClient.php : exemple pour créer un optin sur un contact
getOptinClient.php : exemple pour récupérer la liste des optins d'un contact

