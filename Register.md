# Update

Der Prozess besteht aus zwei Stufen:

* (1) Liste der derzeit in idp.data vorhandenen TM-Nummern, HGV-Nummern, ddb-hybrids und dclp-hybrids erstellen
* (2) Diese Liste auf den Server laden und dem Import als Quelldatei anbieten

## (1) Herauslesen der Idnos

Als Vorstufe die Liste der in idp.data vorhandenen Idnos aktualisieren und als `idno.csv` speichern:

* Speicherort: *data/idno.csv*
* Reihenfolge der Felder: HGV, TM, DDB, DCLP, per default wird eine Headerzeile erwartet, kann aber mit der Option *header* angegeben werden (`--header=0`)
* Trenner: defaultmäßig Komma, kann aber mit der Option *separator* angegeben werden (`--separator=|`)
* idp.data: z.B. als Softlink neben `data`-Ordner

mit papyX

* idp.data updaten
* papyX project aufrufen
* IDNOS aktualisieren (XML)
* aktualisierte IDNOS in CSV überführen (XML > CSV)
* ⚠️ DCLP-Hybrids im tm;;12345-Format löschen, um 8000 unnötige Registereinträge zu sparen ⚠️
* Import-CSV-Datei auf Server kopieren (eventuell nötig sie vorher zu löschen wegen Rechten)

```
update_git_repositories.sh
cd ~/projects/papyX
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/IDNOS.xml -it:GET_IDNOS -xsl:xslt/getIdnos.xsl
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/IDNOS.csv -it:GET_IDNOS -xsl:xslt/getIdnos_csv.xsl
scp data/IDNOS.csv ubuntu@129.206.4.62:/var/www/beehive_dev/data/idnos.csv
sudo chown www-data:www-data data/*
```

alt/experimentell
```
cd data
java -Xms512m -Xmx1536m net.sf.saxon.Query -q:idno.xql idpData=../idp.data > idno.xml
java -Xms512m -Xmx1536m net.sf.saxon.Query -q:idno_csv.xql idpData=../idp.data > idno.csv
```

## (2) Registerdaten aktualisieren und ergänzen

Um sich das Leben leichter zu machen, kann man vorab alle nicht verwendeten Register-Einträge löschen:

```sql
DELETE r FROM register r LEFT JOIN correction_register cr ON cr.register_id = r.id WHERE cr.register_id IS NULL
```

Dann die in Schritt (1) erstellte Liste für den Abgleich mit der beehive-Datenbank heranziehen:

```
bin/console app:update-register dry-run
bin/console app:update-register dry-run --separator=, --header=1

bin/console app:update-register
bin/console app:update-register --separator=, --header=1
```

In der prod-Umgebung braucht man sudo-Rechte für www-data, `sudo -u www-data`:

```
sudo -u www-data bin/console app:update-register dry-run --separator=, --header=1
```


## (3) beehive::register und beehive::volume verknüfen

In Beehive unter ```/var/www/beehive_dev``` und ```/var/www/beehive``` den command [app:link-register-to-volume](https://github.com/Edelweiss/beehive/blob/symfony5/doc/REGISTER_TO_VOLUME_COMMAND.md) aufrufen:

```
sudo -u www-data php bin/console app:link-register-to-volume
```

**varaltet** (jetzt in app:link-register-to-volume inkorporiert)

Registereinträge mit Volume-Einträgen verknüpfen (DDB und DCLP):
```sql
UPDATE register r JOIN `volume` v ON SUBSTRING_INDEX(r.ddb, ';', 2) = v.hybrid SET r.volume_id = v.id WHERE volume_id IS NULL AND ddb IS NOT NULL;
UPDATE register r JOIN `volume` v ON SUBSTRING_INDEX(r.dclp, ';', 2) = v.hybrid SET r.volume_id = v.id WHERE volume_id IS NULL AND ddb IS NULL AND dclp IS NOT NULL;
```
Auf nicht-zugeordnete Registereinträge checken:

```sql
SELECT * FROM `register` WHERE volume_id IS NULL AND ddb IS NOT NULL;
SELECT DISTINCT SUBSTRING_INDEX(ddb, ';', 2) FROM `register` WHERE volume_id IS NULL AND ddb IS NOT NULL ORDER BY ddb LIMIT 1000;
```

Fehlende Registereinträge notfalls ergänzen und obiges Statement zur Verknüpfung erneut auführen. Zum Beispiel:

```sql
INSERT INTO
 volume(id, hybrid, title, sort)
VALUES
(NULL, 'aegyptus;103', 'Aegyptus 103', 11004),
(NULL, 'bgu;22', 'BGU 22', 66002);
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
