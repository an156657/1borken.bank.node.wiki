# Normalisierung

## Was ist der Vorteil einer relationalen Datenbank gegenüber Excel?

* These: 20 % der Daten im Unternehmen werden in Excel verwaltet.

* Vorteile der relationalen Datenbank sind: 
* Mit Lese- und Schreibrechten kann der Zugriff in Datenbanken gesteuert werden.
* Datenbanken können viel größere Datenmengen effizienter verwalten. Excel ist begrenzt und wird ebenfalls langsam.
* Bei gleichzeitiger Bearbeitung sind in Excel ggf. Sperrungen der Datei möglich. 
* In Excel sind die Daten redundant. Datenbanken vermeiden Redundanz. Redundanz bedeutet, dass Daten mehrfach gespeichert werden und sich dadurch eventuell widersprechen.
* In Datenbanken kann man verhindern, dass Daten versehentlich gelöscht werden, die an anderer Stelle noch benötigt werden.


## Beispiel zur Redundanz in Excel:

```
| Vorname | Nachname | PLZ   | Ort    |
| Pit     | Kiff     | 46325 | Borken |
| Till    | Muster   | 46327 | Borken |
```

* In der Beispiel Tabelle widersprechen sich die Postleitzahlen. Es ist unklar, welche Postleitzahl richtig ist. In Datenbanken werden Daten widerspruchsfrei gespeichert.

## Wie speichern wir Daten in einer Datenbank ab, sodass die Fehler oben vermieden werden?

## Beispiel: CD-Sammlung
![image](https://github.com/user-attachments/assets/47554329-564b-4f6f-8696-e96b539c7f11)

## Die Daten werden nun schrittweise für die Datenbank aufbereitet.
1. Die Daten werden in die erste Normalform (1NF) gebracht. 
2. Die Daten werden in die zweite Normalform (2NF) gebracht.
3. Die Daten werden in die dritte Normalform (3NF) gebracht.

* Es gilt: eine Tabelle ist in 3NF, wenn sie die Forderungen der 3NF erfüllt und bereits in 2NF ist.  
* Es gilt: eine Tabelle ist in 2NF, wenn sie die Forderungen der 2NF erfüllt und bereits in 1NF ist.

## Forderungen der 1NF:
Um 1NF zu erreichen, müssen 4 wichtige Bedingungen erfüllt werden:
* Jede Zeile muss eindeutig identifizierbar sein. Dies geschieht durch Primärschlüssel (primary key)
* Werte in Zellen müssen atomar sein. Das heißt nicht weiter teilbar.
* Keine Listen oder Tabellen oder Aufzählungen in einer Zelle. Keine mehrfach vorkommenden Spalten.

### Wir bringen die CD-Sammlung in Schritt 1 nach 1NF:
* Problem 1: Die Liednamen werden hier aufgezählt.
* Problemlösung: Die Aufzählung wird aufgelöst, indem für jedes Lied eine weitere Zeile hinzugefügt wird.

* Problem 2: Die Spalten müssen eindeutig identifizierbar sein-
* Problemlösung: Künstlername + CD-Titel + Liedname werden zum zusammengesetzten pk.

```
| Künstlername | Geburtsdatum | CD-Titel       | Label | Land-Kürzel | Land     | Liedname         | Spieldauer |
| Santana      | 20-07-1947   | Best of Santana| TCM   | BRA         | Brasilien| Black magic woman| 56:32      |
| Santana      | 20-07-1947   | Best of Santana| TCM   | BRA         | Brasilien| Europa           | 56:32      | 
| Santana      | 20-07-1947   | Best of Santana| TCM   | BRA         | Brasilien| Aqua Marine      | 56:32      | 
| Santana      | 20-07-1947   | Best of Santana| TCM   | BRA         | Brasilien| Saba Pa Ti       | 56:32      | 
```


* CD-Sammlung (__Künstlername__, Geburtsdatum, __CD-Titel__, Label, Land-Kürzel, Land, __Liedname__, Spieldauer)

## Forderungen der 2NF:
* Die Tabelle muss sich bereits in der 1NF befinden.
* Alle Nicht-Schlüssel-Attribute müssen vollständig abhängig vom Primärschlüssel der Tabelle sein.
* Für jedes Nicht-Schlüssel-Attribut wird die Frage gestellt: Können sie mir den Wert nennen, wenn ich nur einen Teil des zusammengesetzten Primärschlüssels gebe?

* Konkret: Können sie mir das Geburtsdatum nennen, wenn ich den Künstlername Santana gebe?
* Antwort: Ja. Also hängt das Geburtsdatum nur vom Künstlernamen ab.

* Wenn die Antwort "Ja" ist, dann wird jetzt das Nicht-Schlüssel-Attribut in eine neue Tabelle verschoben.
* Der Künstlername wird zu Primärschlüssel-Attribut der neuen Tabelle.
* Die Tabellen sehen jetzt so aus:
´´´
2NF CD-Sammlung (__Künstlername__, __CD-Titel__, __Liedname__)
2NF Künstler (__Künstlername__, Geburtsdatum)
2NF KünstlerCD (__Künstlername__, __CD-Titel__, Label, Land-Kürzel, Land, Spieldauer)

´´´
## Forderungen der 3NF nach Codd
* Tabelle muss in 2NF sein.
* Es darf keine Abhängigkeiten zwischen Nicht-Schlüssel-Attributen geben.
* Für jedes Nicht-Schlüssel-Attribut ist die Frage: Können sie mir den Wert nennen, wenn ich den Wert eines anderen Nicht-Schlüssel-Attribut gebe?
* Konkret: Können sie mir das Land nennen, wenn ich ihnen "DE" gebe?

´´´ 
* 3NF CD-Sammlung (__Künstlername__, __CD-Titel__, __Liedname__)
* 3NF Künstler (__Künstlername__, Geburtsdatum)
* 3NF KünstlerCD (__Künstlername__, __CD-Titel__, Label, Spieldauer)
* 3NF Land (__Land-Kürzel__, Land)
* 3NF Label (__Label__, Land-Kürzel)
´´´ 

* Die Tabelle CD-Sammlung hat keine Nicht-Schlüssel-Attribute. Also ist die Tabelle automatisch in 3NF, sobald sie in 2NF ist.
* Die Tabelle Künstler hat nur ein Nicht-Schlüssel-Attribut. Also ist die Tabelle automatisch in 3NF, sobald sie in 2NF ist.
* Das Land ist abhängig vom Land-Kürzel. Konkret: Wenn ich "DE" gebe, dann ist die Antwort eindeutig "Deutschland".
* Das abhängige Attribut wird nun ausgeschnitten und in eine neue Tabelle eingefügt.
* Dasjenige Attribut, von dem das abhängige abhängt, wird zum Schlüssel in der neuen Tabelle.