# Dossier '[abonnement](https://github.com/GitMahalo/mahalo-php-v3/tree/master/abonnement)'
Partie donnant des exemples uniquement pour la lecture d'un abonnement. Pour la création d'un abonnement il faut passer par le WS d'une commande.


## Consultation d'un abonnement
L'exemple dans [listeAbonnement.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/abonnement/listeAbonnement.php) permet de récupérer une liste d'abonnement en fonction de différents critères 
- **codeClient** : codeClient du contact
- **refTitre** : référence du titre
- **dateFinAbonnement** : permet de récupérer les abonnements en fonction de la date de fin

Dans cet exemple, on a : _["dateFinAbonnement" => ["value" => ["2020-09-25",""], "matchMode" => "range"]_ qui signifie qu'on récupère uniquement les abonnements avec une date de fin supérieure à "2020-09-25".


2 cas de recherche lié au **codePrescripteur** dans le fichier [listeAbonnementAvecCodePrescripteur.php](https://github.com/GitMahalo/mahalo-php-v3/blob/master/abonnement/listeAbonnementAvecCodePrescripteur.php) :
- 1er cas : on récupère tous les abonnements dont le **codePrescripteur** = xxx. Il faut passer par le filtre le champ : **codePrescripteur.codeClient**
- 2ieme cas : on récupère une liste d'abonnement dont le **codePrescripteur** = xxx ou le **codeClient** = xxx. Il faut passer directement par les paramètres : **codeClient** = xxx et **withSouscripteur** = 1.
