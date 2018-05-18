Application Wildfly sécurisée avec Keycloak
- Permet de fournir le service pour https://github.com/gecous/Angular-keycloak
- Dans le pom, le paramètre <swarm.port.offset>10</swarm.port.offset> décale les ports de 10. le service répond donc sur 8090.
- La configuration de keycloak est la suivante : https://github.com/gecous/devoxx2018/blob/master/realm-export.json