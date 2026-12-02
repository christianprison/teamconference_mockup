# Teamkonferenz – Anforderungen an das Formular

| | |
|---|---|
| **Gegenstand** | Neuer Kartenreiter „Team Konferenz“ im Arztarbeitsplatz (iMedOne) |
| **Stand** | 02.12.2026 |
| **Status** | Entwurf, abgestimmt am klickbaren Prototyp |
| **Prototyp** | https://christianprison.github.io/teamconference_mockup/ |
| **Quellcode** | https://github.com/christianprison/teamconference_mockup |

---

## 1. Zweck

Teamkonferenzen werden heute außerhalb des KIS dokumentiert. Das Formular soll
die Vorbereitung und die Ergebnisdokumentation einer Teamkonferenz vollständig
im Arztarbeitsplatz abbilden: Die seit der letzten Teamkonferenz entstandenen
Journaleinträge der beteiligten Berufsgruppen werden je Patient gebündelt
angezeigt, und die in der Konferenz getroffenen Entscheidungen werden unmittelbar
daneben erfasst. Die Entscheidungen werden unmittelbar als Journaleinträge im
Patientenjournal geführt.

## 2. Einordnung in den Arbeitsplatz

Das Formular ist ein Kartenreiter innerhalb eines Arbeitsplatzes und steht
gleichrangig neben bestehenden Reitern wie „Einstufung“, „Journal“ oder
„Laborbefunde“.

| Nr. | Anforderung | Priorität |
|---|---|---|
| A-01 | Der Kartenreiter trägt die Bezeichnung „Team Konferenz“. | MUSS |
| A-02 | Das Formular besitzt keine Unter-Kartenreiter. | MUSS |
| A-03 | Der Inhalt des Formulars ist **unabhängig** vom in der Objektliste gewählten Fall. Ein Fallwechsel verändert weder die Tagesordnung noch die angezeigten Daten, und eine Bedienhandlung im Formular verändert die Fallauswahl nicht. | MUSS |
| A-04 | Wechselt der Fokus in der Ergebnisliste des Infomanagers, scrollt das Formular automatisch zum Abschnitt dieses Patienten, sofern er auf der Tagesordnung steht. Der Inhalt des Formulars bleibt dabei unverändert (siehe A-03); es handelt sich allein um eine Navigationshilfe. | KANN |

> **Hinweis zur Abgrenzung:** Objektliste und Kerninfo bleiben unverändert und
> sind nicht Gegenstand dieser Anforderungen. Sie erscheinen im Prototyp nur,
> um den Kontext zu zeigen.

## 3. Aufbau des Formulars

Das Formular ist von oben nach unten in vier Bereiche gegliedert:

1. Überschrift der Konferenz
2. Teilnehmende
3. Allgemeine, nicht patientenbezogene Einträge
4. Patientenabschnitte mit Themen und Entscheidungen

### 3.1 Überschrift

| Nr. | Anforderung | Priorität |
|---|---|---|
| B-01 | Die Überschrift lautet „Team Konferenz vom &lt;Datum&gt;“. | MUSS |
| B-02 | Unterhalb der Überschrift werden Beginn, Ort und die Anzahl der Patientinnen und Patienten auf der Tagesordnung angezeigt. | SOLL |

### 3.2 Teilnehmende

| Nr. | Anforderung | Priorität |
|---|---|---|
| C-01 | Die Teilnehmenden werden in einem mehrzeiligen Freitextfeld erfasst. | MUSS |
| C-02 | Das Feld wird beim Anlegen der Konferenz vorbelegt mit den Namen der Erfasser jener Journaleinträge, die für diese Teamkonferenz herangezogen werden (siehe 3.5). | MUSS |
| C-03 | Die Vorbelegung ist während der Konferenz frei änderbar: Namen können ergänzt und entfernt werden, etwa bei Abwesenheit oder bei Hospitanten. | MUSS |
| C-04 | Die Vorbelegung nennt je Person zusätzlich das Kürzel, mit dem sie Journaleinträge zeichnet. | SOLL |
| C-05 | Die Vorbelegung nennt je Person zusätzlich Titel und Rolle bzw. Berufsgruppe (z. B. Oberärztin Neurologie, Pflegefachkraft, Physiotherapeut). | KANN |
| C-06 | Eine gesonderte Anwesenheitskennzeichnung je Person entfällt; Abweichungen werden unmittelbar im Feld selbst oder im Freitextfeld nach 3.3 festgehalten. | Festlegung |

**Annahme zur Vorbelegung:** Wer seit der letzten Teamkonferenz Journaleinträge
zu einem Patienten der Tagesordnung erfasst hat, nimmt – sofern im Dienst –
auch an der Teamkonferenz teil.

**Begründung der Freitextlösung:** Welche Berufsgruppen tatsächlich beteiligt
waren, bleibt über die referenzierten Journaleinträge (siehe H-04) strukturiert
nachvollziehbar. Eine zusätzlich strukturierte Teilnehmerliste mit Verweis auf
Benutzerkonten wäre daher Pflegeaufwand ohne erkennbaren Zusatznutzen.

### 3.3 Allgemeine Einträge

| Nr. | Anforderung | Priorität |
|---|---|---|
| D-01 | Ein mehrzeiliges Freitextfeld nimmt Einträge auf, die keinen einzelnen Patienten betreffen (Abwesenheiten, organisatorische Absprachen, Hinweise an das Team). | MUSS |
| D-02 | Das Feld ist als „Allgemeine Einträge (nicht patientenbezogen)“ beschriftet und mit einem erläuternden Hinweis versehen. | SOLL |
| D-03 | Der Inhalt des Feldes wird an der Teamkonferenz gespeichert und **nicht** in ein Patientenjournal geschrieben. | MUSS |

### 3.4 Patientenabschnitte

| Nr. | Anforderung | Priorität |
|---|---|---|
| E-01 | Auf der Tagesordnung stehen alle Fälle der Station, für die seit der letzten Teamkonferenz Journaleinträge erfasst wurden. Die Station ergibt sich aus dem Arbeitsplatzkontext, nicht aus der Fallzuordnung. | MUSS |
| E-02 | Die Abschnitte sind alphabetisch nach Nachname, Vorname sortiert. | MUSS |
| E-03 | Je Patient existiert ein eigener Abschnitt, getrennt durch einen Separator mit Patientenname und Fall-Nr. | MUSS |
| E-04 | Der Separator zeigt zusätzlich Geburtsdatum und Zimmer. | SOLL |
| E-05 | Der Separator zeigt an, wie viele Entscheidungen für diesen Patienten bereits erfasst sind (z. B. „2 von 4 Entscheidungen erfasst“). | KANN |
| E-06 | Abschnitte lassen sich einzeln auf- und zuklappen. Das Bedienelement ist ein Pfeil **links** im Separator, entsprechend der Konvention in iMedOne. | MUSS |
| E-07 | Mehrere Abschnitte dürfen gleichzeitig geöffnet sein. | MUSS |
| E-08 | Ein Schieber „Kompakt“ klappt alle Abschnitte zu; beim Ausschalten werden alle Abschnitte wieder geöffnet. | MUSS |
| E-09 | Der Schieber zeigt den Zustand „Kompakt“ auch dann an, wenn alle Abschnitte durch Einzelklicks zugeklappt wurden. | SOLL |

### 3.5 Themen und Entscheidungen

Innerhalb eines geöffneten Patientenabschnitts steht eine Tabelle mit drei Spalten:

| Spalte | Inhalt |
|---|---|
| Thema | Journalthema bzw. Berufsgruppe, z. B. Logopädie, Ergotherapie, Physiotherapie, Psychologie |
| Journaleinträge seit der letzten Teamkonferenz | Alle Journaleinträge des Patienten zu diesem Thema aus dem Betrachtungszeitraum, je Eintrag mit Datum, Kürzel und Text |
| Entscheidung | Eingabefeld zur Erfassung der in der Konferenz getroffenen Entscheidung |

| Nr. | Anforderung | Priorität |
|---|---|---|
| F-01 | Die Themenliste entsteht je Patient dynamisch aus den Themen, zu denen seit der letzten Teamkonferenz Journaleinträge erfasst wurden. Themen ohne Einträge werden nicht angezeigt. | MUSS |
| F-02 | Der Betrachtungszeitraum beginnt mit der letzten Teamkonferenz. Existiert keine vorherige Teamkonferenz – etwa unmittelbar nach Freischaltung des Moduls –, werden die Einträge der letzten 10 Tage herangezogen. | MUSS |
| F-03 | Journaleinträge werden chronologisch aufsteigend dargestellt und sind im Formular nicht änderbar. | MUSS |
| F-04 | Die Entscheidung wird je Patient **und** Thema erfasst (ein Eingabefeld pro Zeile). | MUSS |
| F-05 | Jede erfasste Entscheidung wird als Journaleintrag im Patientenjournal geführt, unter dem eigenen Thema „Teamkonferenz“ und mit der Signatur des angemeldeten Benutzers. Der Eintrag entsteht bereits beim Speichern des Formulars, zunächst ohne Abschluss. | MUSS |
| F-06 | Solange die zugehörigen Journaleinträge nicht abgeschlossen sind, sind die Entscheidungen änderbar; eine Änderung ändert den jeweiligen Journaleintrag. Mit dem Formularabschluss entfällt die Änderbarkeit. Eine Änderungshistorie ist nicht erforderlich. | MUSS |

## 4. Aktionen

| Nr. | Anforderung | Priorität |
|---|---|---|
| G-01 | „Speichern“ sichert den Bearbeitungsstand, ohne die Konferenz abzuschließen. Die erfassten Entscheidungen werden dabei als noch nicht abgeschlossene Journaleinträge im Patientenjournal gespeichert (siehe F-05); ein gesonderter Zwischenspeicher für Entscheidungen entfällt damit. | MUSS |
| G-02 | „Verwerfen“ verwirft die seit dem letzten Speichern erfassten Eingaben. | MUSS |
| G-03 | „Formularabschluss setzen“ schließt die Teamkonferenz ab. Der Abschluss kaskadiert in die zugehörigen Journaleinträge: Diese werden ebenfalls abgeschlossen und sind danach nicht mehr änderbar. | MUSS |

„Stornieren“ sowie das Zurücknehmen des Formularabschlusses entsprechen dem
Standardverhalten von iMedOne-Formularen und werden über die Formularrechte
gesteuert; sie werden hier nicht gesondert spezifiziert.

## 5. Datenhaltung

Die fachlichen Anforderungen lassen sich nicht allein aus vorhandenen
Journalstrukturen abbilden; die Teamkonferenz benötigt eigene Datenstrukturen.
Die konkrete Ausgestaltung (Tabellen, Schlüssel, Indizes) ist Gegenstand der
technischen Spezifikation.

| Nr. | Anforderung | Priorität |
|---|---|---|
| H-01 | Die Teamkonferenz wird als eigenes Datenobjekt geführt, mit Datum, Beginn, Ort, Bezug zur Station, Status (in Bearbeitung / abgeschlossen) und den allgemeinen Einträgen nach D-01. | MUSS |
| H-02 | Die Teilnehmenden werden als Text am Datenobjekt der Teamkonferenz gespeichert. | MUSS |
| H-03 | Der Entscheidungstext wird nicht zusätzlich an der Teamkonferenz gehalten. Das Datenobjekt referenziert je Patient und Thema den Journaleintrag, der die Entscheidung trägt. | MUSS |
| H-04 | Die Journaleinträge, die der Teamkonferenz zugrunde liegen, werden referenziert, damit nachvollziehbar bleibt, auf welcher Grundlage entschieden wurde. | SOLL |
| H-05 | Je Station wird der Zeitpunkt der letzten abgeschlossenen Teamkonferenz geführt, da er den Betrachtungszeitraum nach F-02 und die Tagesordnung nach E-01 bestimmt. | MUSS |

## 6. Darstellung

| Nr. | Anforderung | Priorität |
|---|---|---|
| I-01 | Die Darstellung folgt den Konventionen von iMedOne (Feldraster, Beschriftungen, Pfeilrichtung, Anordnung der Schaltflächen). | MUSS |

## 7. Ausgabe

| Nr. | Anforderung | Priorität |
|---|---|---|
| J-01 | Die Ausgabe der Teamentscheidungen erfolgt über den bestehenden Journalbericht; eine eigene Ausgabefunktion im Formular ist dafür nicht erforderlich, da die Entscheidungen als Journaleinträge geführt werden. | Festlegung |
| J-02 | Ein Druck bzw. Export der Teamkonferenz als Ganzes – mit Teilnehmenden, allgemeinen Einträgen und allen Patientenabschnitten – bleibt einer späteren Ausbaustufe vorbehalten. | KANN |

## 8. Abgrenzung

Nicht Gegenstand dieses Formulars:

- Terminplanung und Einladung zur Teamkonferenz
- Änderung von vor der Teamkonferenz erfassten Journaleinträgen (nur lesende Anzeige)
- Rollen- und Rechtekonzept (über die Formularrechte in iMedOne gesteuert)

## 9. Zum Prototyp

Der Prototyp ist bewusst im Stil einer Bleistiftzeichnung gehalten. Er zeigt
Struktur, Feldlogik und Bedienung; Farben, Abstände und Schriften sind **nicht**
Teil des Vorschlags und werden erst bei der Ausgestaltung festgelegt.

Bedienbar sind im Prototyp:

- Wechsel der Kartenreiter
- Auf- und Zuklappen einzelner Patientenabschnitte sowie der Schieber „Kompakt“
- Erfassen von Entscheidungen und allgemeinen Einträgen (werden im Browser zwischengespeichert)
- Auswahl eines Falls in der Objektliste, der die Kerninfo aktualisiert

Nur zu Abstimmungszwecken enthalten und kein Bestandteil des Entwurfs sind die
farbigen Bedienelemente oben rechts: die Umschaltung zwischen Deutsch und
Englisch sowie die Anzeige des Versionsstands.

Alle im Prototyp sichtbaren Personen-, Fall- und Befunddaten sind frei erfunden.
