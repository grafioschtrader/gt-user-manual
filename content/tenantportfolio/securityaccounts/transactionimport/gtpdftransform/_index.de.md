---
title: "GT-PDF-Transform"
date: 2026-12-30T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
GT-PDF-Transform ist eine Open Source Desktop **JavaFX Applikation**, die es ermöglicht, eine Vielzahl von PDF Dateien zu transformieren und mit der nachfolgenden Option einer Anonymisierung. Sie können beispielsweise rekursiv alle PDF-Dateien einer Verzeichnisstruktur einlesen. Danach können in einer Massenverarbeitung die nicht für den Import relevanten Textzeilen entfernt werden. Falls Ihre Wertpapiertransaktion mehrheitlich als PDF-Dateien vorliegen, können Sie diese mit GT-PDF-Transform verarbeiten und danach in GT importieren.

## GT-PDF-Transform installieren
Im GitHub Repository [gt-pdf-transform](https://github.com/grafioschtrader/gt-pdf-transform) befinden sich die Information zur Installation und zur Erstellung von **GT-PDF-Transform**.

## Transformieren für Transaktionsimport
GT-PDF-Transform ist für den initialen Import besonders geeignet, siehe dazu [Transaktionsimport](../.) und [Import von Wertpapiertransaktion als PDF](../../../../transaction/security).

### Datenschutz der GT-Instanz
Der Transaktionsimport wird vorwiegend im **Back-End** verarbeitet. Die **Transformation** ist ausreichend, falls Sie keine Bendenken bezüglich des Datenschutzes Ihrer genutzter **GT-Instanz** haben. Andernfalls muss zusätzlich noch eine Anonymisierung bzw. Pseudonymisierung statt finden.

#### Anonymisieren und pseudonymisieren
Beim anonymisieren werden die meisten personenbezogenen Zeilen mach der Transformation aus dem Dokument entfernt, da diese für den erfolgreichen Transaktionsimport irrelevant sind. Diese Zeilen befinden sich meistens am Anfang und Ende eines PDF-Dokumentes. Die Zeilen mit personenbezogenen Texte die sich innerhalb des [auslesbaren Bereiches](../../../../basedata/imptranstemplate/createimptranstemplate/pdf/) befinden, sollten nur mit vorsicht gelöscht werden. Diese Daten sollten vorsichtshalber pseudonymisiert werden.

## Pseudonymisierung für das GT-Projekt
Mit GT-PDF-Transform können transformiert und pseudonymisierte PDF-Dokumente der Versionsverwaltung [Import transaction template](https://github.com/grafioschtrader/gt-import-transaction-template) des GT-Projekt auf GitHub zur Verfügung gestellt werden. Dabei sollten in den transformierten PDF-Dokumente die Zeilen nicht gelöscht sondern mit **anonymisierten Werten ersetzt** werden, somit ist das Dokument **pseudonymisiert**. Bitte beachten Sie dazu die Instruktionen auf [Import transaction template](https://github.com/grafioschtrader/gt-import-transaction-template).

Das Video **Datenschutz und Pseudonymisierung**:
{{< youtube sn024iNnG_E >}}

## Belege für einen KI-Assistenten vorbereiten
Ein [KI-Assistent]({{% relref "/intro/settings/ai/assistant#importvorlage-mit-einem-assistenten-erstellen" %}}) kann aus einigen Belegen eine Importvorlage erstellen. Der Text der Belege geht dabei an den Anbieter des Assistenten. Mit GT-PDF-Transform entfernen Sie Ihre persönlichen Angaben vorher aus mehreren Belegen auf einmal:
1. Importieren Sie einige Belege derselben Handelsplattform, möglichst einen von jeder Art, also Kauf, Verkauf und Dividende. Gibt es Belege mit Steuerabzug oder in fremder Währung, nehmen Sie auch davon einen.
2. Entfernen Sie Name, Adresse, Konto- und Depotnummer sowie IBAN mit **Entferne Text** oder **Zahl anonymisieren**, siehe [Schritt 3](#schritt-3-anonymisieren-und-pseudonymisieren). Persönliche Zeilen am Anfang und Ende des Belegs dürfen ganz wegfallen. Die Zeilen mit den Angaben zur Transaktion und die Zeilen direkt darüber und darunter lassen Sie unverändert, ebenso die ISIN.
3. Wählen Sie im Bereich **Dateien** jeden Beleg einmal aus und lesen Sie das rechte Textfeld durch. Leicht übersehen werden der Wohnort, die Kontaktperson der Bank, Referenznummern und die Kopfzeile der zweiten Seite. Bei manchen Belegen steht ein Teil der Adresse in derselben Zeile wie das Datum oder die Telefonnummer der Bank.
4. Markieren Sie die Belege und exportieren Sie sie mit **Export markierte PDF als Text** in eine Textdatei.
5. Geben Sie dem Assistenten diese Textdatei und nennen Sie ihm die Vorlagengruppe. Weiter geht es mit [Importvorlage mit einem Assistenten erstellen]({{% relref "/intro/settings/ai/assistant#importvorlage-mit-einem-assistenten-erstellen" %}}).

Die Textdatei enthält alle Belege hintereinander. GT prüft aber jeden Beleg als eigenen Text und höchstens fünf auf einmal. Der Assistent muss die Datei deshalb aufteilen. Sagen Sie ihm das am besten gleich im Auftrag:
```
Erstelle in GT Importvorlagen für die Belege in dieser Datei. Jeder Beleg beginnt
mit einer Zeile der Form [Nummer|Dateipfad]. Übergib GT jeden Beleg unverändert
als eigenen Text, höchstens fünf pro Prüfung.
```
Eine so erstellte Importvorlage liest auch die ursprünglichen PDF-Dateien, solange sie sich nur auf Zeilen stützt, die Sie nicht verändert haben. Kontrollieren Sie das, indem Sie einen der Belege als PDF importieren.
### Dateipfad in der Textdatei
Vor jedem Beleg steht eine Zeile mit seiner Nummer und dem vollständigen Pfad der PDF-Datei. Laden Sie die Textdatei mit **Hochladen von GT Transform** in eine Importgruppe, behält GT den Pfad bei der Importposition. Mit **Kopiere Dateiname ins Zwischenablage** im Kontextmenü finden Sie so den Beleg auf Ihrer Festplatte wieder, etwa bei der Fehlersuche. Für das Erstellen einer Importvorlage braucht es den Pfad nicht. Soll der Assistent ihn nicht sehen, zum Beispiel weil Ihr Benutzername darin vorkommt, kürzen Sie ihn in einer Kopie der Datei auf den Dateinamen: `[1|Kauf01.pdf]`.
{{% callout warning %}}
Die Datei mit den gespeicherten Ersetzungen enthält Ihren Namen und Ihre Kontonummern im Klartext. Geben Sie sie nicht weiter, auch nicht dem Assistenten. ISIN, Stückzahlen, Kurse und Beträge bleiben in den Belegen stehen, der Anbieter des Assistenten sieht sie also.
{{% /callout %}}

## Unterteilung Benutzeroberfläche
Nebst der **Menüleiste** unterteilt sich die Benutzeroberfläche in drei Bereiche, **Dateien**, **Ersetzung** und **PDF**. Die Menüleiste enthält zudem den Eintrag **Hilfe**, über den dieses Online-Handbuch im Standardbrowser geöffnet werden kann.
- **Dateien**: Die importierten PDF-Dokumente sind in einer Tabelle aufgelistet. Pro Tabellenzeile ein PDF-Dokument.
- **Ersetzung**: Textersetzung sind in dieser Tabelle angezeigt. Die einzelnen Tabellenzellen können bearbeitet werden. 
- **PDF**: Hier wird das transformierte PDF-Dokument gemäss der Selektion von **Dateien** angezeigt. Das rechte Textfeld zeigt das **transformierte PDF mit Ersetzung**.

## Allgemeine Funktionsweise
1. Starten von GT-PDF-Transform
2. Importieren von PDF-Dokumenten mit Menüleiste -> Datei -> "Neuer PDF Import".
   - Es können einzelne PDF-Dateien oder wahlweise rekursiv alle PDF-Dateien einer Verzeichnisstruktur importiert werden.
   - **Verzeichnis importieren**: Es gibt zusätzliche Eingabefelder falls dieser Auswahlkasten markiert ist, andernfalls können mehrere selektierte Dateien importiert werden.
     - **Dateinamensmuster ausschliessen**: Dabei kann ein regulärar Ausdruck für den Ausschluss von Dateinamen angegeben werden. Beispielsweise werden mit dem regulären Ausdruck "(ver|kauf)" alle Dateien die im Namen "ver" oder "kauf" enthalten nicht importiert.
     - **Unterverzeichnisse einbinden**: Mit dieser Option werden die PDF-Dokumenten rekursiv aus allen Unterverzeichnisse importiert.
3. Die Ausführungen in diesem Schritt sind abhängig vom Ziel des Exportes. Er ist für das **anonymisieren und pseudonymisieren** gedacht.
4. Die zu exportierenden Dateien im **Dateien-Bereich** markieren.
5. Exportieren der markierten PDF-Dateien als Text über die Menüleiste -> Datei -> "Export marikerte PDF als Text"

**Das Grundlagenvideo:**
{{< youtube 5f3NuBP8_T8 >}}

### Schritt 3: Anonymisieren und pseudonymisieren
Wie oben erwähnt, sollten bei bestimmten Konstellationen eine Anonymisierung bzw. Pseudonymisierung angewendet werden. Im linken **Textfeld** des Bereichs **PDF** kann mittels dem Kontextmenü die Funktion "Entferne Text" auf einem **markierten Text** ausgeführt werden. Dabei entsteht ein neuer Eintrag im Bereich **Ersetzung**. Im rechten **Textfeld** kann umgehend das Resultat dieser **Ersetzung** betrachtet werden. Die **Ersetzungen** werden auf jedes einzelne Dokument angewendet.

Das Kontextmenü bietet zusätzlich die Funktion **"Zahl anonymisieren"** an. Diese ist für den häufigen Fall gedacht, dass auf eine feste Bezeichnung eine **Zahl folgt, die sich von Dokument zu Dokument ändert** (z.B. `Kontonummer 43332202` oder `Unsere Referenz: 174634516`). Wird die Funktion auf einer Markierung wie `Kontonummer 43332202` ausgeführt, entsteht ein **Regulärer-Ausdruck-Eintrag** mit dem Quellentext `Kontonummer \d+` und einem Zieltext, der die Ziffern maskiert (`Kontonummer 88888888`). Da der Quellentext die Ziffern allgemein über `\d+` erfasst, anonymisiert dieselbe Regel die entsprechende Zahl in **jedem** Dokument und an **jeder** Stelle, an der sie vorkommt. Der erzeugte Zieltext bleibt editierbar.

#### Ersetzung bearbeiten
Die Tabellenzeilen des Bereichs **Ersetzung** können editiert werden. Mit einem Einfach-Klick auf die entsprechende Zelle ändert sich der Wert der Zelle beim **Auswahlkasten** bzw. der **Editiermodus** bei einem **Texteingabefeld** wird aktiviert. Die **Eingabetaste** wird für den Zeilenumbruch genutzt, daher wird **Shift** + **Eingabetaste** der **Zellenwert übernommen** und das editieren beendet. Die Benutzung von [regülären Ausdrücken](https://www.tutego.de/blog/javainsel/2018/09/einfuehrung-in-regulaere-ausdruecke-mit-der-java-api/) ist möglich.

Der Auswahlkasten **Regulärer Ausdruck** kennzeichnet eine Regel als regulären Ausdruck: Ist er markiert, wird der **Quellentext** als Suchmuster interpretiert (z.B. `\d+`) und im **Zieltext** können Rückverweise wie `$1` verwendet werden. Die Funktion "Zahl anonymisieren" setzt diesen Auswahlkasten automatisch.

{{% callout info %}}
Für den Kenner der Programmiersprache Java, für die Ersetzung kommt die Methode replaceAll zur Anwendung. Somit wird in jedem Dokument **jedes** Vorkommen eines Treffers ersetzt, nicht nur das erste.
{{% /callout %}}

#### Ersetzung speichern
Der Inhalt des Bereichs **Ersetzung** kann für eine weitere Sitzung gespeichert werden. Die Funktionen für das Speichern und Laden der Ersetzung befinden sich unter Menüleiste -> Datei.
