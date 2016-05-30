# Modifier les fichiers dans ```conf/```
```javascript
const CONFIG = {
    api : {
        endpoint: 'http://localhost:8080/api/' // endpoint de l'API REST
    },
    app: {
        logDebugEnabled: true, // affichage des messages de $log.debug()
        preferredLanguage: 'fr_FR' // langue par défaut
    }
};
```

# Modifier le fichier ```gulpfile-conf.js``` 
```javascript
const paths = {
    app: './app/', // dossier des sources de l'application
    conf: './conf/', // dossier des fichiers de configurations
    assets : './assets/', // dossier des assets (images, styles, ...)
    i18n: './i18n/', // dossier des fichiers de traduction i18n
    libs: './jspm_packages/', // dossier des librairies
    build: './dist/' // dossier de build
};

const server = {
    server: paths.build,
    port: 9090 // port du serveur de développement
};

const eslint = {
    envs: ['browser', 'es6']
};

const libs = {
    ...
}
```