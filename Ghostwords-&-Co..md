# Sortierschlüssel

Formeln können hieraus abgeleitet werden:

https://docs.google.com/spreadsheets/d/1m8ti6e6mRMbrTMy8lDJAqaomeWM1JDE8nyW2rTuOX08/edit?gid=597838776#gid=597838776

* Type (*1 000 000)
* Topic (* 10 000)
* Tab (1000er)

## Type (*1 000 000)
* Neues Wort = 4
* Ghostword = 8

## Topic (* 10 000)
* Personennamen = 8
* Könige, Kaiser, Konsuln 16
* Geographisches und Topographisches = 24
* Monate und Tage = 32
* Religion = 40
* Zivil- und Militärverwaltung = 48
* Steuern = 56
* Berufsbezeichnungen = 64
* Allgemeiner Wortindex = 72
* Fundorte = 80
* Sachen = 88

## Tab
* Lateinisch (und Demotisch) = 3000
* Schadhaft = 7000
* Koptisch = 5000
* Lateinisch = 2000
* Ansonsten der Unicode Point des griechischen Buchstabens


## Technisches
### Google-Formeln
**Type**
```
=IF(A1="Ghostword", 8, 4)
```

**Topic**
```
=IF(B1="Personennamen", 8, IF(B1="Könige, Kaiser, Konsuln", 16, IF(B1="Geographisches und Topographisches", 24, IF(B1="Monate und Tage", 32, IF(B1="Religion", 40, IF(B1="Zivil- und Militärverwaltung", 48, IF(B1="Steuern", 56, IF(B1="Berufsbezeichnungen", 64, IF(B1="Allgemeiner Wortindex", 72, IF(B1="Fundorte", 80, IF(B1="Sachen", 88, 0)))))))))))
```

**Tab**
```
=IF(C1="Lateinisch (und Demotisch)", 3000, IF(C1="Schadhaft", 7000, IF(C1="Koptisch", 5000, IF(C1="Lateinisch", 2000, UNICODE(C1)))))
```
(Bemerke ```UNICODE(C1)``` am Ende der Formel.)

**Kombination der Formel**
```
=CONCATENATE(1000000 * TYPE + 10000 * TOPIC + TAB + GREEK_UNICODE, "_", LEMMA)
```
