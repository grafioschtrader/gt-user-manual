---
title: "Transaktion"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
Es wird unterschieden zwischen **Transaktionen** die sich nur auf **Bankkonten** beziehen oder solche bei denen ein **Instrument** beteiligt ist. Zudem können Transaktionen teilweise mittels **PDF** oder **CSV importiert** aber sicherlich **manuell erfasst** werden. Für bestehende **Wertpapiertransaktionen** kann GT zudem eigene PDF-Belege erzeugen, siehe [Transaktionsbelege](./receipt/).

## Transaktionsübersicht
Transaktionen in GT können aus fünf verschiedenen Subsystemen stammen. Das folgende Diagramm zeigt diesen übergeordneten Ablauf:

{{< mermaid >}}
graph LR
    M[Manuelle Erfassung] --> T((Transaktion))
    I[Import<br/>CSV / PDF] --> T
    PP[Import aus<br/>Portfolio Performance] --> T
    SO[Dauerauftrag] --> T
    SIM[Simulationskopie<br/>Portfolio-Kopie] -.-> T
    T --> C[Konto-Transaktion<br/>Einlage, Auszahlung,<br/>Kontozins, Gebühr,<br/>Kontoübertrag]
    T --> S[Wertpapier-Transaktion<br/>Kauf, Verkauf,<br/>Dividende, Finanzierungskosten]
{{< /mermaid >}}

- **Manuelle Erfassung** — der Benutzer erstellt jede Transaktion von Hand in der Anwendung. Alle Transaktionsarten werden unterstützt.
- **Import CSV/PDF** — Wertpapiertransaktionen können aus Brokerabrechnungen über den [Transaktionsimport](../tenantportfolio/securityaccounts/transactionimport) importiert werden.
- **Import aus Portfolio Performance, Ghostfolio oder Parqet** — die ganze Buchungsgeschichte einer Exportdatei wird in neue Portfolios übernommen (experimentell, nicht mit realen Portfolios getestet), siehe [Aus Portfolio Performance importieren](../tenantportfolio/portfolioperformance/).
- **Dauerauftrag** — wiederkehrende Einlagen, Auszahlungen, Käufe oder Verkäufe werden automatisch nach Zeitplan erstellt.
- **Simulationskopie (Portfolio-Kopie)** — bei der Erstellung eines Simulations-Mandanten aus einer Algo-Strategie werden Transaktionen aus dem Hauptportfolio kopiert.

### Welcher Ursprung erzeugt welche Transaktionsart
Nicht jeder Ursprung unterstützt jede Transaktionsart. Das folgende Diagramm zeigt die Zuordnung:

{{< mermaid >}}
graph TD
    subgraph origins [Transaktionsursprung]
        M[Manuelle Erfassung]
        I[Import CSV/PDF]
        PP[Import Portfolio Performance]
        SO[Dauerauftrag]
        SIM[Simulationskopie]
    end
    subgraph cashtx [Konto-Transaktionen]
        DEP[Einlage]
        WD[Auszahlung]
        INT[Kontozins]
        FEE[Gebühr / Kosten]
        AT[Kontoübertrag]
    end
    subgraph sectx [Wertpapier-Transaktionen]
        BUY[Kauf]
        SELL[Verkauf]
        DIV[Dividende / Zins]
        FC[Finanzierungskosten]
    end
    M --> cashtx
    M --> sectx
    I --> BUY
    I --> SELL
    I --> DIV
    PP --> cashtx
    PP --> BUY
    PP --> SELL
    PP --> DIV
    SO --> DEP
    SO --> WD
    SO --> BUY
    SO --> SELL
    SIM -.->|kopiert bestehende| cashtx
    SIM -.->|kopiert bestehende| sectx
{{< /mermaid >}}

### Was eine Transaktion benötigt
Jede Transaktion verweist auf ein Bankkonto, eine Transaktionsart und eine Transaktionszeit. Je nach Art werden zusätzliche Daten benötigt. Durchgezogene Linien zeigen erforderliche Verweise, gestrichelte Linien bedingte.

{{< mermaid >}}
graph TD
    TX[Transaktion] --> CA[Bankkonto<br/>immer erforderlich]
    TX --> TT[Transaktionsart]
    TX --> TIME[Transaktionszeit]
    TT --> CASH[Konto-Transaktion]
    TT --> SEC[Wertpapier-Transaktion]
    CASH --> AMOUNT[Betrag]
    CASH -.-> |Kontoübertrag| PAIR[Währungspaar +<br/>Verknüpfte Transaktion]
    SEC --> SA[Wertpapierdepot]
    SEC --> SECURITY[Instrument]
    SEC --> UNITS[Anzahl + Kurs pro Einheit]
    SEC -.-> |verschiedene Währungen| CP[Währungspaar +<br/>Wechselkurs]
    SEC -.-> |optional| COSTS[Steuer + Transaktionskosten]
    SEC -.-> |Anleihen| ACCR[Stückzinsen]
    SEC -.-> |Margin-Instrumente| CONN[Verknüpfte Transaktion]
{{< /mermaid >}}

Fallen bei einer Transaktion zwei Währungen zusammen, also bei einem Kontoübertrag zwischen zwei Währungen oder wenn Instrument- und Kontowährung auseinanderfallen, benötigt GT ein **Währungspaar** für den Wechselkurs. Ist dieses noch nicht vorhanden, wird es beim Erfassen automatisch erstellt, siehe [Währungspaar und Kryptowährungen](../watchlistinstrument/instrument/currencypair/).

## Eigenschaften und Plausibilitäten
Bestimmte Plausibilisierungen werden unabhängig der **Transaktionsart** unterlassen bzw. durchgeführt.  
- Ob ein Konto überzogen werden darf, hängt vom Feld **Sollzins** des [Kontos](../tenantportfolio/cashaccount/) ab. Ist **Sollzins** leer, lehnt das Backend Transaktionen ab, die zu einem negativen Kontostand führen würden — dies gilt für das Erstellen, Bearbeiten und Löschen von Transaktionen. Ist ein Wert eingetragen (auch 0), ist eine Kontoüberziehung erlaubt.
- **Transaktionszeit**:
  - Transaktionszeit von Wertpapiertransaktionen sind gemäss dem globalen Handelskalender definierten Handelstagen erlaubt.
  - Bezüglich der Transaktionszeit bei Konto Transaktionen gibt es keine Einschränkung.
  - Die Transaktionszeit ist die Ortszeit, wie sie auf der Abrechnung steht. Sie wird ohne Zeitzone gespeichert und unabhängig von der Zeitzone des Computers immer gleich angezeigt. Wer einen Verkauf am 15.09.2026 um 16:00 Uhr in New York erfasst, sieht ihn auch nach einer Reise nach Sydney weiterhin am 15.09.2026 um 16:00 Uhr. So bleiben der Transaktionstag und alles, was davon abhängt, wie der Wechselkurs des Tages, die Bestände und das Steuerjahr, vom Aufenthaltsort unabhängig.
- **Geschlossen bis**: Transaktionen, deren Transaktionszeit an oder vor dem massgebenden Datum **Geschlossen bis** liegt, können weder erstellt noch geändert oder gelöscht werden. Das Datum stammt aus dem [Portfolio](../tenantportfolio/portfolio/) oder ersatzweise vom [Klienten](../tenantportfolio/client/#eigenschaften). Ausgenommen sind die Funktionen **Steuerstatus umschalten** und **Ex-Tag aus Steuerdaten setzen** der Auswertung [Dividende und Zins](../reportportfolio/dividends/), da diese nur steuerliche Angaben ändern.

{{% callout style="note" title="Transaktionszeiten aus früheren Versionen" %}}
Bis zur Version 0.37.1 wurde die Transaktionszeit je nach Zeitzone des Computers verschoben angezeigt, in der Schweiz beispielsweise um eine bis zwei Stunden später. Wurde eine solche Transaktion bearbeitet und gespeichert, übernahm GT die verschobene Zeit. Bei Buchungen am späten Abend konnte dadurch sogar der Folgetag angezeigt werden. Wurde eine solche Transaktion gespeichert, lag sie danach tatsächlich auf dem Folgetag, samt Bestand und Wechselkurs dieses Tages. Diese Verschiebungen lassen sich nicht automatisch erkennen und werden nicht korrigiert. Stimmt die Zeit einer älteren Transaktion nicht mit der Abrechnung überein, kann sie von Hand berichtigt werden.
{{% /callout %}}

## Keine Stornobuchungen
Eine Bank oder Handelsplattform kann eine ausgeführte Buchung nicht mehr verändern. Ist sie falsch, folgt eine Gegenbuchung, das Storno, und meistens danach die richtige Buchung. In GT lässt sich dagegen jede Transaktion jederzeit ändern oder löschen. Darum kennt GT **keine Stornobuchung**, und das ist Absicht: Eine falsche Buchung wird berichtigt und nicht durch eine zweite Buchung aufgehoben.

Ein Beispiel: Ihr Konto weist 10'000 CHF auf. Am 10. März schreibt die Bank eine Dividende von 500 CHF gut, am 17. März storniert sie diese. Die Dividende hat Ihnen also nie zugestanden. So unterscheiden sich die beiden Vorgehensweisen:

| | Mit Stornobuchung | Dividende in GT gelöscht |
|---|---|---|
| Kontostand am 14. März (Bank: 10'500 CHF) | 10'500 CHF | 10'000 CHF |
| Kontostand ab dem 17. März (Bank: 10'000 CHF) | 10'000 CHF | 10'000 CHF |
| Dividendenertrag, Zeitraum endet am 14. März | 500 CHF, zu hoch | 0 CHF, richtig |
| Dividendenertrag, Zeitraum beginnt am 14. März | −500 CHF, zu tief | 0 CHF, richtig |

Mit der Stornobuchung stimmt der Kontostand an jedem Tag mit dem Kontoauszug überein, dafür zeigt GT während einer Woche einen Ertrag, den es nie gab. Liegt zwischen Buchung und Storno ein Jahreswechsel, sind sogar zwei Jahre verfälscht: das eine weist zu viel Ertrag aus, das andere zu wenig. Ohne Stornobuchung ist es umgekehrt: Der Ertrag stimmt in jedem Zeitraum, dafür weicht der Kontostand für die Tage zwischen Buchung und Storno vom Kontoauszug ab.

GT soll zeigen, was Ihre Anlagen tatsächlich eingebracht haben, und nicht jeden Irrtum der Bank nachzeichnen. Die Abweichung des Kontostands ist vorübergehend, hat eine bekannte Ursache und verschwindet mit dem Datum des Stornos. Zudem bleibt die Transaktionsliste ohne Buchungspaare, die sich gegenseitig aufheben, übersichtlich.

So gehen Sie bei einem Storno der Bank vor:
- **Ersatzlos storniert**: Löschen Sie die ursprüngliche Transaktion.
- **Storniert und neu gebucht**: Ändern Sie die ursprüngliche Transaktion auf die richtigen Werte. Das Storno und die neue Buchung erfassen Sie nicht.

{{% callout style="note" title="Kontostand weicht vom Kontoauszug ab" %}}
Stimmt der Kontostand in GT an einem vergangenen Tag nicht mit dem Kontoauszug überein, prüfen Sie zuerst, ob die Bank in dieser Zeit etwas storniert hat. Ab dem Datum des Stornos müssen die beiden Saldi wieder übereinstimmen. Tun sie das nicht, liegt ein anderer Fehler vor.
{{% /callout %}}

Liegt die ursprüngliche Transaktion im Zeitraum, der mit **Geschlossen bis** geschützt ist, setzen Sie dieses Datum für die Berichtigung vorübergehend zurück.

### Eine Gutschrift ist kein Storno
Ein Storno hebt eine Fehlbuchung auf. Eine Gutschrift ist dagegen ein eigener Vorgang, und die frühere Buchung bleibt richtig. Ein Beispiel: Ihre Bank belastet 90 CHF Depotkosten und erstattet später im Jahr 20 CHF davon zurück, weil Sie genügend gehandelt haben. Die 90 CHF waren korrekt und bleiben unverändert. Die 20 CHF erfassen Sie am Tag der Gutschrift als **Konto- und Depotkosten** mit dem negativen Betrag −20. Kontostand und Kosten stimmen so an jedem Tag, und über das Jahr ergeben sich Kosten von 70 CHF. Für solche Fälle lässt GT bei einigen Transaktionsarten negative Beträge zu.

## Maximale Anzahl Transaktionen pro Klient
Die Gesamtzahl der Transaktionen pro Klient ist begrenzt. Den Höchstwert legt der Administrator über die Limite **Transaktion** der Limitenart **Gesamtanzahl** fest, welche nach **Mandant** gezählt wird (Standardwert 5000, siehe [Limite Informationsklasse]({{% relref "/admindata/entitylimit" %}})). Ist diese Grenze erreicht, können keine weiteren Transaktionen mehr hinzugefügt werden, bis bestehende Transaktionen gelöscht werden oder der Administrator den Höchstwert erhöht. Durch das Löschen von Transaktionen wird wieder Platz frei, da immer der aktuelle Bestand gezählt wird.

{{% callout style="info" title="Verhalten beim Erreichen der Grenze" %}}
Je nach Herkunft einer Transaktion verhält sich GT beim Erreichen der Grenze unterschiedlich:
- **Manuell erfasste Einzeltransaktion**: Die Erfassung wird mit einer Fehlermeldung abgelehnt.
- **Kontoübertrag und Wertpapieraktion** (ISIN-Änderung, Wertpapiertransfer): Diese erzeugen mehrere zusammengehörige Transaktionen auf einmal. Sie werden abgelehnt, wenn die Grenze bereits erreicht ist. Liegt der Bestand noch darunter, wird die Aktion vollständig ausgeführt, auch wenn die Grenze dadurch geringfügig überschritten wird.
- **Import**: Bereits vor dem ersten Schreibvorgang wird geprüft, ob der ganze Import unter die Grenze passt. Ist das nicht der Fall, so wird der Import vollständig abgelehnt und es wird keine einzige Transaktion übernommen; die Meldung nennt die Grenze, den bestehenden Bestand und die Anzahl der hinzukommenden Transaktionen. Ein Import, der ausschliesslich bestehende Transaktionen aktualisiert, gelingt immer, da er nichts hinzufügt.
- **Dauerauftrag**: Auch automatische Ausführungen werden beim Erreichen der Grenze gestoppt. Die betroffene Ausführung wird als Fehler vermerkt und beim nächsten Lauf automatisch wieder aufgenommen, sobald wieder Platz vorhanden ist.
{{% /callout %}}

## Import von Wertpapiertransaktion als CSV
Für den initialen Import der Transaktionen eines Portfolios ist **CSV** wohl die beste Alternative, vorausgesetzt die **CSV**-Datei enthält auch Angaben wie die **Transaktionskosten** und den **Steuerbetrag** bei den **Wertpapiertransaktionen**. Leider ergibt die Erfahrung, dass viele **Handelsplattformen** nur unvollständige **CSV** liefern. **CSV**-Dateien können nur indirekt über [Transaktionsimport](../tenantportfolio/securityaccounts/transactionimport) zu Transaktion werden, dabei wird wie bei **PDF**-Import eine **Importvorlage** der [Import Vorlagengruppe](../basedata/imptranstemplate/) benötigt. Gundlegende Vorteile von **CSV** sind:
- Eine Anonymisierung ist wahrscheinlich nicht notwendig oder einfach zu bewerkstelligen.
- Alle für eine Transaktion notwendigen Informationen könnten vorliegen.

Führen Sie Ihre Anlagen bisher in Portfolio Performance, Ghostfolio oder Parqet, können Sie Konten, Depots und die ganze Buchungsgeschichte mit dem [Import aus Portfolio Performance](../tenantportfolio/portfolioperformance/) übernehmen (experimentell, nicht mit realen Portfolios getestet). Er benötigt keine Importvorlage.

## Genauigkeit von Beträgen und Kursen
Für das Zahlenformat von Beträgen und Kursen wurde ein Kompromiss zwischen den Währungen Iranischer Rial und Bitcoin gefunden. Für den Iranischen Rial werden die Vorkommastellen und für Bitcoin die Nachkommastellen verwendet. 

#### Vorkommastellen
Es sind maximal 14 Vorkommastellen für Beträge und Kurse möglich. Dies sollte für die Darstellung der Währung Iranischer Rial ausreichend sein.

#### Nachkommastellen
Grundsätzlich werden Beträge und Kurse intern mit 8 Nachkommastellen gespeichert. Dies kann zu kleinen Ungenauigkeiten führen. Ein reales Beispiel: Es gibt einen Zins von 1355.70 für die Menge von 1300 Anteilen, dies ergibt einen Zins von »1.04284615384615...« pro Anteil. In GT kann nur 1.04284615 eingegeben und gespeichert werden. Die Berechnung 1.04284615 x 1300 ergibt 1355.699995. Diese kleine Ungenauigkeit wird in der aktuellen GT Version noch sichtbar dargestellt. Kurse zeigt GT je nach ihrer Höhe mit weniger Stellen an, siehe [Nachkommastellen bei Kursen]({{% relref "/reportportfolio#nachkommastellen-bei-kursen" %}}).

#### Unterschiedliche Genauigkeiten bei Währungen
Die meisten Währungen haben eine Unterteilung von 100, wie beispielsweise der CHF, EUR, USD. Der Kuwait-Dinar ist eine Tausenderwährung, somit wird eine Genauigkeit von 3 Nachkommastellen erwartet. Bei Kryptowährungen wie dem Bitcoin werden 8 Nachkommastellen erwartet. Schliesslich gibt es auch Währungen die auf Nachkommastellen verzichten, dazu gehört der Japanische Yen. Diese unterschiedlichen Genauigkeiten werden über die globale Einstellung «gt.currency.precision» abgebildet, die der Administrator in den [globalen Einstellungen](../admindata/globalsettings/) anpassen kann. Währungen ohne Eintrag werden mit 2 Nachkommastellen geführt. Diese Genauigkeit wird bei der Prüfung des Totalbetrags einer Transaktion und bei der nachfolgend beschriebenen automatischen Korrektur berücksichtigt.

{{% callout style="info" title="Automatische Korrektur von Wechselkurs oder Kurs/Div/usw" %}}
Es kann vorkommen, dass in den Transaktionsbelegen gerundete oder gekürzte Nachkommastellen angegeben sind. Aufgrund der Nachkommastellen einer Währung versucht das GT-Backend, den gewünschten Betrag der Kontobuchung möglichst durch Anpassung des Wechselkurses bzw. des Kurses zu erreichen. So wird z.B. aus der Kontobuchung CHF 2887.84995323 ein Betrag von CHF 2887.85 durch Anpassung des Wechselkurses, falls vorhanden, oder sonst durch Anpassung von Kurs/Div/usw. angestrebt. In der Realität wird in diesem Beispiel möglicherweise ein Betrag von CHF 2887.84999998 erreicht.
{{% /callout %}}