`php bin/console cache:pool:clear cache.global_clearer`

## Clone git repository

`https://github.com/Edelweiss/beehive`

## After updating to a new Symfony version
```
composer update
composer update "symfony/*"
composer update "symfony/*" --with-all-dependencies
(composer require symfony/runtime)

```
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
## prod-Datenbank auf dev überspielen
prod exportieren
```
mysqldump -u prodprodprod -p prodprodprod > beehive_dump.sql
```
DEFINER-Statements rausschmeißen
```
vi beehive_dump.sql
```
in dev importieren
```
mysql -u devdevdevdev -p devdevdevdev < beehive_dump.sql 
```