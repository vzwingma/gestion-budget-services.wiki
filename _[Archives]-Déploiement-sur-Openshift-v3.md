Cette page présente les étapes permettant de déployer l'application sous la plateforme [Openshift v3](https://manage.openshift.com/) à partir d'une image Docker hébergée sur [DockerHub](https://hub.docker.com/)

1. [Schéma](D%C3%A9ploiement-Application-sur-Openshift-v3/#sch%C3%A9ma)
2. [Connexions aux ressources externes](D%C3%A9ploiement-Application-sur-Openshift-v3/#param%C3%A9trage-du-service-vers-les-ressources-externes)
3. [Déploiement de l'application](D%C3%A9ploiement-Application-sur-Openshift-v3#d%C3%A9ploiement-de-lapplication)
4. [Déploiement automatique](D%C3%A9ploiement-Application-sur-Openshift-v3#configuration-du-d%C3%A9ploiement-automatique)


> La procédure de publication d'une image docker sur DockerHub se trouve [ici](https://github.com/vzwingma/gestion-budget-communs/wiki/D%C3%A9ploiement-d'une-image-Docker-sur-DockerHub)


## Schéma

L'infrastructure est déployée de la manière suivante : 

![](https://raw.githubusercontent.com/wiki/vzwingma/gestion-budget/img/deploiement.png)

- L'utilisateur se connecte via Internet au module [IHM](https://github.com/vzwingma/gestion-budget-ihm) par sa route exposée sur Internet
- Le module IHM, utilise un service-endpoint pour accéder à la ressource [Services](https://github.com/vzwingma/gestion-budget-service) qui expose l'ensemble des API nécessaires aux traitements métier.
- Le module Services expose les [API](https://prod-gestion-budget.1d35.starter-us-east-1.openshiftapps.com/budget/swagger-ui.html#) nécessaires au module IHM, au travers d'une route. Il est connecté à la base de données Mongo pour persister les données par un service-endpoint
- La base de données Mongo est exposée par le service SaaS [MLab](https://mlab.com/databases/)


## Paramétrage du service vers les ressources externes

Il s'agit de créer un [service/Endpoint](https://docs.openshift.com/enterprise/3.0/dev_guide/integrating_external_services.html) dans Openshift qui servira de passerelle pour que le serveur d'application puisse utiliser la base de données, hébergée sur Mlab

### Connexion à la BDD

Dans `Applications \ Services`, créer un nouveau service du type "Service" qui pointe vers le port de la BDD MLab

      kind: "Service"
      apiVersion: "v1"
      metadata:
        name: "external-mongodb-service"
      spec:
        ports:
          - name: "mongodb"
            protocol: "TCP"
            port: <port de la BDD Mongo>
            targetPort: <port de la BDD Mongo>
            nodePort: 0
      selector: {} 

puis ajouter un service de type "Endpoint" pour accéder à la BDD

     kind: "Endpoints"
     apiVersion: "v1"
     metadata:
       name: "external-mongodb-service"
     subsets: 
     - addresses:
       - ip: "54.73.41.8x" << Adresse IP de xxxxxx.mlab.com
       ports:
       - name: "mongodb"
         port: <port de la BDD Mongo>

#### Résultat

Le résultat est le suivant : 

![external Service](https://github.com/vzwingma/gestion-budget/wiki/img/externalServiceMongo.PNG)

Le service est créé avec : 

- le host interne : 172.30.34.xxx
- le port interne : < port de la BDD Mongo >
- le hostname du service : external-mongodb-rec-service.budget-services-rec.svc

## Déploiement de l'application

### Création de la configuration

La configuration associée au conteneur (variables d'environnement) est décrite sous forme de ConfigMap pour les variables non confidentielles et sous forme de Secret pour les variables confidentielles (login/mdp)

Dans `Resources / Secrets ` -> ` create Secret `

Créer un GenericSecret Avec les paramètres suivants : 

     - name : mongo-db-config

     - key = value : 
            * MONGODB_CONFIG_DB = <nom de la BDD>
            * MONGODB_CONFIG_HOST = external-mongodb-rec-service.budget-services-rec.svc
            * MONGODB_CONFIG_PORT = <port de la BDD Mongo>
            * MONGODB_CONFIG_USERNAME = <login de la BDD>
            * MONGODB_CONFIG_PWD = <mot de passe de la BDD>

### Instanciation du conteneur 

Le conteneur est instancié à partir de l'image stockée sur [DockerHub](https://hub.docker.com). La procédure suivante décrit l'import d'une image du registre DockerHub vers le registre privé OpenShift puis son utilisation au sein de pods 

Dans `Browse Catalog / Deploy Image`

 Image Name : [vzwingmann/gestion_budget_services:tag](https://hub.docker.com/r/vzwingmann/gestion_budget_services/)

Avec les paramètres suivants : 

     - name : Nom de l'application

     - environnement From : 
            * Config Map/Secret : mongo-db-config

     - labels : 
            * env : rec
            * app : gestion-budget
            * module : services

### Configuration des ressources

Dans `Application / Deployments / edit ressources limit`

     - Memory : 
            * Limit   : 1 Gib

### Accès depuis l'extérieur

Dans `Application \ Routes` , ajouter une route : 

     - hostname : `api`
     - Path : /
     - Service : <sélectionner le service rec>
     - Target port : 8080 -> 8080
     - Security : 
         - Secure route : oui
         - TLS Termination : Edge
         - Insecure Trafic : Redirect


## Configuration du déploiement automatique

### Déploiement suite à la mise à jour de l'image sur DockerHub

Il est possible de redéployer un nouveau conteneur, dès que l'image de base change. Pour cela, dans `Build / Images / Image Stream / <nom du stream>`, cliquer sur `edit YAML` dans le menu à droite : 

Dans le bloc `spec / tags / importPolicy `, ajouter `scheduled: true` 

     spec:
       lookupPolicy:
         local: false
       tags:
         - annotations:
             openshift.io/generated-by: OpenShiftWebConsole
             openshift.io/imported-from: '<nom de l'image sur Openshift>'
           from:
             kind: DockerImage
             name: '<nom de l'image sur DockerHub>'
           generation: 4
           importPolicy:
             scheduled: true
           name: <nom du tag>

### Stratégie de redéploiement

Par défaut, la stratégie de déploiement est de type [RollingStrategy](https://docs.openshift.com/online/dev_guide/deployments/deployment_strategies.html#when-to-use-a-rolling-deployment) c'est à dire qu'un nouveau pod est démarré avec la nouvelle version de l'application, avant de détruire l'ancien pod. Cela évite l'interruption de service mais demande 2 fois plus de ressources (2 pods pendant le redéploiement). 
Dans le cadre de l'offre gratuite, les ressources sont limitées et il n'est pas possible de réaliser cette stratégie.

Le choix se porte sur la stratégie [Recreate](https://docs.openshift.com/online/dev_guide/deployments/deployment_strategies.html#recreate-strategy). Dans ce mode, l'ancien pod est arrêté avant de recréer le nouveau pod. Ainsi, les ressources sont liberés pour le nouveau pod. L'inconvénient est l'interruption de service entre l'arrêt de l'ancien pod et le démarrage du nouveau.

En cas d'erreur lors du déploiement de la version, le nouveau pod est arrêté, et l'ancien pod est redémarré ((rollback sur le pod précédent)

Dans le menu `Applications\Deployment`, sélectionner le déploiement, puis dans le menu à droite `edit YAML`
Dans le bloc `spec`, modifier les valeurs comme ci dessous : 

     strategy:
       activeDeadlineSeconds: 21600
       recreateParams:
         timeoutSeconds: 600
       resources: {}
       type: Recreate
