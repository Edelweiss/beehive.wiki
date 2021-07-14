# Correction New

## Externe Quellen zuordnen

**Quelle**
`source`
z.B. _17700_

**!!! Registersuche !!!**

**!!! Neuen Registereintrag anlegen !!!**

## BL-Daten eingeben

**Band** `compilation_id` Dropdownbox mit den Werten _I, II 1, II 2, III, IV,… XVI_

**Seite**
`compilation_page`
z.B. _133_

**BL_Ed_Nr** (synchronisiert sich automatisch mit Feld **Edition**)
`editionSort`

**Edition** (synchronisiert sich automatisch mit Feld **BL_Ed_Nr**)
`editionTitle` / `edition` / `edition_id`

**!!! Text !!!** `edition_id` + `text` = tm, hgv, ddb & bl
`text`
z.B. Edition C.P.R. 5 (edition.sort 312000, edition.id 133) + Text 24 = tm: 34844, ddb: cpr;5;24

Aber was passiert mit dieser Info???

schafft es nicht den Text mitzusenden

Eventuell muss auch in Correction.js #form_text durch #correction_new_text ersetzt werden

**!!! Zeile !!!** sollte automatisch eine Eingabehilfe für die Zeichen _R°_ und _V°_ einblenden
`position`

**Eintrag**
`description`

## Aufgaben definieren

**BL**
`task.category = bl` `task.description`
z.B. _rather break up in separate lines?_

**HGV**
`task.category = hgv` `task.description`
z.B. _already in HGV_

**TM**
task.category = tm` `task.description`
z.B. _inform Trismegistos_

**DDB**
`task.category = ddb` `task.description`
z.B. _Add SoSOL: the whole for commentary line_

**APIS**
`task.category = apis` `task.description`
z.B. _noch eine neue_

**BIBLIO**
`task.category = biblio` `task.description`
z.B. _x_

## Bereits vorhandene Korrekturen zu diesem Text