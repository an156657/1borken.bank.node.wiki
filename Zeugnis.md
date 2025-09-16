Bringe das Zeugnis schrittweise nach 3NF.
![image](https://github.com/user-attachments/assets/893f4149-ca81-4246-afc6-5037a430e8da)

Vorgehen: alle Attribute werden gesammelt:
Zeugnis(Nachname, Vorname, Geburtsdatum, Geburtsort, Beruf, Fachklasse, Schuljahr, Halbjahr, Fehlstd., unentschuldigte Fehlstd., Fächer, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsorts, Lernbereich)

## Bringe die Tabelle nach 1NF
1NF Zeugnis(__Nachname__, __Vorname__, __Schuljahr__, __Halbjahr__, __Geburtsdatum__, __Fächer__, Geburtsort, Beruf, Fachklasse, Fehlstd., unentschuldigte Fehlstd.,  Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsorts, Lernbereich)

## Bringe die Tabelle nach 2NF
Zeugnis(__Nachname__, __Vorname__, __Schuljahr__, __Halbjahr__, __Geburtsdatum__, __Fächer__, Beruf, Fachklasse, Fehlstd., unentschuldigte Fehlstd., Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsorts, Lernbereich)

2NF Student(__Nachname__, __Vorname__, __Geburtsdatum__, Geburtsort)
2NF Zeugnis(__Nachname__, __Vorname__, __Geburtsdatum__, __Zeugnisdatum__, Bestanden, Schulleitung, Bemerkung, Ausstellungsort)
2NF Klasse ( __Fachklasse__, __Schuljahr__, Klassenleitung, Beruf)
2NF Zeugnisfach(__Nachname__, __Vorname__, __Geburtsdatum__, __Zeugnisdatum__, Bestanden, Schulleitung, Bemerkung, Ausstellungsort, Note, Fach)








