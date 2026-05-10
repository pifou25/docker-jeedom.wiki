# Gérer l'espace disque

`ncdu` petit utilitaire bien pratique pour visualiser la taille de chaque répertoire et naviguer

## docker container logs

Vérifier la taille des logs par containers... on a des id de containers, voir [ici](https://github.com/pifou25/docker-jeedom/wiki/Cheat-Code#docker) pour récupérer leur nom:

`sudo sh -c "du -ch /var/lib/docker/containers/*/*-json.log"`

Si c'est les logs des containers docker, il faut gérer leur option individuellement par exemple dans un docker-compose.yaml:
```
    logging:
      options:
        max-size: "10m"
        max-file: "1"
```
## journalctl log size

diminuer la tailla avec la valeur cousie ex: `journalctl --vacuum-size=200M`
https://www.loggly.com/ultimate-guide/managing-journal-size/

### nettoyer le cache du gestionnaire apt
en général dans /var/cache/apt/archives:
`sudo apt-get clean`

### Diminuer le répertoire .git

`git repack -a -d -f --depth=250 --window=250`

Plus agressif mais est une mauvaise pratique:
`git gc --aggressive --prune=now`

### Ecraser un fichier énorme sur lequel on n'a pas les droits

`echo "" | sudo tee /path/to/the/file`