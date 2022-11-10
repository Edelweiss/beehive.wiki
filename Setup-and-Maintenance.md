`php bin/console cache:pool:clear cache.global.clearer`

## Clone git repository

`https://github.com/Edelweiss/beehive`

## Within the project folder create `data` directory and add the following files
* idno.sh
* idno.xml
* (idno.xql)
* (idno_via_ddb.xml)
* (idno_via_ddb.xql)
* import.csv
* (import.sample)
* (loadProdIntoDev.sql)

## Update code from git repo

fetch and merge
clear cache by removing the cached files manually

```
cd /var/www/beehive

git fetch
git merge edelweiss/symfony5

sudo rm -rf var/cache/dev/*
sudo rm -rf var/cache/prod/*
```
