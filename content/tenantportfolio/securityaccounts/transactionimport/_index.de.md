---
title: "Transaktionsimport"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 15
archetype: "default"
---
## Transaktionsimport
Viele Benutzer handeln schon einige Jahre an der Börse und möchten Ihre Transaktionen möglichst importieren und nicht manuell erfassen. Daher gibt es in GT einen **Transaktionsimport**, für diesen Import gibt es mehrere Möglichkeiten, wobei sich das einte Verfahren besser für einen **initialen** und das andere eher für den **laufenden Import** eignet.

{{% callout note %}}
**Warum der Transaktionsimport auf der Ebene eines einzelnen Depots?** Der CSV-Import ermöglicht auch Kontotransaktionen, trotzdem befindet sich der Transaktionsimport auf der Ebene eines einzelnen Depots. Ein Portfolio kann mehrere Depots enthalten, durch diese erzwungene Vorselektion muss das Depot nicht aus den zu importierenden Dokumenten ermittelt werden.
{{% /callout %}}

### Initialen Import 
Für den initialen Import wird der **CSV-Import** empfohlen, falls die Handelsplattform möglichst ein vollständiges CSV-Dokument anbietet. Leider fehlen solchen Exports oftmals die Gebühren oder Steuerdaten und eignen sich nur eingeschränkt für den Import von Wertpapier Transaktionen. Die andere Alternative ist **GT-Transform-Import**, dabei können alle PDF-Dokumente einer Verzeichnisstruktur eingelesen, anonymisiert und das Resultat als Text-Datei exportiert werden. Diese Text-Datei wird danach in GT hochgeladen.

### Laufender Import
Mit dem laufenden Import ist der Import nach dem initialen Import gemeint, dabei erfolgt der Import einer Transaktion relativ zügig nach deren Ausführung auf der Handelsplattform. Die meisten Handelsplattformen stellen kurze Zeit nach der Ausführung einer Transaktion ein entsprechendes PDF-Dokument zur Verfügung. Dieses PDF-Dokument kann möglicherweise mit Drag & Drop in GT importiert werden.

### Voraussetzung für den Import
Der Import wird erst angeboten, falls das **Depot** mit dem entsprechenden **Handelsplattform Plan** verknüpft ist. Mit dieser Verknüpfung wird der Import mit den entsprechenden **Importvorlagen** aus der **Import Vorlagengruppe** importiert.

### Währungsuntereinheiten (GBp, GBX, ZAc)
Einige Handelsplattformen weisen Kurse von Wertpapieren der London Stock Exchange in Pence (GBp bzw. GBX) oder der Johannesburg Stock Exchange in Cents (ZAc) aus. Beim Import werden solche Werte automatisch in die Hauptwährung GBP bzw. ZAR umgerechnet, d.h. der Kurs wird durch 100 geteilt und die Währung entsprechend ersetzt. Die Importposition und die daraus erstellte Transaktion enthalten somit immer die Hauptwährung. Für die manuelle Erfassung siehe [Wertpapiertransaktion](../../../transaction/security/).

### Währungspaare beim Import
Enthält eine Importposition einen Wechselkurs, weil Wertpapier- und Kontowährung auseinanderfallen oder ein Kontoübertrag zwischen zwei Währungen vorliegt, benötigt GT das entsprechende **Währungspaar**. Ist es noch nicht vorhanden, wird es beim Verarbeiten der Position automatisch erstellt und mit Kursdaten versorgt, siehe [Währungspaar und Kryptowährungen](../../../watchlistinstrument/instrument/currencypair/).

### CSV-Import
Vor dem Hochladen des CSV-Dokuments muss bei mehreren Importvorlagen die entsprechende ausgewählt werden. Bei der Auswahl wird die "**templateId**" mit dem Zweck der Vorlage angezeigt. Für die Ermittlung der korrekten Importvorlage, bittet sich an, zuerst die Kopfzeile des CSV-Dokuments mit der Importvorlage zu vergleichen, siehe dazu auch [Import Transaktion Vorlage](../../../basedata/imptranstemplate/createimptranstemplate/).

Eine CSV-Datei darf standardmässig höchstens 20'000 Zeilen enthalten. Ein Administrator kann diese Grenze mit der globalen Einstellung `gt.import.csv.max.lines` zwischen 1'000 und 200'000 festlegen. Für DEGIRO gibt es einen eigenen Ablauf, siehe [DEGIRO-Kontoauszug](./degiro/).

#### Erste Zeile des CSV-Dokuments
Die erste Zeile der CSV-Datei dient der Zuordnung der **Spalten** zu den entsprechenden **Felder**. Diese Zuordnung basiert auf der Felder-Definition in der Importvorlage. In der Regel muss der Benutzer keine Anpassungen in dieser Zeile vornehmen.

### PDF-Import
Der PDF-Import kann bisher nur auf Wertpapiertransaktionen angewendet werden.

#### Dividendenbeleg ohne Stückzahl
Fehlt auf dem Beleg die Stückzahl, kann GT sie mit einer [passenden Importvorlage]({{% relref "/basedata/imptranstemplate/createimptranstemplate/pdf#dividend-without-units" %}}) aus dem gewählten Depot ermitteln. Massgebend ist der Bestand am Kalendertag vor dem Ex-Tag. Importieren Sie deshalb zuerst die früheren Käufe und Verkäufe. Fehlt ein eindeutiger positiver Bestand, bleibt die Dividende zur Prüfung offen.

#### GT-PDF-Transform
Mit dieser **Desktop JavaFX Applikation** können eine Vielzahl von PDF-Dokumente transformiert und anonymisiert werden. Für den initialen Import wird diese Anwendung empfohlen, siehe dazu auch "[Import von Wertpapiertransaktion als PDF](../../../transaction/security/)" und "[GT-PDF-Transform](./gtpdftransform)".

#### Mit Drag & Drop PDF nach GT übertragen
Mit **Drag & Drop** kann der Import von wenigen oder einzelner Transaktionen bewerkstelligt werden. Falls der PDF-Import fehlschlägt, wird ein Importgruppe erstellt und in die **Ansicht Transaktionsimport** übergegangen. Dabei wird der **Name Importgruppe** auch aus dem aktuellen Datum und Ortszeit abgeleitet.  
Dasselbe geschieht, wenn eine Transaktion des PDF-Dokuments möglicherweise schon besteht, beispielsweise weil dasselbe Dokument ein zweites Mal abgelegt wurde. Es wird dann keine Transaktion erstellt, und eine Meldung weist auf die mögliche bestehende Transaktion hin. In der **Ansicht Transaktionsimport** ist die betroffene Importposition mit der Eigenschaft **Hat vielleicht Transaktion** gekennzeichnet. Handelt es sich trotzdem um eine eigenständige Transaktion, kann sie dort mit **Übergehe die vielleicht Transaktion** freigegeben und anschliessend erstellt werden, siehe [Ansicht Transaktionsimport]({{% relref "/tenantportfolio/securityaccounts/transactionimport/viewtransactionimport" %}}). Werden mehrere gleiche PDF-Dokumente gleichzeitig abgelegt, entsteht nur aus dem ersten eine Transaktion.
```mermaid
graph TD
    A[PDF mit Drag & Drop ablegen] --> B{Alle Transaktionen erkannt?}
    B -- nein --> I[Importgruppe in der Ansicht Transaktionsimport]
    B -- ja --> C{Transaktion besteht möglicherweise schon?}
    C -- ja --> I
    C -- nein --> D[Transaktionen werden erstellt]
```
{{% callout warning %}}
Falls Sie Bedenken bezüglich des Datenschutz Ihrer genutzten GT-Instanz haben, sollten Sie diese Variante möglicherweise nicht anwenden.
{{% /callout %}}

### Transaktionslimit beim Import
Beim Import wird das [Transaktionslimit pro Klient](../../../transaction/) berücksichtigt. Es werden so viele Positionen importiert, wie unter die Grenze passen. Bereits erstellte Transaktionen bleiben erhalten und werden nicht rückgängig gemacht. Positionen, die das Limit überschreiten würden, werden nicht importiert und verbleiben in der Importliste, sodass sie nach dem Löschen bestehender Transaktionen später nachgeholt werden können. Ein Hinweis informiert Sie, wie viele Positionen aus diesem Grund nicht importiert wurden.

### Ihre Dokumente für das GT-Projekt
Möglicherweise gibt es für Ihre **Handelsplattform** in GT noch keine **Importvorlagen**. Diese können Sie selbst erstellen, siehe dazu [Vorgehen beim Erstellen einer PDF-Importvorlage](../../../basedata/imptranstemplate). Möchten Sie diese Arbeit anderen überlassen, so wären wir Ihnen dankbar für Ihre pseudonymisierte CSV- und/oder PDF-Dokumente. Diese können Sie uns gemäss den Instruktionen auf [Import transaction template](https://github.com/grafioschtrader/gt-import-transaction-template) zukommen lassen.
{{< youtube xzXmhcBHSHM >}}