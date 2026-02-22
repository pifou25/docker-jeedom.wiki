# Gérer l'espace disque

`ncdu` petit utilitaire bien pratique pour visualiser la taille de chaque répertoire et naviguer

Si c'est les logs des containers docker, il faut gérer leur option individuellement par exemple dans un docker-compose.yaml:
```
    logging:
      options:
        max-size: "10m"
        max-file: "1"
```
