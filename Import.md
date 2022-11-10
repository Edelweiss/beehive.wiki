# 1. Collect data in Google Spreadsheet

https://docs.google.com/spreadsheets/d/1MFoOfGPS9gxlNPMPXWocehlui68qjGXL_9HhIPthtKM/edit#gid=1775756227

# 2. Convert to FODS and copy to server

default values and columns

* file name: `import.fods`
* table name: **beehive**
* folder for import file: `/var/www/beehive/data`
* header line: 1
* no default for header key
* column names (*required)
  * compilation_id*
  * compilation_page
  * register_id
  * edition_id*
  * text
  * position
  * description*
  * source
  * creator

# 3. Import

```bash
php bin/console list
php bin/console app:read-fods
php bin/console app:import
```

