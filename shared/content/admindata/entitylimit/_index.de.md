---
title: "Limite Informationsklasse"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 45
archetype: "default"
---
{{< app short >}} begrenzt an vielen Stellen, wie viele Daten entstehen dürfen. Diese Begrenzungen heissen **Limiten**. Eine einzelne Limite bezieht sich dabei immer auf eine [Informationsklasse]({{% relref "/glossar" %}}) {{% product gt %}}— also beispielsweise auf Wertpapier, Watchlist, Konto oder Transaktion —{{% /product %}}, weshalb die Ansicht zu deren Verwaltung **Limite Informationsklasse** heisst. Öffnen Sie unter **Administrative Daten** den Eintrag **Nur Admin** und wählen Sie den Reiter **Limite Informationsklasse**.

Eine Limite beantwortet eine von zwei Fragen: wie viele Einträge einer Informationsklasse insgesamt bestehen dürfen, oder wie viele Operationen ein Benutzer an einem einzelnen Tag darauf ausführen darf. Der Sinn dieser Begrenzungen ist der Schutz vor einer Überflutung mit Daten, insbesondere durch einen Zugriff, der die Benutzeroberfläche umgeht und die Programmierschnittstelle direkt anspricht.

{{% callout note %}}
Früher wurden diese Werte in den [globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}) als einzelne Eigenschaften gepflegt. Sie sind dort nicht mehr enthalten, sondern werden vollständig in der hier beschriebenen Ansicht verwaltet. Bestehende Installationen haben ihre bisher eingestellten Werte dabei behalten.
{{% /callout %}}

## Die drei Limitenarten
Jede Limite gehört zu genau einer **Limitenart**, und diese bestimmt, was überhaupt gezählt wird.

| Limitenart | Bedeutung |
|---|---|
| **Gesamtanzahl** | Die Höchstzahl an Einträgen, die dauerhaft bestehen dürfen. Gezählt wird immer der aktuelle Bestand, das Löschen von Einträgen schafft also wieder Platz. |
| **Änderungen pro Tag** | Die Höchstzahl an Erstellungs-, Änderungs- und Löschoperationen, die ein Benutzer an einem Kalendertag auf dieser Informationsklasse ausführen darf. |
| **Abfragen pro Tag** | Die Höchstzahl an Abrufen pro Kalendertag. {{% product gt %}}Diese Limitenart wird zur Zeit ausschliesslich für den Abruf historischer Kursdaten verwendet, siehe {{% optref "/watchlistinstrument/externaldata/historyquote/pricedata" "Kursdaten" %}}.{{% /product %}} |

Bei einer Limite der Art **Gesamtanzahl** ist zusätzlich anzugeben, aus wessen Sicht gezählt wird. Die Spalte **Gezählt nach** kennt dafür drei Möglichkeiten: **Mandant** zählt nur die Einträge des jeweiligen Klienten, **Ersteller** zählt die Einträge, die ein bestimmter Benutzer angelegt hat, und **Systemweit** zählt alle Einträge unabhängig von deren Herkunft. Handelt es sich um eine Limite auf den Bestandteilen eines übergeordneten Eintrags {{% product gt %}}— etwa auf den Instrumenten einer Watchlist —{{% /product %}}, so nennt die Spalte **Element** diesen Bestandteil, und die Spalte **Zählbereich** legt fest, ob **Pro einzelnes** übergeordnetes Element gezählt wird oder **Über alle** hinweg. Die beiden Limitenarten für den Tag kennen weder Zählbereich noch eine Angabe zum Zählen und lassen diese Spalten leer.

## Geltungsbereich einer Limite
Für dieselbe Limite können mehrere Zeilen bestehen, die sich in ihrem Geltungsbereich unterscheiden. Eine Zeile ohne **Rolle** und ohne **Benutzer** ist der **Standardwert** und gilt für alle. Eine Zeile mit einer Rolle gilt für alle Benutzer dieser Rolle, eine Zeile mit einem Benutzer nur für diesen einen Benutzer.

Welcher Wert für einen bestimmten Benutzer tatsächlich greift, ermittelt {{< app short >}} in fester Reihenfolge:

```mermaid
graph TD
    A[Limite für einen Benutzer gesucht] --> B{Zeile für diesen Benutzer?}
    B -- ja --> B1[Dieser Wert gilt]
    B -- nein --> C{Zeile für die privilegierteste Rolle des Benutzers?}
    C -- ja --> C1[Dieser Wert gilt]
    C -- nein --> D{Zeile mit dem Standardwert?}
    D -- ja --> D1[Dieser Wert gilt]
    D -- nein --> E[Keine Begrenzung]
```

Zwei Eigenheiten dieser Reihenfolge sind wichtig. Erstens wird bei den Rollen ausschliesslich die **privilegierteste Rolle** des Benutzers berücksichtigt; die Rangfolge lautet Administrator, Privilegierter Benutzer, Benutzer ohne Limits, Benutzer mit Limits. Eine Zeile für eine niedrigere Rolle, die derselbe Benutzer ebenfalls besitzt, wird nicht herangezogen. Zweitens bedeutet eine fehlende Zeile keine Sperre, sondern **keine Begrenzung** — eine Informationsklasse, für die überhaupt keine Zeile besteht, ist unbeschränkt.

Ist die Spalte **Gültig bis** gesetzt und liegt dieses Datum in der Vergangenheit, so wird die Zeile übersprungen und die Suche mit dem nächsten Schritt fortgesetzt. Abgelaufene Zeilen werden nicht automatisch entfernt; sie bleiben in der Tabelle sichtbar und können vom Administrator gelöscht werden.

## Eigenschaften und Tabellenspalten
- **Entität**: Die Informationsklasse, für welche die Limite gilt{{% product gt %}}, beispielsweise Wertpapier, Watchlist oder Transaktion{{% /product %}}.
- **Daten**: Ein Symbol, das anzeigt, ob die Informationsklasse **private Daten** eines einzelnen Klienten enthält oder **gemeinsame Daten**, die allen Klienten zur Verfügung stehen. Der zugehörige Text erscheint als Kurzhinweis, wenn Sie mit dem Mauszeiger auf dem Symbol verweilen.
- **Limitenart**: Gesamtanzahl, Änderungen pro Tag oder Abfragen pro Tag.
- **Element**: Der gezählte Bestandteil bei einer Limite auf einem übergeordneten Eintrag{{% product gt %}}, beispielsweise Instrument, Split oder Historische Periode{{% /product %}}. Bleibt sonst leer.
- **Zählbereich**: Über alle oder Pro einzelnes. Nur bei einer Limite mit Element belegt.
- **Gezählt nach**: Mandant, Ersteller oder Systemweit. Nur bei der Limitenart Gesamtanzahl belegt.
- **Rolle**: Die Benutzerrolle, für welche diese Zeile gilt. Bleibt beim Standardwert und bei einer benutzerbezogenen Zeile leer.
- **Benutzer**: Die Kennung des Benutzers, für den diese Zeile gilt. Bleibt beim Standardwert und bei einer rollenbezogenen Zeile leer.
- **Limite**: Der Wert, der nicht überschritten werden darf.
- **Gültig bis**: Das Datum, bis zu dem diese Zeile angewendet wird. Bleibt das Feld leer, so gilt die Zeile unbefristet.

Die Tabelle vereint alle Limitenarten und wird dadurch lang. Aus diesem Grund ist die **Filterzeile** von Beginn weg eingeblendet und erlaubt es, die Tabelle nach Entität, Limitenart, Zählbereich, Gezählt nach oder Rolle einzugrenzen. Über das Kontextmenü lässt sich die Filterzeile mit **Filterzeile ein-/ausblenden** wieder ausblenden, wobei die eingegebenen Filter dabei zurückgesetzt werden.

## Limite erstellen, bearbeiten und löschen
- **Erstellen Limite Informationsklasse** über das Kontextmenü.
- **Bearbeiten Limite Informationsklasse** über das Kontextmenü bei selektierter Zeile.
- **Löschen Limite Informationsklasse** über das Kontextmenü bei selektierter Zeile.

Im Dialog wird die Limite über ein einziges Auswahlfeld bestimmt. Die angebotenen Einträge nennen die Informationsklasse und — sofern vorhanden — das Element, gefolgt von Limitenart, Zählbereich und der Angabe zum Zählen in Klammern. Diese Auswahl ist notwendig, weil einzelne Informationsklassen mehrere Limiten tragen{{% product gt %}}: die Instrumente einer Watchlist sind einmal **Pro einzelnes** und einmal **Über alle** begrenzt, und beide Limiten betreffen dieselbe Informationsklasse{{% /product %}}.

Aus der getroffenen Auswahl ergeben sich die Felder **Limitenart** und **Bereich**. Diese werden lediglich angezeigt und können nicht bearbeitet werden. Beim Erstellen einer neuen Limite wird zudem der vorgesehene Standardwert als Vorschlag in das Feld **Limite** übernommen. Bearbeitbar sind:

- **Rolle**: Die Benutzerrolle, für welche die Limite gelten soll. Bleibt das Feld leer und wurde der Dialog nicht aus der Benutzerverwaltung geöffnet, so entsteht der Standardwert für alle. Eine Limite gilt entweder für eine Rolle oder für einen einzelnen Benutzer, niemals für beides zugleich.
- **Limite**: Der Höchstwert. Zulässig sind Werte von 1 bis 1'000'000; für einzelne Limiten gilt zusätzlich eine engere Einschränkung{{% product gt %}}, beispielsweise 2 bis 24 bei den Instrumenten pro Korrelationsset{{% /product %}}. Diese engeren Regeln folgen derselben Syntax wie die [Eingaberegeln der globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}).
- **Gültig bis**: Das Datum, bis zu dem die Limite angewendet wird. Bleibt das Feld leer, so ist die Limite unbefristet.

Die einmal gewählte Limite kann nachträglich nicht mehr geändert werden, denn sie identifiziert die Zeile; das Auswahlfeld ist beim Bearbeiten deshalb gesperrt. Ebenso wird pro Limite und Geltungsbereich nur eine einzige Zeile geführt, weshalb die Auswahl bereits vergebene Einträge nicht mehr anbietet.

{{% callout warning %}}
Der **Standardwert** einer fest vorgesehenen Limite der Art Gesamtanzahl lässt sich nicht löschen, sondern nur ändern. Ohne ihn wäre die betreffende Limite unbeschränkt, und genau das soll nicht unbeabsichtigt geschehen. Bei diesen Zeilen wird das Löschen im Kontextmenü nicht angeboten. Zeilen für eine Rolle oder einen Benutzer sowie sämtliche Zeilen der beiden Tagesarten lassen sich uneingeschränkt löschen.
{{% /callout %}}

{{% product gt %}}
## Welche Limiten sind vorgegeben
Die folgenden Werte gelten für eine neu aufgesetzte Installation. Wurde ein Wert in einer bestehenden Installation je verändert, so blieb dieser veränderte Wert erhalten.

### Gesamtanzahl pro Klient
Transaktion 5000, Bankkonto 30, Portfolio 20, Depot 20, Watchlist 30, Korrelationsset 10, Dauerauftrag 50, Simulationsumgebung 5, Steuerjahr-Korrektur 1000, Eingeladene Nur-Lese-Betrachter 20 und Sprachmodell-Anbieter 4. Für den Import von Transaktionen gelten Importsatz 20 und Importposition 8000, für den Import über GTNet GTNet-Instrumentenimportsatz 200; für die Rolle **Benutzer mit Limits** ist der GTNet-Instrumentenimportsatz auf 50 gesenkt.

Die Strategien sind ebenfalls pro Klient begrenzt: Strategiehierarchie 20, Strategie Anlageklasse 200, Strategie Wertpapier 2000 und Strategie Definition 4000. Dazu kommen die Daten, die {{< app short >}} bei der Auswertung der Strategien selbst schreibt: Positionslebenszyklus der Strategie 10000 und Strategieereignisprotokoll 200000.

### Gesamtanzahl innerhalb eines übergeordneten Eintrags
Instrumente pro Watchlist 200 und Instrumente über alle Watchlisten eines Klienten 2000, Instrumente pro Korrelationsset 20, Splits pro Instrument 20 sowie historische Perioden pro Instrument 20. Die beiden letzten werden systemweit gezählt, weil ein Instrument gemeinsame Daten sind. Weiter gelten Importpositionen pro Importsatz 2000 sowie GTNet-Instrumentenimportpositionen pro GTNet-Instrumentenimportsatz 200 und über alle GTNet-Instrumentenimportsätze eines Klienten 1000; für die Rolle **Benutzer mit Limits** sind es 50 beziehungsweise 250.

### Gesamtanzahl pro Ersteller
Diese Limiten begrenzen, wie viele Einträge ein einzelner Benutzer über die Zeit anlegen kann. Solche Daten waren bisher nur pro Tag begrenzt und konnten dadurch unbeschränkt anwachsen. Die Werte sind als Schranke gegen Missbrauch gedacht und liegen deutlich über dem, was bei normaler Nutzung anfällt.

Für gemeinsame Daten gelten: Wertpapier 2000, Währungspaar 500, Anlageklasse 200, Handelsplatz 100, Instrument ohne Kursdaten 200, GTNet-Instrumentenimport 20000, Generischer Connector 20, Import Vorlagengruppe 50, Importvorlage 300, Handelskalender-Regeln 200, Handelsplattform Plan 100 und Risikofreier-Zinssatz-Zuordnung 50. Der Import über {{% optref "/basedata/gtnetsecurityimport" "GTNet" %}} wird bewusst getrennt gezählt, damit der Abgleich mit anderen {{< app short >}}-Instanzen das Kontingent für manuell erfasste Wertpapiere nicht aufbraucht.

Für Daten, die nur dem jeweiligen Benutzer gehören, gelten: Zusatzfeld Instrument 50, Definition Zusatzfeld allgemein 50, Einstellung Nachrichten 50, Nachricht/en 2000, Limitverstösse 100 und Passkey 10. Bei den Nachrichten zählen nur die gesendeten; empfangene Nachrichten belasten das Kontingent nicht. Die Anfrage zur Aufhebung einer Sperre ist von **Limitverstösse** ausgenommen, damit ein gesperrter Benutzer den Administrator immer erreichen kann.

Ein Benutzer darf zudem höchstens 20 **Verwaltete Klienten** anlegen. Gezählt werden die Klienten, die er verwaltet; wird ein verwalteter Klient gelöscht, wird wieder ein Platz frei.

Historische Kursdaten und archivierte historische Kursdaten haben bewusst keine Gesamtanzahl. Ihr Umfang folgt aus der begrenzten Anzahl Instrumente, und ihr Wachstum ist durch die Änderungen pro Tag begrenzt.

{{% /product %}}
{{< product gt >}}
{{% callout info %}}
Wird ein Benutzer gelöscht und werden dessen gemeinsame Daten einem anderen Benutzer übertragen, siehe [Besitzer von Entitäten wechseln]({{% relref "/admindata/user" %}}), so zählen diese Einträge fortan beim neuen Besitzer. Das ist beabsichtigt: die Limite begrenzt, wer für die Einträge verantwortlich ist, und nicht, wer sie ursprünglich erfasst hat.
{{% /callout %}}
{{< /product >}}
{{% product gt %}}

### Änderungen pro Tag
Diese Limiten sind mit wenigen Ausnahmen ausschliesslich für die Rolle **Benutzer mit Limits** vorgegeben. Anlageklasse 10, Handelsplatz 10, Wertpapier 50, Währungspaar 15, Historischer Kurs 15, Archivierte historische Kursdaten 15, Geänderte Handelskalenderjahre 60, Importvorlage 10, Import Vorlagengruppe 3, Handelsplattform Plan 3, Handelskalender-Regeln 4, Zusatzfeld Instrument 20, GTNet-Instrumentenimport 60, Generischer Connector 10, Risikofreier-Zinssatz-Zuordnung 2, Instrument ohne Kursdaten 3, Importsatz 12, Importposition 5000, GTNet-Instrumentenimportsatz 3, GTNet-Instrumentenimportposition 100, Nachricht/en 200, Einstellung Nachrichten 12, Definition Zusatzfeld allgemein 20, Limitverstösse 10, {{< app short >}} Net 5, GTNet-Konfiguration 3, GTNet-Entitätskonfiguration 10, {{< app short >}} Message 20 und Automatische Nachricht 20.

**Geänderte Handelskalenderjahre** zählt die Jahre eines Handelsplatzes, deren Handelskalender geändert oder kopiert werden, nicht die einzelnen Handelstage. **GTNet-Instrumentenimport** ist die einzige tägliche Grenze für die Wertpapiere, die ein Import über GTNet anlegt; die Limite **Wertpapier** wird dabei nicht belastet.

Für alle Rollen gelten **Manuelle Alarmaktionen** mit 100 pro Tag, **Sprachmodell-Anbieter** mit 20 Änderungen pro Tag, **Passkey** mit 10 Änderungen pro Tag, **Sprachmodell-Anfrage** mit 500 pro Tag und **Websuchen nach Wertpapieraktionen pro Tag** mit 60. Bei den Passkeys zählen das Hinzufügen und das Löschen, nicht aber die Anmeldung mit einem Passkey. Bei den manuellen Alarmaktionen zählt jede sofortige Auswertung der Alarme und jede wiederholte Zustellung einer Benachrichtigung, die ein Benutzer von Hand auslöst. Die Sprachmodell-Anfrage zählt jede Runde zu einem Sprachmodell, auch einen Schlüsseltest, einen fehlgeschlagenen Versuch und einen Ausweichversuch, und schützt damit die Rechenzeit der Instanz. Die Kosten ihrer eigenen Schlüssel begrenzen die Benutzer selbst mit dem täglichen Abfragelimit jedes {{% optref "/intro/settings/ai/providerkeys" "Sprachmodell-Schlüssels" %}}. Die Websuchen bezahlt die Installation; sie fallen bei der {{% optref "/basedata/securityaction/hints" "Recherche fehlender Wertpapieraktionen" %}} an.

### Abfragen pro Tag
Abruf historischer Kurse (Instrumente pro Tag) 250, ebenfalls für die Rolle **Benutzer mit Limits**.

Die Auswahl im Dialog reicht bewusst weiter als diese Aufzählung: für **Änderungen pro Tag** werden praktisch alle Informationsklassen angeboten, auch solche ohne vorgegebenen Wert. Diese sind unbeschränkt, bis der Administrator eine Zeile dafür anlegt.

{{% /product %}}

## Was passiert beim Überschreiten
Wird eine Limite der Art **Gesamtanzahl** erreicht, so lässt sich kein weiterer Eintrag erstellen, bis bestehende Einträge gelöscht werden oder der Administrator den Wert erhöht. {{% product gt %}}Beim Import von Transaktionen wird dies bereits vor dem ersten Schreibvorgang geprüft: würde der Import die Limite des Klienten überschreiten, so wird er vollständig abgewiesen und es wird keine einzige Transaktion übernommen. Die Meldung nennt dabei die Limite, den bestehenden Bestand und die Anzahl der hinzukommenden Transaktionen.{{% /product %}}

Wird eine Limite der Art **Änderungen pro Tag** erreicht, so erhält der Benutzer einen entsprechenden Hinweis und kann eine Erhöhung beantragen. Der Ablauf dieses Antrags ist unter [Benutzer Einstellungen]({{% relref "/admindata/user" %}}) beschrieben. Das Erreichen dieser Limite ist gewöhnliche Nutzung und wird dem Benutzer nicht als Verstoss angerechnet.

Anders verhält es sich beim Erreichen der Limite **Abfragen pro Tag**: hier wird zusätzlich der Zähler **Verstoss Anfragelimit** des Benutzers erhöht. Überschreitet dieser Zähler den in den globalen Einstellungen hinterlegten Schwellenwert, so wird der Benutzer gesperrt und muss vom Administrator wieder freigegeben werden.

{{% callout note %}}
Die Prüfung einer Limite und das Schreiben des neuen Eintrags erfolgen nicht in einem Zug. Treffen mehrere Anfragen desselben Benutzers gleichzeitig ein, so kann eine Limite deshalb um die Anzahl der gleichzeitigen Anfragen überschritten werden; die nächste Anfrage wird dann abgewiesen. Limiten sind als Schutz vor einer Überflutung gedacht und nicht als exakte Buchführung.
{{% /callout %}}
