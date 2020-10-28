Cette page présente les étapes permettant de déployer l'application sous la plateforme [MassiveGrid](https://app.paas.massivegrid.com/) à partir d'images Docker hébergée sur [DockerHub](https://hub.docker.com/)

1. [Schéma](D%C3%A9ploiement-sur-MassiveGRID#sch%C3%A9ma)
3. [Déploiement de l'application](D%C3%A9ploiement-sur-MassiveGRID#d%C3%A9ploiement-de-lapplication)
4. [Déploiement automatique](D%C3%A9ploiement-sur-MassiveGRID#configuration-du-d%C3%A9ploiement-automatique)


> La procédure de publication d'une image docker sur DockerHub se trouve [ici](https://github.com/vzwingma/gestion-budget-communs/wiki/D%C3%A9ploiement-d'une-image-Docker-sur-DockerHub)


## Schéma

L'infrastructure est déployée de la manière suivante : 

![](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget-communs/img/deploiementMicroservices11MassiveGrid.png)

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

La configuration est décrite sous forme de variables d'environnement associées au conteneur Docker

#### MongoDB 

            * MONGODB_CONFIG_DB = <nom de la BDD>
            * MONGODB_CONFIG_HOST = <host ATLAS>
            * MONGODB_CONFIG_PORT = <port de la BDD Mongo>
            * MONGODB_CONFIG_USERNAME = <login de la BDD>
            * MONGODB_CONFIG_PWD = <mot de passe de la BDD>

#### Token JWT

            * SECURITY_JWT_SECRET = <Secret>

> Le secret permet de signer et de valider les échanges HTTPS authentifiés entre les microservices et avec le module IHM

#### Pour le module Opérations : 

            * APP_CONFIG_URL_PARAMS       = http://apiparams:8080
            * APP_CONFIG_URL_COMPTES      = http://apicomptes:8080

> les hosts `apiparams`, `apicomptes`  sont des docker-links associés aux conteneurs des micro services

### Instanciation du conteneur 

Le conteneur est instancié à partir de l'image stockée sur [DockerHub](https://hub.docker.com), en utilisant la configuration sur MassiveGRID. 

### Configuration des ressources

Dans `Topology Environment / Vertical scaling per nodes`

     - Scaling limit : 
          - up to 8 cloudlets
          - up to 1 GBs, 3,2 GHz
     - Disk limit : 
          - 5 GB 

## Configuration du déploiement automatique

Le déploiement est automatique à partir de la pipeline `TravisCI`