# Normalisierung

## Was ist der Vorteil einer relationalen Datenbank gegenüber Excel?

* These: 20 % der Daten im Unternehmen werden in Excel verwaltet.

* Vorteile der relationalen Datenbank sind: 
* Mit Lese- und Schreibrechten kann der Zugriff in Datenbanken gesteuert werden.
* Datenbanken können viel größere Datenmengen effizienter verwalten. Excel ist begrenzt und wird ebenfalls langsam.
* Bei gleichzeitiger Bearbeitung sind in Excel ggf. Sperrungen der Datei möglich. 
* In Excel sind die Daten redundant. Datenbanken vermeiden Redundanz. Redundanz bedeutet, dass Daten mehrfach gespeichert werden und sich dadurch eventuell widersprechen.

* Beispiel zur Redundanz in Excel:

```
| Vorname | Nachname | PLZ   | Ort    |
| Pit     | Kiff     | 46325 | Borken |
| Till    | Muster   | 46327 | Borken |
```

* In der Beispiel Tabelle widersprechen sich die Postleitzahlen. Es ist unklar, welche Postleitzahl richtig ist. In Datenbanken werden Daten widerspruchsfrei gespeichert.

* Wie speichern wir Daten in einer Datenbank ab, sodass die Fehler oben vermieden werden?

* Beispiel: CD-Sammlung
``` ![image](https://github.com/user-attachments/assets/47554329-564b-4f6f-8696-e96b539c7f11)```

```
| Künstlername | Geburtsdatum | CD-Titel | Label | Land-Kürzel | Land | Liedname | Spieldauer
```


