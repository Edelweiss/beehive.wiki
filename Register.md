# Register und Volume Synchronisierung

Dieser Workflow aktualisiert die Papyri-Register-Datenbank in Beehive basierend auf den aktuellen Daten aus idp.data.

---

## 🎯 Überblick

Der Synchronisierungsprozess besteht aus **3 Stufen**:

```
idp.data Idnos        →  CSV-Datei erstellen  →  Register aktualisieren  →  Register & Volume verlinken
(TM, HGV, DDB, DCLP)     (papyX xslt)            (app:update-register)       (app:link-register-to-volume)
```

---

## Stufe 1️⃣: Idnos aus idp.data extrahieren

**Ziel:** Eine CSV-Datei mit allen aktuellen Idnos (TM, HGV, DDB, DCLP) generieren

### Voraussetzungen
- `idp.data` Repository aktuell
- `papyX` Projekt verfügbar (mit Java und Saxon)
- SSH-Zugriff auf den Server

### Durchführung

```bash
# 1. Repositories aktualisieren
cd ~/Papy_HCCH/projects
update_git_repositories.sh

# 2. Idnos aus papyX extrahieren
cd ~/Papy_HCCH/projects/papyX

# 2a. XML-Format generieren
java -Xms512m -Xmx1536m net.sf.saxon.Transform \
  -o:data/IDNOS.xml \
  -it:GET_IDNOS \
  -xsl:xslt/getIdnos.xsl

# 2b. CSV-Format generieren
java -Xms512m -Xmx1536m net.sf.saxon.Transform \
  -o:data/IDNOS.csv \
  -it:GET_IDNOS \
  -xsl:xslt/getIdnos_csv.xsl

# 3. Auf Server kopieren (DEV oder PROD)
scp data/IDNOS.csv ubuntu@129.206.4.62:/var/www/beehive_dev/data/idnos.csv
```

### CSV-Format
- **Speicherort:** `data/idnos.csv`
- **Spalten:** `HGV | TM | DDB | DCLP`
- **Standard:** Komma-Trennung (Headerzeile)

> ⚠️ **Wichtig:** DCLP-Hybrids im Format `tm;;12345` aus der CSV entfernen, um ~8000 unnötige Registereinträge zu sparen!

---

## Stufe 2️⃣: Register aktualisieren (app:update-register)

**Ziel:** Register-Tabelle mit den Daten aus der CSV synchronisieren

### Voraussetzungen
- CSV-Datei aus Stufe 1 vorhanden
- Benutzer hat Zugriff auf die Datenbank
- Auf dem Server: `sudo` für `www-data` User

### Durchführung

```bash
# Server: zu Beehive wechseln
cd /var/www/beehive_dev  # oder /var/www/beehive (prod)

# 1. Dateiberechtigungen korrigieren
sudo chown www-data:www-data data/idnos.csv

# 2. ✅ TEST-MODUS: Dry-Run durchführen
sudo -u www-data php bin/console app:update-register --dry-run

# 3. Output prüfen auf Fehler/Warnungen
# Beispiel-Ausgabe anschauen:
#  - ✓ Neue Einträge
#  - ✓ Aktualisierte Einträge
#  - ⚠️ Fehler/Duplikate

# 4. 🚀 PRODUKTIVMODUS: Tatsächliche Änderungen durchführen
sudo -u www-data php bin/console app:update-register
```

### Command-Optionen

| Option | Standard | Beschreibung |
|--------|----------|-------------|
| `--dry-run` | — | Test-Modus (keine Änderungen) |
| `--separator=X` | `,` | Feldtrenner in CSV (z.B. `\|`, `;`) |
| `--header=N` | `1` | Anzahl der zu übersprungenden Kopfzeilen |

### Beispiele

```bash
# Mit Pipe als Trenner und 2 Kopfzeilen
sudo -u www-data php bin/console app:update-register --dry-run --separator=\| --header=2

# Nur Insert ohne Update
sudo -u www-data php bin/console app:update-register
```

---

## Stufe 3️⃣: Register & Volume verlinken (app:link-register-to-volume)

**Ziel:** Register-Einträge mit Volume-Einträgen verknüpfen und fehlende Volumes erstellen

### Was dieser Command macht

1. **RDF-Parsing:** Lädt kanonische Ausgabentitel aus `idp.data/RDF/collection.rdf`
2. **Verlinkung:** Verbindet Register mit Volumes über DDB/DCLP-Hybrids
3. **Auto-Create:** Erstellt fehlende Volume-Einträge mit korrekten Titeln
4. **Validierung:** Zeigt Vorgänger/Nachfolger jedes neuen Volumes zur Kontrolle

### Durchführung

```bash
# Server: zu Beehive wechseln
cd /var/www/beehive_dev  # oder /var/www/beehive (prod)

# 1. ✅ TEST-MODUS: Dry-Run durchführen
sudo -u www-data php bin/console app:link-register-to-volume --dry-run

# 2. Ausgabe prüfen:
# Step 1: Loading edition data from RDF...
#   ✓ Loaded 461 editions
# Step 2: Linking register entries with existing volumes...
#   ✓ Linked X register entries
# Step 3: Finding unlinked register entries...
#   ✓ Found Y unlinked volume identifiers
# Step 4: Creating missing volume entries...
#   ✓ NEW: apf;70 -> 'APF 70' (sort: 42001)
#       preceding: apf;69 (sort: 42000)
#       following: arctos;13 (sort: 42113)

# 3. 🚀 PRODUKTIVMODUS: Ausführen
sudo -u www-data php bin/console app:link-register-to-volume
```

### Performance
- **Zeitrahmen:** 2–5 Minuten für ~150–200 neue Volumes
- **Zeitintensivste Schritte:** RDF-Parsing, SQL-Updates

---

## 🔧 Fehlerbehandlung

### Fehler: APCu is not enabled

**Ursache:** Symfony versucht, APCu-Cache zu verwenden, aber die Extension ist nicht aktiviert

**Lösung:**

Erstellen Sie folgende Datei:

```yaml
# /var/www/beehive/config/packages/prod/cache.yaml
framework:
    cache:
        app: cache.adapter.filesystem
```

Dann Cache löschen:
```bash
cd /var/www/beehive
sudo -u www-data php bin/console cache:clear --env=prod
```

---

### Fehler: TM/HGV-Nummer nicht unique

**Ursache:** Ein Wert existiert mehrfach im Register (Dublikat oder alter Stub)

**Diagnose:**
```sql
-- Duplikate finden
SELECT r.id, r.hgv, r.tm, r.ddb, r.dclp, cr.correction_id 
FROM register r 
LEFT JOIN correction_register cr ON cr.register_id = r.id 
WHERE tm IN (28826, 17951, 115541);
```

**Lösung:**
```sql
-- Relationen prüfen
SELECT * FROM correction_register 
WHERE register_id IN (74653, 74651, 74652);

-- Nur löschen, wenn keine Relationen vorhanden sind!
DELETE FROM register WHERE id IN (74653, 74651, 74652);
```

### Fehler: Permission denied bei Cache-Verzeichnis

**Ursache:** Register gehört nicht `www-data`

**Lösung:**
```bash
sudo rm -rf /var/www/beehive/var/cache/prod/
sudo mkdir -p /var/www/beehive/var/cache/prod/
sudo chown -R www-data:www-data /var/www/beehive/var/
sudo chmod -R 755 /var/www/beehive/var/

# Cache neu aufbauen
cd /var/www/beehive
sudo -u www-data php bin/console cache:clear --env=prod
```

---

## 📋 Checklist für vollständige Synchronisierung

- [ ] **Stufe 1:** idp.data aktualisiert
- [ ] **Stufe 1:** papyX XML + CSV generiert
- [ ] **Stufe 1:** CSV auf Server kopiert
- [ ] **Stufe 2:** CSV-Dateiberechtigungen korrekt (`www-data`)
- [ ] **Stufe 2:** app:update-register --dry-run durchgeführt & validiert
- [ ] **Stufe 2:** app:update-register produktiv ausgeführt
- [ ] **Stufe 3:** app:link-register-to-volume --dry-run durchgeführt & validiert
- [ ] **Stufe 3:** app:link-register-to-volume produktiv ausgeführt
- [ ] ✅ Registerdaten vollständig synchronisiert

---

## 📚 Weiterführende Ressourcen

- [app:update-register Command](./UPDATE_REGISTER_COMMAND.md)
- [app:link-register-to-volume Command](./REGISTER_TO_VOLUME_COMMAND.md)
- [RDF Format Documentation](https://papyri.info/docs)
- Altes Skript: [UpdateRegister.php](https://github.com/Edelweiss/beehive/blob/master/src/Papyrillio/BeehiveBundle/DataFixtures/ORM/UpdateRegister/UpdateRegister.php) (v1, nicht mehr verwendet)

---

## ⏰ Cronjob

Aktuell nicht implementiert. Geplant für zukünftige Versionen.
