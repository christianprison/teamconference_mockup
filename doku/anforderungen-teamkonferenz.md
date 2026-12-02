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
im Arztarbeitsplatz abbilden: Die in der zurückliegenden Woche entstandenen
Journaleinträge der beteiligten Berufsgruppen werden je Patient gebündelt
angezeigt, und die in der Konferenz getroffenen Entscheidungen werden unmittelbar
daneben erfasst.

## 2. Einordnung in den Arbeitsplatz

Das Formular ist ein Kartenreiter innerhalb eines Arbeitsplatzes und steht
gleichrangig neben bestehenden Reitern wie „Einstufung“, „Journal“ oder
„Laborbefunde“.

| Nr. | Anforderung | Priorität |
|---|---|---|
| A-01 | Der Kartenreiter trägt die Bezeichnung „Team Konferenz“. | MUSS |
| A-02 | Das Formular besitzt keine Unter-Kartenreiter. | MUSS |
| A-03 | Das Formular ist **unabhängig** vom in der Objektliste gewählten Fall. Ein Fallwechsel verändert den Inhalt des Formulars nicht, und eine Bedienhandlung im Formular verändert die Fallauswahl nicht. | MUSS |
| A-04 | Objektliste, Kerninfo und Kartenreiterleiste bleiben beim Scrollen im Formular sichtbar. | SOLL |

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
| C-01 | Die Teilnehmenden der Konferenz werden mit Name und Rolle/Berufsgruppe aufgelistet (z. B. Oberärztin Neurologie, Pflegefachkraft, Physiotherapeut, Ergotherapeutin, Logopäde, Psychologin). | MUSS |
| C-02 | Je Teilnehmer wird das Kürzel angezeigt, mit dem die Person Journaleinträge zeichnet. | SOLL |
| C-03 | Die Anwesenheit wird **nicht** je Person angekreuzt; Abwesenheiten werden im Freitextfeld nach 3.3 festgehalten. | Entscheidung |

**Offen:** Woher die Teilnehmerliste stammt – manuelle Pflege je Konferenz,
Vorbelegung aus einer Teamzuordnung der Station oder Übernahme aus der
Vorkonferenz.

### 3.3 Allgemeine Einträge

| Nr. | Anforderung | Priorität |
|---|---|---|
| D-01 | Ein mehrzeiliges Freitextfeld nimmt Einträge auf, die keinen einzelnen Patienten betreffen (Abwesenheiten, organisatorische Absprachen, Hinweise an das Team). | MUSS |
| D-02 | Das Feld ist als „Allgemeine Einträge (nicht patientenbezogen)“ beschriftet und mit einem erläuternden Hinweis versehen. | SOLL |

### 3.4 Patientenabschnitte

| Nr. | Anforderung | Priorität |
|---|---|---|
| E-01 | Je Patient auf der Tagesordnung existiert ein eigener Abschnitt, getrennt durch einen Separator mit Patientenname und Fall-Nr. | MUSS |
| E-02 | Der Separator zeigt zusätzlich Geburtsdatum und Zimmer. | SOLL |
| E-03 | Der Separator zeigt an, wie viele Entscheidungen für diesen Patienten bereits erfasst sind (z. B. „2 von 4 Entscheidungen erfasst“). | KANN |
| E-04 | Abschnitte lassen sich einzeln auf- und zuklappen. Das Bedienelement ist ein Pfeil **links** im Separator, entsprechend der Konvention in iMedOne. | MUSS |
| E-05 | Mehrere Abschnitte dürfen gleichzeitig geöffnet sein. | MUSS |
| E-06 | Ein Schieber „Kompakt“ klappt alle Abschnitte zu; beim Ausschalten werden alle Abschnitte wieder geöffnet. | MUSS |
| E-07 | Der Schieber zeigt den Zustand „Kompakt“ auch dann an, wenn alle Abschnitte durch Einzelklicks zugeklappt wurden. | SOLL |

**Offen:** Welche Patienten auf der Tagesordnung stehen – Übernahme aller Fälle
der Station, manuelle Auswahl bei Anlage der Konferenz oder Übernahme aus der
Vorkonferenz. Ebenso offen ist die Sortierreihenfolge (Prototyp: wie Objektliste).

### 3.5 Themen und Entscheidungen

Innerhalb eines geöffneten Patientenabschnitts steht eine Tabelle mit drei Spalten:

| Spalte | Inhalt |
|---|---|
| Thema | Berufsgruppe bzw. Journalthema: Logopädie, Ergotherapie, Physiotherapie, Psychologie |
| Journaleinträge der letzten Woche | Alle Journaleinträge des Patienten zu diesem Thema aus dem Betrachtungszeitraum, je Eintrag mit Datum, Kürzel und Text |
| Entscheidung | Leeres Eingabefeld zur Erfassung der in der Konferenz getroffenen Entscheidung |

| Nr. | Anforderung | Priorität |
|---|---|---|
| F-01 | Je Thema wird genau eine Tabellenzeile angezeigt, auch wenn für das Thema keine Journaleinträge vorliegen. | MUSS |
| F-02 | Liegen keine Einträge vor, erscheint der Hinweis „keine Einträge im Zeitraum“. | SOLL |
| F-03 | Journaleinträge werden chronologisch aufsteigend dargestellt und sind lesend, nicht änderbar. | MUSS |
| F-04 | Die Entscheidung wird je Patient **und** Thema erfasst (ein Eingabefeld pro Zeile). | MUSS |
| F-05 | Der Betrachtungszeitraum umfasst die zurückliegende Woche. | MUSS |

**Offen:**

- Ist die Themenliste fest (vier Themen) oder je Station/Fachabteilung konfigurierbar?
- Wird der Betrachtungszeitraum fest auf sieben Tage gesetzt oder auf den Zeitraum seit der letzten Teamkonferenz des Patienten?
- Sollen Entscheidungen als Journaleintrag in die Akte zurückgeschrieben werden, und wenn ja, unter welchem Thema und mit welcher Signatur?
- Dürfen Entscheidungen nach Abschluss der Konferenz noch geändert werden, und ist dafür eine Historie zu führen?

## 4. Aktionen

| Nr. | Anforderung | Priorität |
|---|---|---|
| G-01 | „Konferenz speichern“ schließt die Erfassung ab und schreibt alle Eingaben fest. | MUSS |
| G-02 | „Zwischenspeichern“ sichert den Bearbeitungsstand, ohne die Konferenz abzuschließen. | MUSS |
| G-03 | „Abbrechen“ verwirft die Eingaben nach Rückfrage. | MUSS |

**Offen:** Ob eine abgeschlossene Konferenz gesperrt wird und wer sie
gegebenenfalls wieder öffnen darf.

## 5. Darstellung und Bedienung

| Nr. | Anforderung | Priorität |
|---|---|---|
| H-01 | Der Formularbereich wächst und schrumpft mit seinem Inhalt; es entsteht kein eigener Rollbereich innerhalb des Formulars. | SOLL |
| H-02 | Die Bedienung ist vollständig mit der Tastatur möglich (Reiterwechsel, Auf- und Zuklappen, Felder). | SOLL |
| H-03 | Die Darstellung folgt den Konventionen von iMedOne (Feldraster, Beschriftungen, Pfeilrichtung, Schaltflächenanordnung). | MUSS |

## 6. Abgrenzung

Nicht Gegenstand dieses Formulars:

- Terminplanung und Einladung zur Teamkonferenz
- Erfassung oder Änderung von Journaleinträgen (nur lesende Anzeige)
- Druck- und Exportfunktionen
- Rollen- und Rechtekonzept (wird gesondert festgelegt)

## 7. Zum Prototyp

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

## 8. Offene Punkte im Überblick

| Nr. | Offener Punkt | Abschnitt |
|---|---|---|
| O-01 | Herkunft und Pflege der Teilnehmerliste | 3.2 |
| O-02 | Dokumentation der Anwesenheit nur im Freitext? | 3.2 |
| O-03 | Zusammenstellung und Sortierung der Tagesordnung | 3.4 |
| O-04 | Themenliste fest oder konfigurierbar | 3.5 |
| O-05 | Definition des Betrachtungszeitraums | 3.5 |
| O-06 | Rückschreiben der Entscheidungen ins Journal | 3.5 |
| O-07 | Änderbarkeit und Historie nach Abschluss | 3.5, 4 |
| O-08 | Rollen und Rechte | 6 |
