# 1. Collect data in Google Spreadsheet

https://docs.google.com/spreadsheets/d/1MFoOfGPS9gxlNPMPXWocehlui68qjGXL_9HhIPthtKM/edit#gid=1775756227

* column names (**required**)
  * **compilation_id**
  * compilation_page
  * register_id
  * **edition_id**
  * text
  * position
  * **description**
  * source
  * creator

# 2. Convert to FODS and copy to server

default values and columns

* file name: `import.fods`
* table name: **beehive**
* header line: 1
* no default for header key
* folder for import file: `/var/www/beehive/data`
```
scp import.fods ubuntu@129.206.4.62:/var/www/beehive_dev/data/
scp import.fods ubuntu@129.206.4.62:/var/www/beehive/data/
```



adjust user and group
```
cd /var/www/beehive_dev
sudo chown www-data:www-data data/import.fods
```


# 3. Import

```bash
php bin/console list

php bin/console app:read-fods

php bin/console app:import dry-run
php bin/console app:import dry-run --table-name=beehive --header-line=1 --file=import.fods

php bin/console app:import
php bin/console app:import --table-name=beehive --header-line=1 --file=import.fods
```
