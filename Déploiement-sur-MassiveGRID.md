Cette page présente les étapes permettant de déployer l'application sous la plateforme [MassiveGrid](https://app.paas.massivegrid.com/) à partir d'images Docker hébergée sur [DockerHub](https://hub.docker.com/)

1. [Schéma](D%C3%A9ploiement-Application-sur-Openshift-v3/#sch%C3%A9ma)
2. [Connexions aux ressources externes](D%C3%A9ploiement-Application-sur-Openshift-v3/#param%C3%A9trage-du-service-vers-les-ressources-externes)
3. [Déploiement de l'application](D%C3%A9ploiement-sur-MassiveGRID#d%C3%A9ploiement-de-lapplication)
4. [Déploiement automatique](D%C3%A9ploiement-sur-MassiveGRID#configuration-du-d%C3%A9ploiement-automatique)


> La procédure de publication d'une image docker sur DockerHub se trouve [ici](https://github.com/vzwingma/gestion-budget-communs/wiki/D%C3%A9ploiement-d'une-image-Docker-sur-DockerHub)


## Schéma

L'infrastructure est déployée de la manière suivante : 

![](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget-communs/img/deploiementMicroservicesMassiveGrid.png)

- L'utilisateur se connecte via Internet au module [IHM](https://github.com/vzwingma/gestion-budget-ihm) par sa route exposée sur Internet
- Le module IHM, utilise un links docker pour accéder aux microservices [Services](https://github.com/vzwingma/gestion-budget-service) qui exposent l'ensemble des API nécessaires aux traitements métier.
- Les microServices exposent les API nécessaires au module IHM. Ils sont connectés à leur base de données Mongo pour persister les données dont ils sont reponsables
     - `Paramétrages` : Gères les paramètres de l'application
     - `Comptes` : Gèrent les comptes bancaires
     - `Opérations` : Gèrent les opérations, mois par mois pour chacun des comptes de chacun des utilisateurs
     - `Utilisateurs` : Gère les utilisateurs de l'application

- La base de données Mongo est exposée par le service SaaS [Atlas](https://cloud.mongodb.com/)


## Déploiement de l'application

### Création de la configuration

La configuration associée au conteneur (variables d'environnement) est décrite sous forme de variables d'environnement associées au conteneur Docker

            * MONGODB_CONFIG_DB = <nom de la BDD>
            * MONGODB_CONFIG_HOST = 
            * MONGODB_CONFIG_PORT = <port de la BDD Mongo>
            * MONGODB_CONFIG_USERNAME = <login de la BDD>
            * MONGODB_CONFIG_PWD = <mot de passe de la BDD>

### Instanciation du conteneur 

Le conteneur est instancié à partir de l'image stockée sur [DockerHub](https://hub.docker.com), en utilisant la configuration sur MassiveGRID. 

### Configuration des ressources

Dans `Application / Deployments / edit ressources limit`

     - Memory : 
            * Limit   : 1 Gib

## Configuration du déploiement automatique

### Déploiement suite à la mise à jour de l'image sur DockerHub

Le déploiement est manuel, en cliquant sur l'icone `Redeploy containers`