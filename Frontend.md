# Description

Exemple de base d'utilisation des modules clients Springbok.  
**Télécharger un ZIP de la branche master de ce dépôt comme point de départ d'une SPA.**

# Technologies
* __ECMAScript 2015__ (norme javascript)
* __Babel__ (transpileur ECMAScript 2015 vers ECMAScript 5)
* __GulpJS__ (build)
* __NPM__  (gestionnaire de dépendances backend)
* __JSPM__ (gestionnaire de dépendances frontend)
* __AngularJS 1.5__ (MVVM)
* __Ace admin 1.3.5__ & __Bootstrap 3.3.6__(thèmes CSS)

# Tâches Gulp
```bash
$ gulp # lance l'application en mode développement
$ gulp --int # lance l'application en mode intégration
$ gulp --prod # lance l'application en mode production
$ gulp lint # ESLint
$ gulp unit # tests unitaires
$ gulp test # tests (ESLint & tests unitaires)
$ gulp build # construit l'application en mode développement
$ gulp build --int # construit l'application en mode intégration
$ gulp build --prod # construit l'application en mode production
$ gulp clean # nettoie le répertoire de build 
$ gulp lint # ESLint tous les fichiers JavaScript
$ gulp unit # lance les tests unitaires
```

Précision sur la logique du build : à moins de spécifier explicitement un environnement de (```--rec```, ```--prod```), tout est construit dans une logique de développment (HTML/CSS/JS non-minifiés, images non compressé, ...)

# Guides
* [Documentations orientées développement pour les technologies de la stack](documentations)
* [Configurer un poste de développement](configurer-poste-dev)
* [Configurer l'application](configurer-application)
* [Ajouter une librairie](ajout-librairie)
* [Ajouter une langue à l'internationalisation](ajout-langue-internationalisation)
* [Ajouter un environnement](ajout-environnement)