# Ajouter un environnement
Par défaut les environnements suivants sont disponibles :

* ```dev``` : environnement de développement 
* ```rec``` : environnement de recette
* ```prod``` : environnement de production

Admettons que l'on ait besoin d'ajouter un deuxième environnement de recette ```rec2```.

## 1/4 Créér un fichier ```rec2.js``` dans le répertoire ```conf/```
```javascript
const CONFIG = {
    api : {
        endpoint: 'http://iocean.client-2.fr/api/'
    },
    app: {
        logDebugEnabled: true,
        preferredLanguage: 'fr_FR'
    }
};
```

## 2/4 Modifier la fonction ```getEnvironmentName()``` le fichier ```gulpfile.js```
```javascript
function getEnvironmentName() {
    var environmentName = 'dev';
    
    if (argv.rec) {
        environmentName = 'rec';
    } else if (argv.rec2) { // On ajoute notre environnement ici
        environmentName = 'rec2'; 
    } else if (argv.prod) {
        environmentName = 'prod';
    }
    
    return environmentName;
}
```

## 3/4 Lancer l'application
```bash
$ gulp --rec2
```

## 4/4 Construire l'application  
```bash
$ gulp build --rec2
```