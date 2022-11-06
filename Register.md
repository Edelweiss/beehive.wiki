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

# Cronjob

Gibt es leider noch nicht
