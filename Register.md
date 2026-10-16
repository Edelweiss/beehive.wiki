# Register Update

Der Synchronisierungsprozess besteht aus **4 Stufen**:

```
1️⃣ idp.data Idnos        →  2️⃣ CSV-Datei erstellen  →  3️⃣ Register aktualisieren  →  4️⃣ Register & Volume verlinken
   (TM, HGV, DDB, DCLP)       (papyX xslt)               (app:update-register)         (app:link-register-to-volume)
```

## 1️⃣ Aktualisieren von idp.data

```
update_git_repositories.sh
```

## 2️⃣ Herauslesen der Idnos

Als Vorstufe die in idp.data vorhandenen Idnos als CSV speichern:


- Spaltenreihenfolge: `HGV | TM | DDB | DCLP`, per default wird eine Headerzeile erwartet, kann aber mit der Option *header* angegeben werden (`--header=0`)
- Trenner: defaultmäßig Komma, kann aber mit der Option *separator* angegeben werden (`--separator=|`)
- Speicherort: `beehive/data/idnos.csv`

⚠️ DCLP-Hybrids im Format `tm;;12345` aus der CSV entfernen, um ~8000 unnötige Registereinträge zu sparen!

```
cd ~/projects/papyX
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/IDNOS.xml -it:GET_IDNOS -xsl:xslt/getIdnos.xsl
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/IDNOS.csv -it:GET_IDNOS -xsl:xslt/getIdnos_csv.xsl

scp data/IDNOS.csv ubuntu@129.206.4.62:/var/www/beehive_dev/data/idnos.csv
```

## 3️⃣ Registerdaten aktualisieren und ergänzen

Die in Schritt 2️⃣ erstellte Liste für den Abgleich mit der beehive-Datenbank heranziehen. In der ```prod```-Umgebung braucht man ```sudo```-Rechte für www-data, `sudo -u www-data`:

```
sudo chown www-data:www-data data/*
sudo -u www-data bin/console app:update-register dry-run
sudo -u www-data bin/console app:update-register dry-run --separator=, --header=1

```


## 4️⃣ beehive::register und beehive::volume verknüfen

In Beehive unter ```/var/www/beehive_dev``` und ```/var/www/beehive``` den command [app:link-register-to-volume](https://github.com/Edelweiss/beehive/blob/symfony5/doc/REGISTER_TO_VOLUME_COMMAND.md) aufrufen:

```
sudo -u www-data php bin/console app:link-register-to-volume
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

## 📚 Weiterführende Ressourcen

- [app:update-register Command](./UPDATE_REGISTER_COMMAND.md)
- [app:link-register-to-volume Command](./REGISTER_TO_VOLUME_COMMAND.md)
- [RDF Format Documentation](https://papyri.info/docs)
- Altes Skript: [UpdateRegister.php](https://github.com/Edelweiss/beehive/blob/master/src/Papyrillio/BeehiveBundle/DataFixtures/ORM/UpdateRegister/UpdateRegister.php) (v1, nicht mehr verwendet)

# Check

Noch nicht von 252 übernommen (siehe altes Register-Update-Skript)

[UpdateRegister.php](https://github.com/Edelweiss/beehive/blob/master/src/Papyrillio/BeehiveBundle/DataFixtures/ORM/UpdateRegister/UpdateRegister.php)

# Cronjob

Gibt es leider noch nicht
