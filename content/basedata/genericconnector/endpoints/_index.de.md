---
title: "Endpunkte"
date: 2026-12-25T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
Jeder Endpunkt definiert, wie eine bestimmte Art von Preisdaten vom Anbieter abgerufen und interpretiert wird. Pro Connector können bis zu vier Endpunkte konfiguriert werden, wobei jede Kombination aus Feed-Typ und Instrumenttyp nur einmal vorkommen darf:
- **EOD-Verlauf — Wertpapier**: Historische Tagesschlusskurse für Wertpapiere
- **EOD-Verlauf — Währungspaar**: Historische Tagesschlusskurse für Währungspaare
- **Intraday — Wertpapier**: Aktuelle Kurse für Wertpapiere
- **Intraday — Währungspaar**: Aktuelle Kurse für Währungspaare
## Endpunkt-Einstellungen
- **Feed / Instrumenttyp**: Kombinierte Auswahl aus Feed-Typ und Instrumenttyp. Bereits verwendete Kombinationen werden automatisch ausgeblendet. Beim Bearbeiten eines bestehenden Endpunkts ist dieses Feld gesperrt.
- **URL-Vorlage**: Die URL zum Abrufen der Daten. Platzhalter werden automatisch ersetzt (siehe unten).
- **HTTP-Methode**: HTTP-Methode für den Abruf (Standard: `GET`).
- **Antwortformat**: `JSON`, `CSV` oder `HTML` — bestimmt, wie die API-Antwort geparst wird.
- **Zahlenformat**: Format für Dezimalzahlen: `US` (Punkt), `GERMAN` (Komma), `SWISS` (Apostroph) oder `PLAIN` (ohne Tausendertrennzeichen).
- **Datumsformat-Typ**: Wie Datumsangaben in der Antwort codiert sind: `Unix-Sekunden`, `Unix-Millisekunden`, `ISO_DATE`, `ISO_DATE_TIME` oder `PATTERN` (benutzerdefiniert).
- **Datumsformat-Muster**: Benutzerdefiniertes Datumsformat-Muster (nur bei Typ `PATTERN`), z.B. `yyyy-MM-dd`.
- **Endpunkt-Optionen**: Optionale Verarbeitungs-Flags für den Endpunkt (siehe [Endpunkt-Optionen](#endpunkt-optionen) weiter unten).
## Platzhalter in der URL-Vorlage
- **`{ticker}`**: Ticker-Symbol oder URL-Erweiterung des Instruments
- **`{fromDate}`**: Startdatum (formatiert gemäss Datumsformat-Einstellung)
- **`{toDate}`**: Enddatum (formatiert gemäss Datumsformat-Einstellung)
- **`{fromUnix}`**: Startdatum als Unix-Zeitstempel (Sekunden)
- **`{toUnix}`**: Enddatum als Unix-Zeitstempel (Sekunden)
- **`{fromUnixMs}`**: Startdatum als Unix-Zeitstempel (Millisekunden)
- **`{toUnixMs}`**: Enddatum als Unix-Zeitstempel (Millisekunden)
- **`{fromDay}`**: Tag des Startdatums (1–31)
- **`{fromMonth}`**: Monat des Startdatums (1–12)
- **`{fromYear}`**: Jahr des Startdatums (z.B. 2026)
- **`{toDay}`**: Tag des Enddatums (1–31)
- **`{toMonth}`**: Monat des Enddatums (1–12)
- **`{toYear}`**: Jahr des Enddatums (z.B. 2026)
- **`{fromCurrency}`**: ISO-Währungscode der Basiswährung (z.B. `USD`)
- **`{toCurrency}`**: ISO-Währungscode der Zielwährung (z.B. `CHF`)
- **`{limit}`**: Maximale Anzahl Datenpunkte pro Abfrage (aus der Endpunkt-Einstellung **Max. Datenpunkte**)
- **`{apiKey}`**: API-Schlüssel (aus der Konnektor-API-Schlüssel-Tabelle)
**Beispiel** einer URL-Vorlage für einen JSON-API-Anbieter:
```
https://api.example.com/v1/history?symbol={ticker}&from={fromDate}&to={toDate}&apikey={apiKey}
```
## Format-spezifische Einstellungen
Je nach gewähltem **Antwortformat** werden unterschiedliche Einstellungen relevant:
### JSON-Einstellungen
- **Datenstruktur**: `Array von Objekten` (häufigstes Format), `Parallele Arrays` oder `Einzelobjekt` (für Intraday).
- **Datenpfad**: Pfad zum Daten-Array in der JSON-Antwort (z.B. `results` oder `data.quotes`).
- **Statuspfad**: Optionaler Pfad zu einem Statusfeld für Fehlererkennung.
- **Status-OK-Wert**: Erwarteter Wert im Statusfeld bei erfolgreicher Antwort.
### CSV-Einstellungen
- **CSV-Trennzeichen**: Trennzeichen zwischen Spalten (Standard: Komma).
- **Kopfzeilen überspringen**: Anzahl Kopfzeilen, die beim Parsen übersprungen werden (Standard: 1).
### HTML-Einstellungen
- **CSS-Selektor**: JSoup-CSS-Selektor für das relevante HTML-Element.
- **Extraktionsmodus**: `Regex-Gruppen` (Werte über reguläre Ausdrücke extrahieren), `Aufteilungspositionen` (Text an Trennzeichen aufteilen) oder `Multi-Selektor` (je Feld ein eigener CSS-Selektor).
- **Textbereinigung**: Optionaler regulärer Ausdruck zum Bereinigen des extrahierten Textes.
- **Extraktions-Regex**: Regulärer Ausdruck mit Capture-Gruppen (nur bei Modus Regex-Gruppen).
- **Aufteilungs-Trennzeichen**: Trennzeichen zum Aufteilen des Textes (nur bei Modus Aufteilungspositionen).
## Ticker-Einstellungen
Manche Datenanbieter verwenden Ticker-Formate, die vom GT-Standard abweichen. Die Ticker-Einstellungen erlauben die Anpassung.
- **Ticker-Aufbaustrategie**: `URL_EXTEND` (das URL-Erweiterungsfeld des Wertpapiers wird verwendet) oder `CURRENCY_PAIR` (Währungspaar wird aus Basis- und Zielwährung zusammengesetzt).
- **Währungspaar-Trennzeichen**: Optionales Zeichen zwischen den beiden Währungscodes (z.B. `/` für `EUR/USD`).
- **Währungspaar-Suffix**: Optionales Suffix nach dem Währungspaar (z.B. `=X`).
- **Ticker Grossbuchstaben**: Ob der Ticker in Grossbuchstaben umgewandelt werden soll.
- **Regel URL-Erweiterung**: Optionale Regel, nach der die [Wertpapier-Suche]({{% relref "/watchlistinstrument/instrument/securityderived/security/securitylookup" %}}) die URL-Erweiterung eines Wertpapiers bildet. Das Feld ist nur bei einem Endpunkt für Wertpapiere mit der Ticker-Aufbaustrategie `URL_EXTEND` eingabebereit.
### Regel URL-Erweiterung
Ohne Regel bietet die Wertpapier-Suche einen generischen Connector für Wertpapiere nicht an, weil sie seine URL-Erweiterung nicht kennt; diese muss dann von Hand erfasst werden. Mit einer Regel setzt die Suche die URL-Erweiterung aus den gefundenen Stammdaten zusammen, prüft den Connector mit einer Probeabfrage und schlägt ihn vor, wenn er Kurse liefert. Die Regel besteht aus den Platzhaltern `{isin}`, `{valorCH}` (Schweizer Valor), `{ticker}`, `{currency}` (Währung) und `{mic}` (Handelsplatz) sowie festen Zeichen; erlaubt sind Buchstaben, Ziffern und die Zeichen `. _ ~ : = ^ -`. Mindestens ein Platzhalter ist nötig. Einige Beispiele:
- `{isin}` übernimmt die ISIN unverändert als URL-Erweiterung, etwa für BX Swiss oder OTC-X.
- `{valorCH}-393-1` bildet für cash.ch aus einer gültigen Schweizer ISIN mit zehn Ziffern den Valor ohne führende Nullen und Prüfziffer. Für `CH0023406561` ergibt sich `2340656-393-1`. Diese Regel gilt für den Nettoinventarwert; für Wertpapiere an der SIX setzt GT bei cash.ch den Markt `4` und die Währung ein, etwa `46852522-4-1`.
- `{ticker}.GTX` hängt an den Ticker das Kürzel `.GTX` an, etwa für gettex. Ist **Ticker Grossbuchstaben** gesetzt, wird das Ergebnis in Grossbuchstaben geschrieben.

Fehlt der Wert eines Platzhalters, beispielsweise weil die Suche keinen Ticker findet, wird der Connector für dieses Wertpapier nicht angeboten. Die Regel ändert keine bereits gespeicherte URL-Erweiterung und kann deshalb auch bei einem Endpunkt nachgetragen werden, der schon erfolgreich Daten geliefert hat; einen solchen Endpunkt bearbeitet in der Benutzeroberfläche allerdings nur der Administrator. Die Regel dient nur der Suche: Beim Abruf der Kurse verwendet GT wie bisher die URL-Erweiterung, die beim Wertpapier gespeichert ist.
{{% callout style="note" title="Grenzen der Regel" %}}
Eine Regel kann keinen anbieterspezifischen Code bilden, etwa eine interne Nummer des Anbieters oder ein eigenes Börsenkürzel je Handelsplatz. Ein Connector, der so etwas verlangt, wird von der Suche weiterhin nicht angeboten. Für Währungspaare braucht es keine Regel, weil die Ticker-Aufbaustrategie `CURRENCY_PAIR` die Abfrage aus den beiden Währungen bildet.
{{% /callout %}}
## Paginierungs-Einstellungen
- **Max. Datenpunkte**: Maximale Anzahl Datenpunkte pro Abfrage.
- **Paginierung aktiviert**: Ob Paginierung für grosse Datenmengen aktiviert ist.
## Endpunkt-Optionen
Endpunkt-Optionen sind Bitmask-Flags, die spezielle Verarbeitung für bestimmte Feed-Typen aktivieren.
- **`SKIP_WEEKEND_DATA`** (Historische Endpunkte): Filtert Datenpunkte heraus, die auf Samstag oder Sonntag fallen. Nützlich, wenn ein Datenanbieter fälschlicherweise Wochenend-Daten liefert.
- **`REMOVE_DUPLICATE_DATES`** (Historische Endpunkte): Entfernt doppelte Datumseinträge aus der Antwort. Nur der erste Eintrag pro Datum wird beibehalten. Nützlich, wenn ein Datenanbieter überlappende Daten über Paginierungsseiten hinweg oder doppelte Zeilen liefert.
