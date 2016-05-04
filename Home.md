# Description
Exemple de base d'utilisation des modules Springbok.  
**Télécharger un ZIP de la branche master de ce dépôt comme point de départ d'une API REST.**

# Technologies
* __Java 8__
* __Maven__ (build & gestionnaire de dépendances)
* __Spring Boot 1.3.0__ (MVC)

# Dépôts Maven IOcean
Pour utiliser les modules Springbok il faut configurer l'accès au nexus IOcean :

```xml
<distributionManagement>
    <repository>
        <id>iocean-nexus</id>
        <name>IOcean nexus</name>
	<url>https://nexus.iocean.fr/nexus/content/repositories/releases</url>
    </repository>

    <snapshotRepository>
        <id>iocean-nexus</id>
	<name>IOcean nexus</name>
	<url>https://nexus.iocean.fr/nexus/content/repositories/snapshots</url>
    </snapshotRepository>
</distributionManagement>

<repositories>
    <repository>
        <id>iocean-nexus</id>
	<url>https://nexus.iocean.fr/nexus/content/groups/public</url>
	<releases>
            <enabled>true</enabled>
	    <updatePolicy>always</updatePolicy>
	</releases>
	<snapshots>
	    <enabled>true</enabled>
	    <updatePolicy>always</updatePolicy>
	</snapshots>
    </repository>
</repositories>
```

# Guides

* [Configurer un poste de développement](configurer-poste-dev)