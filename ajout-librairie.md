# Introduction
Une librairie peut être installée uniquement pour le développement, pour la production, pour les tests ou pour tous les environnements.
Généralement, en dev et pour les tests on ajouter la version non minifiée de la librairie, et en production on ajouter la version minifiée. 

# Installer la librairie avec JSPM
```bash
$ jspm install npm:gulp # example d'ajout d'un dépôt NPM
$ jspm install github:twbs/bootstrap # example d'ajout d'un dépôt GitHub
$ jspm install iocean:springbok/spingbok-core # example d'ajout d'un dépôt IOcean
```

# Ajouter la librairie à l'environnement de développement
Modifier le fichier ```gulpfile-conf.js```, ajouter le chemin de la librairie non minifiée dans : 
- ```libs.dev.css``` pour une librairie CSS
- ```libs.dev.js``` pour une librairie JS


# Ajouter la librairie à l'environnement de production
Modifier le fichier ```gulpfile-conf.js```, ajouter le chemin de la librairie minifiée dans : 
- ```libs.prod.css``` pour une librairie CSS
- ```libs.prod.js``` pour une librairie JS

# Ajouter la librairie à l'environnement de test
Modifier le fichier ```karma.conf.js```, ajouter le chemin de la librairie JavaScript non minifiée dans ```files```

# Ajouter une variable globale à ESLint
Lorsqu'on ajoute une librairie, il est possible qu'elle introduise une variable globale. Par example UnderscoreJS avec la variable ```_``` ou jQuery avec ```$```, dans ce cas pour qu'ESLint ne lève pas d'erreur lors de ses vérifications, il faut lui ajouter la variable globale à sa liste dans le fichier ```.eslintrc.json```, dans ```globals``` :
```javascript```
    ...

    "globals": {
        "_": false,
        "$": false
    },

    ...
```

La deuxième valeur est un booléen qui précise si la variable peut être overridée ou pas.