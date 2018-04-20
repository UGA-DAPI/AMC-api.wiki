# AMC API

- Dans ce doc l'url de l'API est http://amc-api.fr/V1, c'est purement indicatif mais l'attribut V1 devrait être présent. Cet attribut permettra de changer de version si on le souhaite (V2) sans casser la compatibilité descendante.
- Toutes les transactions sont faites en POST. On ne peut donc pas se baser sur la méthode pour déterminer l'action
  - habituellement une API REST se comporte comme suit :
    - [GET] /user -> retourne tous les utilisateurs
    - [GET] /user/{id} -> retourne un utilisateur
    - [POST] /user -> créé un nouvel utilisatuer
    - [PUT] /user/{id} -> met à jour un utilisateur
    - [DELETE] /user/{id} -> supprime un utilisateur
    - le choix du pluriel (users) vs (user) singulier est un débat houleux...
- Il faudra donc être explicite dans l'url appelée

> une clée globale doit être renseignée dans les settings du plugin mooodle pour le premier echange avec l'API (création de la structure sur l'API)
> la clé apikey est envoyée dans tous les échanges entre le client et l'API. Cette clé équivaut à l'ID du quiz et assure que la transaction provient d'une source vérifiée.

### Valeurs de retours

- status : 400, 401, 404, 200
- message : un message internationalisé OU un message success/error -> la partie affichage à l'utilisateur moodle se fait côté moodle...
- errors : un array de message d'erreurs... en anglais... ou internationalisés (je ne suis pas sur de l'utilité de ce paramètre de retour... à voir)
- data : [OPTIONNEL] un array de données si besoin

> les fichiers envoyés à l'API sont systématiquements encodés en base64

### AMCQUIZ

#### Actions moodle : ajout d'une instance / changement dans les settings de l'instance / suppression d'une instance

- Ajout d'une instance X
  - url : http://amc-api.fr/quiz/add
  - parameters : [apikey]
  - action de l'API : créé l'arborescence de base d'un projet AMC et créé le lien entre le dossier et la clée
  - return : JSON[status, message, errors]
- Changement dans les settings de l'instance (appelé uniquement si un fichier latex est choisi dans l'interface moodle ? si oui cette action devrait appeler l'url http://amc-api.fr/quiz/upload/latex)
  - url : http://amc-api.fr/quiz/upload/latex X
  - parameters : [apikey, file]
  - action de l'API : met à jour les informations... cela dit à ce moment là je ne vois que le fichier latex de définition du quiz qui peut être interressant
  - return : JSON[status, message, errors]
- Suppression d'une instance x
  - url : http://amc-api.fr/quiz/delete
  - parameters : [apikey]
  - action de l'API : supprime le dossier correspondant
  - return : JSON[status, message, errors]
- Upload du fichier latex (doublon)
  - url : http://amc-api.fr/quiz/upload/latex
  - parameters : [apikey, file]
  - action de l'API : decode le fichier et l'enregistre dans le bon dossier
  - return : JSON[status, message, errors]

#### Actions moodle : générer les documents / récupérer les documents / récupérer le fichier latex

- Création des documents depuis zip X
  - url : http://amc-api.fr/document/from/zip
  - parameters : [apikey, zipfile]
  - action de l'API : décompresse le fichier zip reçu (le zip contient un fichier latex + des média si nécessaire), créé les documents (sujet / catalogue / correction)
  - return : JSON[status, message, errors]
- Création des documents depuis fichier latex uniquement X
  - url : http://amc-api.fr/document/from/latex
  - parameters : [apikey], [nb_version]
  - action de l'API : créé les documents (sujet / catalogue / correction) à partir du fichier latex (si défini dans les settings ce fichier à été envoyé à l'API lors de l'update / création de l'instance) 
  - return : JSON[status, message, errors]
- Récupération des documents X
  - url : http://amc-api.fr/document/
  - parameters : [apikey]
  - action de l'API : décompresse le fichier reçu (le zip contient un fichier latex + des média si nécessaire), créé les documents (sujet / catalogue / correction)
  - return : JSON[status, message, data]
  - data : {
    'subject' : 'url to subject file',
    'catalog' : 'url to catalog file',
    'correction' : 'url to correction file'
    }
- Récupération du fichier de définition latex (prepare-source.tex) ? X
  - url : http://amc-api.fr/latex/
  - parameters : [apikey]
  - action de l'API : retourne l'url vers le fichier de définition latex
  - return : JSON[status, message, errors, data]
  - data : 'url to latex file'

#### Actions moodle : upload des copies / suppression de toutes les copies / suppression des copies non reconnues / suppression d'une copie non reconnue

- Upload des copies	

  - url : http://amc-api.fr/sheet/upload X
  - parameters : [apikey, sheets]
  - action de l'API : récupère le fichier et.... 
  - return : JSON[status, message, errors]

- Suppression de toutes les copies X

  - url : http://amc-api.fr/sheet/delete
  - parameters : [apikey]
  - action de l'API : supprime toutes les copies
  - return : JSON[status, message, errors]

- Suppression des copies non reconnues

  - url : http://amc-api.fr/sheet/delete/unknown
  - parameters : [apikey]
  - action de l'API : supprime toutes les copies non reconnues
  - return : JSON[status, message, errors]

- Suppression des copies non reconnues avec étudiant X

  - url : http://amc-api.fr/sheet/delete/unknown/student

  - parameters : [apikey, studentnumber]

  - action de l'API : supprime une copie non reconnue... discrimination par student number ? numéro de copie ? modifier le paramètre en fonction

  - return : JSON[status, message, errors]

    Récupérer les copies	 X

  - url : http://amc-api.fr/sheet/

  - parameters : [apikey]

  - action de l'API : récupère les informations sur les copies uploadées

  - return : JSON[status, message, errors, data]

  - data : {
    'recognized' : number
    'unrecognized': [
    	'url1', 'url2', 'url3' ...
    ]
    }

#### Actions moodle : Association tous / Association un étudiant

- Association tous

  - url : http://amc-api.fr/association/associate/all
  - parameters : [apikey][student_list]
  - action de l'API : associe tous les étudiants / copies
  - return : JSON[status, message, errors]

- Association un étudiant (association manuelle)

  - url : http://amc-api.fr/association/associate/one
  - parameters : [apikey, filecode, idnumber]
  - action de l'API : associe tous les étudiants / copies
  - return : JSON[status, message, errors]

- Voir les associations

  - url : http://amc-api.fr/association/

    - parameters : [apikey]
    - action de l'API : récupère les informations sur les association
    - return : JSON[status, message, errors, data]
      data : [		
      {
      	"url":"captionurl (image du nom)",
      	"idnumber":"lksjfdljsfd",
      	"type":"auto/manual/none"
      },
      ...

    ]

#### Actions moodle : Notation / Notation récupérer les fichiers / Notation récupérer les statistiques

- Noter les copies (ici il faudrait peut-être passer les paramètres pour le calcul des notes?) X
  - url : http://amc-api.fr/grading/grade
  - parameters : [apikey][note–max][arrondi][granularity]
  - action de l'API : lance la commande AMC correspondante
  - return : JSON[status, message, errors]
- Récupérer les fichiers de notation  X
  - url : http://amc-api.fr/grading/
  - parameters : [apikey]
  - action de l'API : renvoie les liens vers les fichiers
  - return : JSON[status, message, errors, data]
  - data : {
    'csv' : 'url vers le fichier csv',
    'ods' : 'url vers le fichier ods',
    'apogee' : 'url vers le fichier apogee'
    }
- Récupérer les stats X
  - url : http://amc-api.fr/grading/stats
  - parameters : [apikey]
  - action de l'API : calcule les statistiques sur les résultats
  - return : JSON[status, message, errors, data]
  - data : {
    'workforce' : number of students,
    'mean' : mean of notes,
    'median' : notes median,
    'mode' : notes mode, (?)
    'range' : 'note la plus basse - note la plus haute'
    }

#### Actions moodle : Correction / Correction lien vers le fichier des corrections /  Correction liste des corrections

- Corriger les copies

  - url : http://amc-api.fr/annotation/annotate
  - parameters : [apikey]
  - action de l'API : lance la commande AMC correspondante
  - return : JSON[status, message, errors]

- Lien vers le fichier des corrections X

  - url : http://amc-api.fr/annotation/pdf
  - parameters : [apikey]
  - action de l'API : retourne le lien vers le fichier PDF contenant toutes les corrections
  - return : JSON[status, message, errors, data]
  - data : 'url vers le fichier PDF'

- Liste des corrections X

  - url : http://amc-api.fr/annotation/

  - parameters : [apikey]

  - action de l'API : retourne toutes les copies (si associées) OU les captions (si non associé)

  - return : JSON[status, message, errors, data]

  - data : [

    {
    	"url":"url copie PDf OU captionurl (image du nom)",
    	"filename": "xxx || copynumber_copyversion", //(copynumber_copyversion essentiel si pas de users = mode noenrol)
    	"idnumber":"lksjfdljsfd", //(vide si pas de users = mode noenrol)
    	"type":"auto/manual/none"
    }

  ]

#### MISC

=> get_amcquiz_latex_file

- modification des settings du quiz (mod_form.php). J'ai sélectionné uselatexfile mais je n'ai pas associé de fichier...
  -> si je suis dans le cas où je créé une instance le fichier doit être présent
  -> si je suis dans le cas où j'update une instance le fichier doit être présent si aucun fichier de définition du quiz (ie preapre-source.tex) existe côté API
  -> d'où le besoin d'avoir une méthode qui vérifie si un fichier existe pour un quiz donné
  - url : http://amc-api.fr/quiz/latex
  - parameters : [apikey]
  - action de l'API : cherche le fichier latex de définition du quiz (ie prepare-source.tex) 
  - return : JSON[status, message, errors, data]
    data : {		
    'url': 'url vers le fichier' / '' si non trouvé 
    }












