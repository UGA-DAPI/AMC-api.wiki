# AMC API

- Dans ce doc l'url de l'API est http://amc-api.fr/V1, c'est purement indicatif mais l'attribut V1 devrait être présent. Cet attribut permettra de changer de version si on le souhaite (V2) sans casser la compatibilité descendante.
- Toutes les transactions sont faites en POST. On ne peut donc pas se baser sur la méthode pour déterminer l'action
 

> une clée globale doit être renseignée dans les settings du plugin mooodle pour le premier echange avec l'API (création de la structure sur l'API)
> la clé apikey est envoyée dans tous les échanges entre le client et l'API. Cette clé équivaut à l'ID du quiz et assure que la transaction provient d'une source vérifiée.

### Valeurs de retours

- status : 400, 401, 404, 200...
- message : success | error
- errors : un array de message d'erreurs en anglais (la cible de ces messages est le développeur ou administrateur)
- data : [OPTIONNEL] array de données à renvoyer au client

> les fichiers envoyés à l'API sont systématiquements encodés en base64

### AMCQUIZ

#### Actions moodle : ajout d'une instance / changement dans les settings de l'instance / suppression d'une instance

- Ajout d'une instance
  - url : http://amc-api.fr/quiz/add
  - parameters : [globalkey, apikey]
  - action de l'API : créé l'arborescence de base d'un projet AMC et créé le lien entre le dossier et la clée
  - return : JSON[status, message, errors]
- Changement dans les settings de l'instance
  - url : http://amc-api.fr/quiz/upload/latex
  - parameters : [apikey, file]
  - action de l'API : met à jour les informations... cela dit à ce moment là je ne vois que le fichier latex de définition du quiz qui peut être interressant
  - return : JSON[status, message, errors]
- Suppression d'une instance
  - url : http://amc-api.fr/quiz/delete
  - parameters : [apikey, force]
  - action de l'API : supprime le dossier correspondant
  - return : JSON[status, message, errors]
- Upload du fichier zip
  - url : http://amc-api.fr/quiz/upload/zip
  - parameters : [apikey, file]
  - action de l'API : decode le fichier et l'enregistre dans le bon dossier
  - return : JSON[status, message, errors]

#### Actions moodle : générer les documents / récupérer les documents / récupérer le fichier latex

- Création des documents 
  - url : http://amc-api.fr/document/generate
  - parameters : [apikey, force]
  - action de l'API : créé les documents (sujet / catalogue / correction / zip) à partir du fichier latex (si défini dans les settings ce fichier à été envoyé à l'API lors de l'update / création de l'instance) 
  - return : JSON[status, message, errors]
- Récupération des documents
  - url : http://amc-api.fr/document/
  - parameters : [apikey]
  - action de l'API : renvoie les liens d'action pour visualiser les documents
  - return : JSON[status, message, data]
  - data : ```{
    'question' : 'action url to subject file',
    'catalog' : 'action url to catalog file',
    'solution' : 'action url to correction file'
    'zip' : 'action url to zip file'
    }```
- Récupération du fichier de définition latex (prepare-source.tex) ?
  - url : http://amc-api.fr/document/latex/
  - parameters : [apikey]
  - action de l'API : retourne l'url vers le fichier de définition latex
  - return : JSON[status, message, errors, data]
  - data : 'url to latex file'

#### Actions moodle : upload des copies / suppression de toutes les copies / suppression des copies non reconnues / suppression d'une copie non reconnue

- Upload des copies
  - url : http://amc-api.fr/sheet/upload
  - parameters : [apikey, sheets, return_url]
  - action de l'API : récupère le fichier et.... 
  - return : JSON[status, message, errors]

- Suppression de toutes les copies

  - url : http://amc-api.fr/sheet/delete
  - parameters : [apikey]
  - action de l'API : supprime toutes les copies
  - return : JSON[status, message, errors]

- Suppression des copies non reconnues

  - url : http://amc-api.fr/sheet/delete/unknown
  - parameters : [apikey]
  - action de l'API : supprime toutes les copies non reconnues
  - return : JSON[status, message, errors]

- Suppression des copies non reconnues avec étudiant

  - url : http://amc-api.fr/sheet/delete/unknown/sheet

  - parameters : [apikey, filecode]

  - action de l'API : supprime une copie non reconnue... discrimination par  numéro de copie  modifier le paramètre en fonction

  - return : JSON[status, message, errors]

- Récupérer les copies

  - url : http://amc-api.fr/sheet/

  - parameters : [apikey]

  - action de l'API : récupère les informations sur les copies uploadées

  - return : JSON[status, message, errors, data]

  - data : ```{
    'recognized' : number
    'unrecognized': [
    	'filecode1':'url1', 'filecode2':'url2', 'filecode3':'url3' ... ...
    ]
    }```

#### Actions moodle : Association tous / Association un étudiant

- Association tous

  - url : http://amc-api.fr/association/associate/all
  - parameters : [apikey, students]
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
      data : ```[		
      {
      	"url":"captionurl (image du nom)",
        "filecode":"1_2",
      	"idnumber":"lksjfdljsfd",
      	"type":"auto/manual/none"
      },
      ...

    ]```

#### Actions moodle : Notation / Notation récupérer les fichiers / Notation récupérer les statistiques

- Noter les copies
  - url : http://amc-api.fr/grading/grade
  - parameters : [apikey, grademax, graderounding, granularity]
  - action de l'API : lance la commande AMC correspondante
  - return : JSON[status, message, errors]
- Créer les fichiers de notation
  - url : http://amc-api.fr/grading/create
  - parameters : [apikey, export_csv_columns, export_ods_columns]
  - action de l'API : génère les fichiers csv et ods
  - return : JSON[status, message, errors, data]
- Récupérer les fichiers de notation
  - url : http://amc-api.fr/grading/
  - parameters : [apikey]
  - action de l'API : renvoie les liens vers les fichiers
  - return : JSON[status, message, errors, data]
  - data : ```{
    'csv' : 'url d'action vers le fichier csv',
    'ods' : 'url d'action vers le fichier ods'
    }```

- Récupérer la notation au format JSON
  - url : http://amc-api.fr/grading/json
  - parameters : [apikey, export_json_columns]
  - action de l'API : génère les données de notation au format json
  - return : JSON[status, message, errors, data]
  - data : 
```json
[
      {
        "key" : "12345",
        "name" : "Amrco Lopo",
        "copy" : "1_2",
        "total_score": 10
      },
    ...
]
```
- Récupérer les stats
  - url : http://amc-api.fr/grading/stats
  - parameters : [apikey]
  - action de l'API : calcule les statistiques sur les résultats
  - return : JSON[status, message, errors, data]
  - data : ```{
    'workforce' : number of students,
    'mean' : mean of notes,
    'median' : notes median,
    'mode' : notes mode, (?)
    'range' : 'note la plus basse - note la plus haute'
    }```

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

  - data : ```[

    {
    	"url":"url copie PDf OU captionurl (image du nom)",
    	"filename": "xxx || copynumber_copyversion", //(copynumber_copyversion essentiel si pas de users = mode noenrol)
    	"idnumber":"lksjfdljsfd", //(vide si pas de users = mode noenrol)
    	"type":"auto/manual/none"
    }

  ]```

### Servir les fichiers

> à partir d'une url d'action construite dynamiquement on permet au client de télécharger certains fichiers

  - url : /download/{path} où path est construit dynamiquement

  - parameters : [apikey]

  - action de l'API : retourne le fichier demandé dans le header de la réponse (attachment)

  - return : JSON[status, message, errors]

> pour récupérer les images (miniatures des noms par exemple)
  - url : /image/{apikey}/{filneame.jpg} 

  - action de l'API : génère le lien vers le fichier

  - return : JSON[status, message, errors, data]

  - data : le lien vers l'image demandée










