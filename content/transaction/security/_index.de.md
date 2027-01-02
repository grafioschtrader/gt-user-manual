---
title: "Wertpapiertransaktion"
date: 2026-12-10T22:54:47+01:00
draft: false
weight: 10
archetype: "default"
---
Eine Wertpapiertransaktion beinhaltet auch die Transaktion von einem Instrument. Dabei unterstützt GT unterschiedliche Buchungsansätze. Beispielsweise wird der Handel von Forex anders Verbucht als der Börsendeal mit einem ETF.

## Allgemeine Plausibilitäten
- Die Anzahl in einer Transaktion wird geprüft. Sie können beispielsweise von einer im Depot gehaltenen Aktie nicht mehr Stücke verkaufen als Sie zum Zeitpunkt des Verkaufes halten.
- Wenn das Depot [Handelsperioden]({{% ref "/tenantportfolio/securityaccounts" %}}#handelsperioden) definiert hat, müssen der Instrumententyp des Wertpapiers und das Transaktionsdatum mit mindestens einer erlaubten Handelsperiode übereinstimmen. Andernfalls wird die Transaktion abgelehnt.
- Beim Erfassen einer Transaktion werden nur **Depots** und **Konten** zur Auswahl angeboten, die am gewählten **Transaktionsdatum** aktiv sind. Eine Buchung nach dem **Aktiv bis oder Fälligkeitstag** eines Kontos oder Depots wird abgelehnt. Siehe [Stilllegung eines Kontos]({{% ref "/tenantportfolio/cashaccount#stilllegung-eines-kontos" %}}).

## Bestimmung Basiswährung und Kurswährung
Es muss ein Währungspaar bestimmt werden, falls sich die Währung des Instruments und des Kontos unterscheiden. Die **Basiswährung** wird durch das **Instrument** bestimmt und die **Kurswährung** durch das **Konto**. Hat ein Instrument die Währung USD und das Konto die CHF so ergibt dies das Währungspaar USD/CHF.

### Transaktionsauszug mit unterschiedlicher Basiswährung
Manchmal weisen die Dokumente der Wertpapiertransaktion eine andere **Basiswährung** auf als von **GT** erwartet. In solchen Fällen kann das rechts neben den Eingabefelder des **Kurs/Div/usw**, **Steuer** usw. zusätzliche Eingabefeld für die Entgegennahme des Wertes in der **Kurswährung** genutzt werden. Der Wert dieses Eingabefeldes dient nur der  **Berechnung** des entsprechenden Wertes der Basiswährung. Diese Berechnung geschieht nur vom Wert der **Kurswährung** in Richtung **Basiswährung**, d.h. der Eingabewert der **Basiswährung** wird entsprechend des **Wechselkurses** und dem Eingabewert der **Basiswährung** angepasst.

{{% callout note %}}
Manchmal wird die Dividende nicht in der Währung des Instruments bezahlt oder das **Portfolio** hat kein Konto in der entsprechenden Währung. In solchen Fällen ergibt dies automatisch ein Währungspaar entsprechend den oben ausgeführten Regeln. Der eingegebene bzw. übernommene Wechselkurs sollte ziemlich genau einen Wechselkurs an diesem Tag abbilden, andernfalls führt dies zu ungenauen Berechnungen bezüglich der Währungsgewinne.
{{% /callout %}}

### Hilfsfunktionen für den Wechselkurs
Neben dem Eingabefeld **Wechselkurs** stehen bis zu drei Schaltflächen zur Verfügung, die das Arbeiten mit Wechselkursen erleichtern.
- **⇄**: Aktualisiert den Wechselkurs gemäss der eingegebenen Transaktionszeit. Damit wird ein historischer Wechselkurs vom System übernommen, was in den meisten Fällen als guter Ausgangswert dient.
- **1/x**: Berechnet den Kehrwert des aktuell angezeigten Wechselkurses. Dies ist hilfreich, wenn der Transaktionsbeleg den Wechselkurs im umgekehrten Währungspaar ausweist.
- **f(x)**: Öffnet einen Dialog zur Eingabe des Gesamtbetrages der Kontobuchung. Daraus berechnet das System den passenden Wechselkurs. Dies ist besonders nützlich beim Schliessen von Forex-Positionen, wenn die Handelsplattform keinen expliziten Wechselkurs mitteilt, sondern nur den gutgeschriebenen Gesamtbetrag ausweist.

{{% callout note %}}
Die Schaltflächen **⇄** und **1/x** stehen auch beim [Kontoübertrag](../account) mit Währungskonvertierung zur Verfügung. Die Schaltfläche **f(x)** ist ausschliesslich bei Wertpapiertransaktionen vorhanden.
{{% /callout %}}

### Kurs/Div/usw. aus der Kontobuchung berechnen
Manche Belege nennen den massgebenden Betrag nur als **Kontobuchung** in der Währung des Kontos, nicht aber den passenden Wert pro Einheit. Ein Beispiel: Eine Dividende wird einem CHF-Konto mit 209.27 gutgeschrieben, der Beleg nennt 400 Stück und eine Dividende von 0.63 USD pro Aktie. Wird das Wertpapier über das CHF-Konto geführt, wird der Wechselkurs nicht erfasst, und der Wert pro Aktie in CHF müsste von Hand mit 209.27 / 400 berechnet werden. Diese Rechnung übernimmt die Schaltfläche **f(x)** rechts neben dem Eingabefeld **Kurs/Div/usw.** Sie öffnet einen Dialog, in dem die **Kontobuchung** gemäss Beleg eingegeben wird. Mit **Übernehmen** setzt GT den daraus berechneten Wert in **Kurs/Div/usw.** ein, im Beispiel 0.523175.

Die Berechnung entspricht genau der umgekehrten Berechnung der **Kontobuchung** im Formular. Bereits erfasste Werte wie **Steuer (jede Art)**, **Transaktionskosten**, **Aufgelaufener Zins** und ein eingegebener **Wechselkurs** werden deshalb berücksichtigt. Sind beispielsweise die Quellensteuer und die Spesen erfasst, ergibt sich die Bruttodividende pro Aktie. Es empfiehlt sich daher, diese Werte vor dem Betätigen der Schaltfläche einzugeben. Der Betrag kann ohne Vorzeichen eingegeben werden, GT erkennt anhand der Transaktion, ob das Konto belastet oder gutgeschrieben wird. Nur ein ausnahmsweise negativer Betrag, etwa bei einer negativen Dividende, wird mit Minuszeichen eingegeben.

{{% callout note %}}
Die Schaltfläche ist erst aktiv, wenn die **Anzahl** eingegeben ist. Beim Eröffnen einer Margin basierten Position bleibt sie inaktiv, da die Kontobuchung dort nicht vom Kurs abhängt.
{{% /callout %}}

## Notierung in Pence und Cents (GBp, GBX, ZAc)
An der London Stock Exchange werden viele Wertpapiere in Pence (GBp bzw. GBX) statt in Pfund (GBP) notiert; die Johannesburg Stock Exchange verwendet Cents (ZAc) statt Rand (ZAR). GT führt jedes Wertpapier ausschliesslich in der Hauptwährung, also GBP oder ZAR. Die historischen und Intraday-Kurse werden von den Datenanbietern automatisch in die Hauptwährung umgerechnet. Ob ein Handelsbeleg Pence oder Pfund ausweist, hängt von der Handelsplattform ab: Dasselbe Wertpapier kann auf einer Plattform in GBp und auf einer anderen in GBP dokumentiert sein.
{{% callout note %}}
Bei der manuellen Erfassung einer Transaktion müssen Werte, die auf dem Beleg in Pence oder Cents ausgewiesen sind, vom Benutzer selbst durch 100 geteilt werden. Beispielsweise wird ein Kurs von 1600 GBp als 16.00 GBP erfasst. Eine vergessene Umrechnung fällt in der Regel bei der Prüfung der **Kontobuchung** auf, da die berechnete Buchung um den Faktor 100 vom Beleg abweicht. Beim [Transaktionsimport](../../tenantportfolio/securityaccounts/transactionimport/) erfolgt diese Umrechnung automatisch.
{{% /callout %}}

## Unterschiedliche Buchungsansätze
Mit GT können unterschiedliche Anlageprodukte gehandelt werden. Durch die Art der **Transaktion** gibt es grundsätzlich  zwei unterschiedliche Buchungsansätze in GT.

### Buchung des zugrundeliegenden Vermögenswertes
Beim Handel von Aktien, ETF usw. wird der zugrundeliegende **Vermögenswert** beim Kaufen oder Verkaufen **verbucht**.

### Buchung der Preisdifferenz
Bei der Buchung der Preisdifferenz gibt es eine Transaktion, welche die Position öffnet, dazu eine oder mehrere Transaktionen die diese geöffnete Position schliessen. Erst das Schliessen der Position erzeugt eine kontorelevante Buchung, dabei wird die **Preisdifferenz** verbucht. Im weiteren wird diese **Transaktion** in diese Dokumentation auch **Margin basierte Transaktion** genannt.

## Einfluss von Splits
Splits erfordern ihrerseits keiner Aktivität wenn Sie ein Wertpapier zum Zeitpunkt eines Splits halten. GT errechnet die Anzahl gehaltener Einheiten immer entsprechend dem Wertpapier zugeordneten Splits.

## Transaktion erstellen und bearbeiten
In **GT** kann ein bisher nicht gehandeltes Instrument nur erstmalig über eine Watchlist gekauft werden. Andernfalls sind Zukäufe über die Ansicht **Depot** bzw. **benanntes Depot** möglich.

### Kauftransaktion erstellen
Eine bisher nicht gehandeltes Instrument kann nur erstmalig über eine Watchlist gekauft werden. Andernfalls sind **Zukäufe** über die Ansicht **Depot** bzw. **benanntes Depot** möglich. Im Eingabefeld "**Wertpapier**" kann das Instrument der entsprechenden **Watchlist** ausgewählt werden. Vorausgewählt in diesem Eingabefeld ist das in der **Watchlist** selektierte Instrument.

### Bestehende Transaktion bearbeiten und löschen
Die Funktion "**Bearbeiten Transaktion**" über das Kontextmenü wird in vielen unterschiedlichen Ansichten angeboten, dabei muss die entsprechende Transaktion selektiert sein. Es gibt spezielle Ansichten für **Transaktionen** und allgemeine Ansichten die sich pro Tabellenzeile auf ein **Konto** oder ein **Instrument** beziehen. Die zweitere beinhaltet oftmals eine Auflistung der Transaktionen über die expandierende Tabellenzeile. In diesen **expandierten Tabellenzeilen** funktioniert das "**Bearbeiten Transaktion**" auch.

## Eigenschaften und Tabellenspalten
Unabhängig vom Buchungsansatz teilen alle Transaktionen bestimmte Eigenschaften. Diese werden hier beschrieben soweit diese nicht selbsterklärend sind:
- **Wechselkurs**: Siehe oben "**Transaktionsauszug mit unterschiedlicher Basiswährung**".
- **Kontobuchung**: Diese wird berechnet und dient auch der Überprüfung der anderen Eingaben.
- **Gewinn** und **Gewinn %**: Der Gewinn eines Verkaufs ist sein Erlös abzüglich des Einstands der verkauften Stücke. Welche Käufe ein Verkauf verbraucht, bestimmt die [Einstandswert-Methode]({{% relref "/reportportfolio/costbasismethod" %}}). Der Tooltip auf dem Gewinn eines Verkaufs nennt die angewendete Methode, und bei FIFO oder LIFO lässt sich die Verkaufszeile aufklappen und zeigt unter **Von diesem Verkauf verbrauchte Käufe** die einzelnen Käufe mit Anzahl und Einstand.
- **Gewinn kumuliert Hauptwährung**: Die Summe aller Gewinne und Verluste bis und mit dieser Transaktion, also aus Verkäufen, Dividenden und Marchzinsen. Die Spalte zeigt, wie das Ergebnis eines Wertpapiers über die Zeit entstanden ist, siehe [Gewinn kumuliert](#gewinn-kumuliert).
- **Währungsgewinn Hauptwährung**: Der Beitrag dieser einzelnen Transaktion zum Währungsgewinn der Position. Ein Wert wird für jede Transaktion ausgewiesen, also auch für Käufe, Dividenden und Marchzinsen. Die einzelnen Beträge einer Position ergeben zusammen den Währungsgewinn, der in den Berichten für dieses Instrument erscheint. Bei einem Instrument, das bereits in der Hauptwährung notiert, bleibt die Spalte leer. Siehe [Währungsgewinn]({{% ref "/reportportfolio#währungsgewinn" %}}).

### Gewinn kumuliert
Die Spalte **Gewinn kumuliert** erscheint in den aufgeklappten Transaktionen eines Wertpapiers und trägt in der Überschrift die Hauptwährung. GT zählt die Gewinne und Verluste in der Währung des Wertpapiers zusammen und rechnet die Summe mit dem heutigen Wechselkurs in die Hauptwährung um. In einem Bericht mit **Stichdatum** gilt der Wechselkurs dieses Tages. Ein Beispiel: Eine Dividende von USD 100 und ein späterer Verkaufsgewinn von USD 500 ergeben bei einem heutigen Wechselkurs USD/CHF von 0.80 zuerst CHF 80 und dann CHF 480.

Halten Sie das Wertpapier noch, schliesst die Liste mit der Zeile **Verkauf hypothetisch** ab. Dort kommt der noch nicht realisierte Gewinn dazu, nach Abzug der [Veräusserungskosten]({{% ref "/reportportfolio#veräusserungskosten" %}}), falls GT diese schätzt. Vor der ersten Transaktion mit einem Gewinn oder Verlust bleibt die Spalte leer, ebenso wenn der Wechselkurs fehlt.

{{% callout note %}}
Die Spalte **Gewinn** in der Hauptwährung ergibt zusammengezählt einen anderen Betrag, weil sie jede Transaktion mit dem Wechselkurs ihres eigenen Tages umrechnet. Was die Bewegung des Wechselkurses ausmacht, steht in der Spalte **Währungsgewinn** und ist im kumulierten Gewinn nicht enthalten.
{{% /callout %}}

### Spalten ein- und ausblenden
In den aufgeklappten Transaktionen eines Wertpapiers lassen sich alle Spalten ausser **Datum** ausblenden. Klicken Sie dazu in die Transaktionen und wählen Sie im Menü **Ansicht** den Eintrag **Spalten anzeigen**. GT speichert Ihre Auswahl im Webbrowser. Nicht jede Auswertung führt dieselben Spalten, das **Bankkonto** beispielsweise fehlt in einigen; Ihre Auswahl gilt deshalb jeweils für alle Auswertungen mit denselben Spalten. Bei [Margin basierten Transaktionen](marginbased/) sind immer alle Spalten sichtbar, und den kumulierten Gewinn gibt es dort nicht.

## Import von Wertpapiertransaktion als PDF 
Viele Handelsplattformen bieten die ausgeführten Transaktionen als **PDF-Datei** an. Diese können sofort oder einige Stunden nach der Ausführung der Transaktion herunter geladen werden. GT unterstützt den Import solcher **PDF-Dateien**, wobei pro Transaktion ein PDF vorliegen muss. Es ist zu beachten, dass solche PDF-Dateien auf dem **Back-End** verarbeitet werden. Das folgende Flowchart gibt Hinweise bezüglich der Art der Verarbeitung von Transaktionen falls diese als PDF vorliegen. Weitere Hinweise zu diesem Thema finden Sie unter [Import Vorlagengruppe](../../basedata/imptranstemplate/) und [Transaktionsimport](../../tenantportfolio/securityaccounts/transactionimport).
{{< mermaid >}}
graph TB
    A(Wertpapiertransaktion als PDF) --> B{Viele Transkationen?};
    B -- Anzahl >= 10 --> C[GT-PDF-Transform];
    C -- Import --> D[Transaktionsimport];
    B -- Anzahl < 10 --> G{GT Instanz vertrauenswürdig?};
    G -- Nein --> I{Trotzdem Import};
    I -- Ja --> C;
    I -- Nein --> K[Manuell erfassen];
    K --> F[(GT Database)];
    G -- Ja -> Drag and Drop ----> E{Tranaktion/en erkannt?};
    D -- Import ergänzen/korrigieren --> D;
    E -- Nein --> D;
   
{{< /mermaid >}}