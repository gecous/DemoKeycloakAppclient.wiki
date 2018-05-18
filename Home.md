Application Wildfly sécurisée avec Keycloak
- L'applicaiton permet de fournir le service pour https://github.com/gecous/Angular-keycloak
- Vous trouverez dans le pom, le paramètre <swarm.port.offset>10</swarm.port.offset> pour décaler les ports de 10. le service répond donc sur 8090.
- Elle utilise la configuration Keycloak suivante : https://github.com/gecous/devoxx2018/blob/master/realm-export.json

Le projet nécessite Maven, pour lancer le projet : mvn wildfly-swarm:run