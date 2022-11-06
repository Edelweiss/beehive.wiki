# Update

Als Vorstufe die Liste der in idp.data vorhandenen Idnos aktualisieren und als `idno.csv` speichern:

* Speicherort: data/idno.csv
* Reihenfolge der Felder: HGV, TM, DDB, DCLP
* Trenner: |
* idp.data: z.B. als Softlink neben `data`-Ordner

```
cd data
java -Xms512m -Xmx1536m net.sf.saxon.Query -q:idno.xql idpData=../idp.data > idno.xml
java -Xms512m -Xmx1536m net.sf.saxon.Query -q:idno_csv.xql idpData=../idp.data > idno.csv
```

Dann die diese Liste für den Abgleich mit der beehive-Datenbank heranziehen:

```
bin/console app:update-register dry-run
bin/console app:update-register
```

# Kochrezepte zur Fehlerbehandlung im Register

## TM/HGV-Nummer in Datenbank nicht unique

* die betreffenden Registereinträge aufspüren (eventuell ist einer nur ein Stub oder es ist ein Doppeleintrag)
* überprüfen, ob es für die zu löschenden Dubletten bereits Relationen zu Korrekturen gibt
* falls nicht, löschen (ansonsten erst umhängen)

```sql
SELECT r.*, cr.correction_id FROM `register` r LEFT JOIN correction_register cr ON cr.register_id = r.id WHERE tm IN (28826, 17951, 115541)

SELECT * FROM correction_register WHERE register_id IN (74653, 74651, 74652)

DELETE FROM register WHERE id IN (74653, 74651, 74652)
```
# Check

Noch nicht von 252 übernommen (siehe altes Register-Update-Skript)

[UpdateRegister.php](https://github.com/Edelweiss/beehive/blob/master/src/Papyrillio/BeehiveBundle/DataFixtures/ORM/UpdateRegister/UpdateRegister.php)

# Cronjob

Gibt es leider noch nicht
