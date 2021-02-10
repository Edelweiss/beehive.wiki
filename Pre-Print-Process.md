# Erstellen der Druckvorstufe in Einzelschritten

## 1. Libreoffice Document gestalten (dieser Schritt ist nur nötig, wenn sich das Format ändert oder neue Tabellen hinzukommen)

* Document formatieren, z. B. Zeilenabstände, Seitenformat und Header setzen

[bl_format.odt](https://github.com/Edelweiss/beehive/blob/master/src/Papyrillio/BeehiveBundle/Resources/print/bl_format.odt)

* Content extrahieren und leeres Content-XML-Dokument erzeugen

```
cd ~/beehive.dev/src/Papyrillio/BeehiveBundle/Resources/print
cp bl_format.odt bl.odt
unzip bl.odt content.xml
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:content_null.xml -s:content.xml -xsl:makeContentNull.xsl
git checkout content.xml
git add bl.odt bl_format.odt content_null.xml 
git commit -m 'new ODT format'
git push edelweiss master:master
cd ~/beehive/
git fetch
git merge edelweiss/master
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print
chmod 666 content.xml
```

[content_null.xml](https://github.com/Edelweiss/beehive/blob/master/src/Papyrillio/BeehiveBundle/Resources/print/content_null.xml)

## 2. Daten aus der Datenbank laden

* Sicherstellen, dass Datei Schreibrechte hat

```
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print
chmod 666 content.xml
```

* Exportskript anstoßen

[XML](https://aquila.zaw.uni-heidelberg.de/bl/report/pdf/13)

```xml
<text:h text:style-name="blPublication" text:outline-level="1">P. Strasb. 3</text:h>
<table:table table:name="PStrasbIII" table:style-name="PStrasbIII">
  <table:table-column table:style-name="PStrasbIII.A"/>
  <table:table-column table:style-name="PStrasbIII.B"/>
  <table:table-column table:style-name="PStrasbIII.C"/>
  <table:table-row table:style-name="PStrasbIII.1">
    <table:table-cell table:style-name="PStrasbIII.A1" office:value-type="string">
      <text:p text:style-name="blTableContentNumber">131</text:p>
    </table:table-cell>
    <table:table-cell table:style-name="PStrasbIII.A1" office:value-type="string">
      <text:p text:style-name="blTableContentLine">1</text:p>
    </table:table-cell>
    <table:table-cell table:style-name="PStrasbIII.C1" office:value-type="string">
      <text:p text:style-name="blTableContentCorrection">
Σεβαστοῦ → Αὐγούστου, K.A. Worp, Z.P.E. 151 (2005), S. 155.
</text:p>
    </table:table-cell>
  </table:table-row>
  <table:table-row table:style-name="PStrasbIII.1">
    <table:table-cell table:style-name="PStrasbIII.A1" office:value-type="string">
      <text:p text:style-name="blTableContentNumber">133</text:p>
    </table:table-cell>
    <table:table-cell table:style-name="PStrasbIII.A1" office:value-type="string">
      <text:p text:style-name="blTableContentLine"/>
    </table:table-cell>
    <table:table-cell table:style-name="PStrasbIII.C1" office:value-type="string">
      <text:p text:style-name="blTableContentCorrection">
Die Ergänzung der Konsuldatierung (B.L. 5, S. 131) ist sehr unsicher, vgl. P. Oxy. 68. 4702, Anm. zu Z. 1.
</text:p>
    </table:table-cell>
  </table:table-row>
</table:table>

<text:h text:style-name="blPublication" text:outline-level="1">P. Strasb. 4</text:h>
<table:table table:name="PStrasbIV" table:style-name="PStrasbIV">
…
</table:table>
```

* ODT aktualisieren

```
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print
zip bl.odt content.xml
```

* ODT öffnen, damit die Seitenzahlen und Header generiert werden, und speichern

* Das so erzeugte XML unter postscript/content_release.xml für spätere Verwendung dauerhaft speichern

```
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print/
unzip bl.odt content.xml
mv content.xml postscript/content_release.xml
```

* alles einchecken

```
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print
git checkout content.xml
git add .
git commit -m 'BL print: new data feed'
git push edelweiss_write master:master
```

## 3. Daten mithilfe von XSLT nachbearbeiten [I, II]

* make Up I
 * leere Tabellen und deren Überschriften werden gelöscht
 * Wiederholfelder werden mit einem Sonderzeichen (☺) zum Löschen markiert
 * wenn entweder »Number« oder »Line« leer ist, werden die beiden Tabellenzellen zu einer verschmolzen

```
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:content.xml -s:postscript/content_release.xml -xsl:makeUp1.xsl
zip bl.odt content.xml
```

* ODT öffnen und speichern

* Das so erzeugte XML unter postscript/content_intermediate.xml für spätere Verwendung dauerhaft speichern

```
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print/
unzip bl.odt content.xml
mv content.xml postscript/content_intermediate.xml
```

* makeUp II
 * zum Löschen markierte Daten entweder wirklich löschen oder, falls sie sich an einem Seitenanfang befinden, in Klammern setzen

```
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print/
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:content.xml -s:postscript/content_intermediate.xml -xsl:makeUp2.xsl
zip bl.odt content.xml
```

* ODT öffnen und speichern

* alles einchecken

```
cd ~/beehive/src/Papyrillio/BeehiveBundle/Resources/print/
git checkout content.xml
git add .
git commit -m 'new BL test release'
git push edelweiss_write master:master
```

## 4. Manueller Schritt

* Überflüssige Zwischenüberschriften löschen (und Format der nachfolgenden Überschrift von blPublicationAfterInterspersedHeader auf blPublication ändern)
  * Gemeint sind hier »interspersed headers« in der Art »Nr. \tab Zeile«, die aufgrund der von LibreOffice berechneten Seitenumbrüche am Ende einer Seite landen. Das muss nicht unbedingt passieren, aber es kann passieren.
* Format für Spezialseiten vergeben (blPageSpecialLeft, blPageSpecialRight)
 * zu den Tabellen und Folgetabellen für P. Alex, P. Lond. 1-3 und O. Tait. 1 springen
 * Tabellen an Seitenumbrüchen teilen
  * Zeile auf Folgeseite markieren
  * im Menü: Table > Split Table > ohne Header
  * manuellen Seitenumbruch einfügen (im Menü: Insert > Manual Break > Page Break Style = bl_PageLeftSpecial/bl_PageRightSpecial
  * auf Folgeseite entstandenen leeren Absatz killen
* Datei > Speichern
* Datei > Exportieren als PDF

## 5. Daten mithilfe von XSLT nachbearbeiten [III] (noch nicht vollautomatisiert)

* Sammelüberschriften für Seitenheader generieren

Seitenumbrüche exportieren, um Pastyliste für Sammelüberschriften zu erstellen.

```
cd src/Papyrillio/BeehiveBundle/Resources/print/
unzip bl.odt content.xml
mv content.xml postscript/content_final.xml
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:postscript/headers.html -s:postscript/content_final.xml -xsl:exportPublicationHeadersPerPage.xsl
```

```
git checkout content.xml
git add postscript/content_final.xml postscript/headers.html
git commit -m 'new BL header pasties for page headers'
git push edelweiss_write master:master
```

Liste der [Sammelüberschriften](https://github.com/Edelweiss/beehive/blob/master/src/Papyrillio/BeehiveBundle/Resources/print/postscript/headers.html).

# Nach dem Druck

Einpflegen der Seitenzahlen der tatsächlichen Printversion in die BL-beehive-Datenbank in das Feld compilationPage

```
cd src/Papyrillio/BeehiveBundle/Resources/print/
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:postscript/pages.html -s:postscript/content_final.xml -xsl:exportPagesToHtml.xsl
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:postscript/pages.sql -s:postscript/content_final.xml -xsl:exportPagesToSql.xsl
mysql -u bl_dev -p bl_dev < postscript/pages.sql
mysql -u bl -p bl < postscript/pages.sql
```

`pages.html` dient zum Debuggen, `pages.sql` enthält den Datenbankimport.

Danach Import in HGV/Aquila mySQL und FileMaker, siehe hier:

https://github.com/Edelweiss/beehive.honey/blob/master/README.md

# Libreoffice XML

## Change Page Format

```
style:master-page-name="bl_5f_PageRightSpecial"
style:page-number="auto"
```

### in table

```
<style:style style:name="Table1" style:family="table" style:master-page-name="bl_5f_PageRightSpecial">
  <style:table-properties style:width="11.7cm" style:page-number="auto" table:align="margins"/>
</style:style>

<style:style style:name="Table1" style:family="table">
  <style:table-properties style:width="11.7cm" table:align="margins"/>
</style:style>
```

### in paragraph

```
<style:style style:name="P14" style:family="paragraph" style:parent-style-name="blPublicationAfterInterspersedHeader" style:master-page-name="bl_5f_PageLeft">
    <style:paragraph-properties style:page-number="auto"/>
</style:style>
```

# Systemgenerierter Sortierschlüssel

Neuordnen von BL-Einträgen einer bestimmten Sammlung und Edition.

Zum Beispiel für BL 13 und P. Lond. 1 (Datenbank-Id: 253)

## 1. Sortierung überprüfen

[Druckvorschau für P. Lond. 1](http://147.142.225.252/bl/app.php/report/print/13/253)

## 2. Algorithmus für Sortierschlüssel anpassen

[Modelklasse für BL-Correction](https://github.com/Edelweiss/beehive/blob/master/src/Papyrillio/BeehiveBundle/Entity/Correction.php#L269)

## 3. Schlüssel neu generieren

[Schlüssel für alle P. Lond. 1-Einträge aktualisieren](http://147.142.225.252/bl/app.php/system/sort/253)