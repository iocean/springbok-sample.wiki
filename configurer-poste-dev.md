# Configurer un poste de développement

## 1/4 Installation de NodeJS  & NPM
Installer [NodeJS](https://nodejs.org/en/) 4.3.1 LTS

## 2/4 Installation de Gulp & JSPM
```bash
$ npm install -g gulp jspm
```

## 3/4 Configuration dépôts springbok
```bash
$ npm install jspm-git
$ jspm registry create iocean-private jspm-git 
Enter the base URL of your git server: https://gitlab.iocean.fr
Set advanced configurations?[no]: yes
Enable authentication? [no]:yes
Username: <login LDAP>
Password: <password LDAP>
Laisser les valeurs par défaut pour le reste des questions
```

## 4/4 Installation du projet 
```bash
$ cd projet
$ npm install 
$ jspm install
```