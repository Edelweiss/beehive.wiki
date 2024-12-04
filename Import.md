# 1. Get raw data

## 1a. Collect data in Google Spreadsheet

https://docs.google.com/spreadsheets/d/1MFoOfGPS9gxlNPMPXWocehlui68qjGXL_9HhIPthtKM/edit#gid=1775756227

* column names (**required**)
  * **compilation_id**
  * compilation_page
  * compilation_index
  * register_id
  * **edition_id**
  * text
  * position
  * **description**
  * source
  * creator
  * task_ddb

## 2b. Get xml from Pylon

follow the instructions on [papyX::pylon2csv](https://github.com/Edelweiss/papyX/wiki/Scripts#-pylon2csv-boep)

# 2. Convert to FODS and copy to server

default values and columns

* file name: `import.fods`
* table name: **beehive**
* header line: 1
* no default for header key
* folder for import file: `/var/www/beehive/data`

get rid of old import files
```
cd /var/www/beehive_dev
sudo rm data/import.fods
cd /var/www/beehive
mv data/import.fods data/import_0.fods
```

upload new import files
```
scp import.fods ubuntu@129.206.4.62:/var/www/beehive_dev/data/
scp import.fods ubuntu@129.206.4.62:/var/www/beehive/data/
```



adjust user and group
```
cd /var/www/beehive_dev
sudo chown www-data:www-data data/*.fods
```


# 3. Import

Liste aller Befehle anzeigen lassen; darunter findet sich auch der Import-Befehl
```bash
php bin/console list
```

Der Import-Befehl ist abgeleitet von `ReadFodsCommand`; dieser kann auch separat aufgerufen werden, um die FODS-Datei zu parsen
```
php bin/console app:read-fods
```
Import ausführen; mit dry-run-Argument, um den Vorgang lediglich zu simulieren, ohne in die Datenbank zu schreiben
```
php bin/console app:import dry-run
php bin/console app:import dry-run --table-name=beehive --header-line=1 --file=import.fods

php bin/console app:import
php bin/console app:import --table-name=beehive --header-line=1 --file=import.fods
```

# 4. Daten wieder löschen
Ansehen:
```sql
SELECT *
  FROM correction c
    LEFT JOIN correction_register cr ON cr.correction_id = c.id
    LEFT JOIN register r ON cr.register_id = r.id
    LEFT JOIN `task` t ON t.correction_id = c.id
  WHERE c.creator = 'bl_cd_ostraca';
```
Löschen:
```sql
DELETE cr
  FROM correction c
    LEFT JOIN correction_register cr ON cr.correction_id = c.id
    LEFT JOIN `task` t ON t.correction_id = c.id
  WHERE c.creator = 'xxx';


DELETE t, c
  FROM correction c
    LEFT JOIN correction_register cr ON cr.correction_id = c.id
    LEFT JOIN `task` t ON t.correction_id = c.id
  WHERE c.creator = 'xxx';
```