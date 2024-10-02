# Sortierschlüssel

Gewichtung der Sortierparameter:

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
* Lateinisch = 2000
* Lateinisch (und Demotisch) = 3000
* Koptisch = 5000
* Schadhaft = 7000
* Ansonsten der Unicode Point des griechischen Buchstabens

## Lemma
(u.U. leicht bereinigte) Form des Wörterbucheintrags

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
=CONCATENATE(1000000 * TYPE + 10000 * TOPIC + TAB, "_", LEMMA)
```

### Beispiele

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>
Ghostword | Allgemeiner Wortindex | ἐ | ἐπιτέλλω “befehlen, auf etwas vertrauen” | 8 | 72 | 7952 | 8727952_ἐπιτέλλω “befehlen, auf etwas vertrauen”
-- | -- | -- | -- | -- | -- | -- | --
Ghostword | Allgemeiner Wortindex | ἔ | ἔρις (ghost für pap.) | 8 | 72 | 7956 | 8727956_ἔρις (ghost für pap.)
Ghostword | Allgemeiner Wortindex | ζ | ζυτουργεῖον | 8 | 72 | 950 | 8720950_ζυτουργεῖον
Ghostword | Allgemeiner Wortindex | ζ | ζυτουργεῖον (kommt in Papyri nicht vor, wohl in anderen Texten attestiert) | 8 | 72 | 950 | 8720950_ζυτουργεῖον (kommt in Papyri nicht vor, wohl in anderen Texten attestiert)
Ghostword | Allgemeiner Wortindex | κ | κα[ι]ν̣όπ[ο]κα (Hapax) abgelehnt | 8 | 72 | 954 | 8720954_κα[ι]ν̣όπ[ο]κα (Hapax) abgelehnt
Ghostword | Allgemeiner Wortindex | κ | κάλκιος | 8 | 72 | 954 | 8720954_κάλκιος
Ghostword | Allgemeiner Wortindex | λ | λίθαργος | 8 | 72 | 955 | 8720955_λίθαργος
Ghostword | Allgemeiner Wortindex | ο | οὐλέριος (ου[λ]αιριον Pap.) | 8 | 72 | 959 | 8720959_οὐλέριος (ου[λ]αιριον Pap.)
Ghostword | Allgemeiner Wortindex | π | πάρολκον | 8 | 72 | 960 | 8720960_πάρολκον
Ghostword | Allgemeiner Wortindex | σ | συνενοικέω | 8 | 72 | 963 | 8720963_συνενοικέω
Ghostword | Berufsbezeichnungen | χ | χαρτάριος | 8 | 64 | 967 | 8640967_χαρτάριος
Ghostword | Geographisches und Topographisches | Θ | Θεαβεννεύς | 8 | 24 | 920 | 8240920_Θεαβεννεύς
Ghostword | Geographisches und Topographisches | Θ | Θεαβέννιος | 8 | 24 | 920 | 8240920_Θεαβέννιος
Ghostword | Geographisches und Topographisches | Θ | Θετηλέννις | 8 | 24 | 920 | 8240920_Θετηλέννις
Ghostword | Geographisches und Topographisches | Τ | Τωτκῶις | 8 | 24 | 932 | 8240932_Τωτκῶις
Ghostword | Personennamen | O | Opter | 8 | 8 | 79 | 8080079_Opter
Ghostword | Personennamen | Ἀ | Ἀκακίας | 8 | 8 | 7944 | 8087944_Ἀκακίας
Ghostword | Personennamen | Ἀ | Ἀνοῦθος | 8 | 8 | 7944 | 8087944_Ἀνοῦθος
Ghostword | Personennamen | Ἀ | Ἀόφις | 8 | 8 | 7944 | 8087944_Ἀόφις
Ghostword | Personennamen | Ζ | Ζῶνος | 8 | 8 | 918 | 8080918_Ζῶνος
Ghostword | Personennamen | Κ | Κοπίθων | 8 | 8 | 922 | 8080922_Κοπίθων
Ghostword | Personennamen | Π | Π̣αγχναῦ{υ}τις | 8 | 8 | 928 | 8080928_Π̣αγχναῦ{υ}τις
Ghostword | Personennamen | Π | Παθερμοίτης | 8 | 8 | 928 | 8080928_Παθερμοίτης
Ghostword | Personennamen | Π | Παλῆτις | 8 | 8 | 928 | 8080928_Παλῆτις
Ghostword | Personennamen | Π | Παταχῆμις | 8 | 8 | 928 | 8080928_Παταχῆμις
Ghostword | Personennamen | Σ | Σενεκθος | 8 | 8 | 931 | 8080931_Σενεκθος
Ghostword | Personennamen | Σ | Στέψις | 8 | 8 | 931 | 8080931_Στέψις
Ghostword | Personennamen | Σ | Σῶνος | 8 | 8 | 931 | 8080931_Σῶνος
Ghostword | Personennamen | Τ | Τράτος | 8 | 8 | 932 | 8080932_Τράτος
Ghostword | Personennamen | Τ | Τέμενος | 8 | 8 | 932 | 8080932_Τέμενος
Ghostword | Personennamen | Φ | Φα̣ρασῆς | 8 | 8 | 934 | 8080934_Φα̣ρασῆς
Ghostword | Personennamen | Φ | Φαλῆτις | 8 | 8 | 934 | 8080934_Φαλῆτις
Ghostword | Personennamen | Φ | Φανῆτις | 8 | 8 | 934 | 8080934_Φανῆτις
Ghostword | Personennamen | Φ | Φιλοτίμιος | 8 | 8 | 934 | 8080934_Φιλοτίμιος
Ghostword | Personennamen | Ψ | Ψέσιος | 8 | 8 | 936 | 8080936_Ψέσιος
Ghostword | Religion | Β | Βαχεῖον | 8 | 40 | 914 | 8400914_Βαχεῖον
Ghostword | Zivil- und Militärverwaltung | U | Und noch einer | 8 | 48 | 85 | 8480085_Und noch einer
Ghostword | Zivil- und Militärverwaltung | π | προσεπίτροπος | 8 | 48 | 960 | 8480960_προσεπίτροπος
Neues Wort | Allgemeiner Wortindex | ἁ | ἁγιαστήριον (neu für pap) | 4 | 72 | 7937 | 4727937_ἁγιαστήριον (neu für pap)
Neues Wort | Allgemeiner Wortindex | ἀ | ἀπέκδικος | 4 | 72 | 7936 | 4727936_ἀπέκδικος
Neues Wort | Allgemeiner Wortindex | ἀ | ἀπότακτος | 4 | 72 | 7936 | 4727936_ἀπότακτος
Neues Wort | Allgemeiner Wortindex | ἀ | ἀργενταρίτης | 4 | 72 | 7936 | 4727936_ἀργενταρίτης
Neues Wort | Allgemeiner Wortindex | ε | εἰσενδείκνυμι | 4 | 72 | 949 | 4720949_εἰσενδείκνυμι
Neues Wort | Allgemeiner Wortindex | ἐ | ἐχιναλικός (?) | 4 | 72 | 7952 | 4727952_ἐχιναλικός (?)
Neues Wort | Allgemeiner Wortindex | ζ | ζευτλωφακᾶς (l. σευτλοφακᾶς oder σευτλοφαγᾶς) / ζευτλωφάκος (l. σευτλοφάγος) | 4 | 72 | 950 | 4720950_ζευτλωφακᾶς (l. σευτλοφακᾶς oder σευτλοφαγᾶς) / ζευτλωφάκος (l. σευτλοφάγος)
Neues Wort | Allgemeiner Wortindex | κ | καθαροποιΐα | 4 | 72 | 954 | 4720954_καθαροποιΐα
Neues Wort | Allgemeiner Wortindex | κ | καμηλίων (καμιλω Pap.) | 4 | 72 | 954 | 4720954_καμηλίων (καμιλω Pap.)
Neues Wort | Allgemeiner Wortindex | κ | κτήτωρ | 4 | 72 | 954 | 4720954_κτήτωρ
Neues Wort | Allgemeiner Wortindex | λ | λιγύριον | 4 | 72 | 955 | 4720955_λιγύριον
Neues Wort | Allgemeiner Wortindex | μ | μεγαλοπρεπέστατος | 4 | 72 | 956 | 4720956_μεγαλοπρεπέστατος
Neues Wort | Allgemeiner Wortindex | ν | νούμερος | 4 | 72 | 957 | 4720957_νούμερος
Neues Wort | Allgemeiner Wortindex | ο | οὐδός (οδω Pap.) [neu für pap.] | 4 | 72 | 959 | 4720959_οὐδός (οδω Pap.) [neu für pap.]
Neues Wort | Allgemeiner Wortindex | ο | οὐσία | 4 | 72 | 959 | 4720959_οὐσία
Neues Wort | Allgemeiner Wortindex | π | πλαγία | 4 | 72 | 960 | 4720960_πλαγία
Neues Wort | Allgemeiner Wortindex | σ | συμμίσθωσις (συνμ- Pap.) | 4 | 72 | 963 | 4720963_συμμίσθωσις (συνμ- Pap.)
Neues Wort | Allgemeiner Wortindex | χ | χωρίον | 4 | 72 | 967 | 4720967_χωρίον
Neues Wort | Berufsbezeichnungen | β | βοέμπορος | 4 | 64 | 946 | 4640946_βοέμπορος
Neues Wort | Berufsbezeichnungen | ζ | ζευτλωφακᾶς (l. σευτλοφακᾶς oder σευτλοφαγᾶς) / ζευτλωφάκος (l. σευτλοφάγος) | 4 | 64 | 950 | 4640950_ζευτλωφακᾶς (l. σευτλοφακᾶς oder σευτλοφαγᾶς) / ζευτλωφάκος (l. σευτλοφάγος)
Neues Wort | Berufsbezeichnungen | σ | σαγματᾶς, “Sattler” | 4 | 64 | 963 | 4640963_σαγματᾶς, “Sattler”
Neues Wort | Geographisches und Topographisches | Β | Βάχθιος (Bḥdt, Apollonopolis) | 4 | 24 | 914 | 4240914_Βάχθιος (Bḥdt, Apollonopolis)
Neues Wort | Geographisches und Topographisches | Μ | Μαστι̣γ̣γ̣ι̣φ(όρου) oder Μαστι̣γ̣ν̣[ο]φ(όρ̣ου) | 4 | 24 | 924 | 4240924_Μαστι̣γ̣γ̣ι̣φ(όρου) oder Μαστι̣γ̣ν̣[ο]φ(όρ̣ου)
Neues Wort | Geographisches und Topographisches | Ψ | Ψινόλ | 4 | 24 | 936 | 4240936_Ψινόλ
Neues Wort | Geographisches und Topographisches | Ὤ | Ὤκεως | 4 | 24 | 8044 | 4248044_Ὤκεως
Neues Wort | Personennamen | 5 | 5 | 4 | 8 | 53 | 4080053_5
Neues Wort | Personennamen | 6 | 6 | 4 | 8 | 54 | 4080054_6
Neues Wort | Personennamen | Ἀ | Ἀκαβίας | 4 | 8 | 7944 | 4087944_Ἀκαβίας
Neues Wort | Personennamen | Ἀ | Ἀμπελίου | 4 | 8 | 7944 | 4087944_Ἀμπελίου
Neues Wort | Personennamen | Α | Αὐρήλιος | 4 | 8 | 913 | 4080913_Αὐρήλιος
Neues Wort | Personennamen | Β | Βαστειῶς | 4 | 8 | 914 | 4080914_Βαστειῶς
Neues Wort | Personennamen | Ζ | Ζαννος | 4 | 8 | 918 | 4080918_Ζαννος
Neues Wort | Personennamen | Θ | Θινπατκναῦς (Var. für Θινπατχναῦς) | 4 | 8 | 920 | 4080920_Θινπατκναῦς (Var. für Θινπατχναῦς)
Neues Wort | Personennamen | Θ | Θινπατκναῦτις (Var. für Θινπατχναῦτις) | 4 | 8 | 920 | 4080920_Θινπατκναῦτις (Var. für Θινπατχναῦτις)
Neues Wort | Personennamen | Θ | Θινπατχναῦς | 4 | 8 | 920 | 4080920_Θινπατχναῦς
Neues Wort | Personennamen | Κ | Κανβέλις | 4 | 8 | 922 | 4080922_Κανβέλις
Neues Wort | Personennamen | Κ | Κλιτομένο̣υ̣ς | 4 | 8 | 922 | 4080922_Κλιτομένο̣υ̣ς
Neues Wort | Personennamen | Μ | Μαρνίτης | 4 | 8 | 924 | 4080924_Μαρνίτης
Neues Wort | Personennamen | Ν | Νεσεῦς | 4 | 8 | 925 | 4080925_Νεσεῦς
Neues Wort | Personennamen | Π | Πατρικία | 4 | 8 | 928 | 4080928_Πατρικία
Neues Wort | Personennamen | Π | Παχναῦτις | 4 | 8 | 928 | 4080928_Παχναῦτις
Neues Wort | Personennamen | Φ | Φαλήυις new name | 4 | 8 | 934 | 4080934_Φαλήυις new name
Neues Wort | Personennamen | Φ | Φλάουιος | 4 | 8 | 934 | 4080934_Φλάουιος
Neues Wort | Zivil- und Militärverwaltung | ἀ | ἀπέκδικος | 4 | 48 | 7936 | 4487936_ἀπέκδικος
Neues Wort | Zivil- und Militärverwaltung | ἀ | ἀργενταρίτης | 4 | 48 | 7936 | 4487936_ἀργενταρίτης
Neues Wort | Zivil- und Militärverwaltung | ἄ | ἄρχων | 4 | 48 | 7940 | 4487940_ἄρχων
Neues Wort | Zivil- und Militärverwaltung | κ | κελλαρίτης | 4 | 48 | 954 | 4480954_κελλαρίτης
Neues Wort | Zivil- und Militärverwaltung | ν | νούμερος | 4 | 48 | 957 | 4480957_νούμερος
Neues Wort | Zivil- und Militärverwaltung | π | παλαιστρατιώτης | 4 | 48 | 960 | 4480960_παλαιστρατιώτης



