---
title: "Abspaltung"
date: 2026-12-28T12:00:00+01:00
lastmod: 2026-12-10T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
Bei einer Abspaltung (Spin-off) erhalten die Aktionäre des Mutterunternehmens Anteile an einem oder mehreren neuen Unternehmen. Die Stückzahl des Mutterwertpapiers bleibt gleich. Ein Teil seines Einstands geht auf die abgespaltenen Wertpapiere über, in GT **Zielwertpapiere** genannt.

Das folgende Diagramm zeigt die Aufgaben von Administrator und Benutzer, von der Erfassung der Abspaltung bis zur Anwendung auf die eigenen Depots:

{{< mermaid >}}
sequenceDiagram
    participant A as Administrator
    participant S as System (GT)
    participant B as Benutzer

    A->>S: Abspaltung erfassen: Mutter, Ex-Tag und<br/>ein bis zehn Zielwertpapiere mit Verhältnis
    opt Aufteilungen aus Schlusskursen vorschlagen
        S-->>A: Gemeinsamer Kurstag, Schlusskurse<br/>und geschätzte Anteile
    end
    A->>S: Speichert die Einstandsaufteilungen mit Quelle<br/>und deutscher steuerlicher Einordnung
    opt Zielwertpapier noch nicht in GT
        S->>S: Sucht es bei den Datenanbietern<br/>und speichert es als neues Wertpapier
    end
    S->>S: Zählt die Mandanten mit Bestand vor dem Ex-Tag
    S->>S: Hintergrundaufgabe: Splits lesen, Kursbasis bestimmen,<br/>Kurshistorie der Mutter neu laden
    S->>B: Benachrichtigung per interner Mail
    B->>S: Abspaltung anwenden
    S-->>B: Vorschau pro Depot und Zielwertpapier: Stückzahlen,<br/>Kurse, Beträge und vorhandene Buchungen
    B->>S: Wählt pro Depot Buchen, eigene Buchungen<br/>verbinden oder Überspringen und erfasst allenfalls einbehaltene Steuer
    S->>S: Erzeugt pro gebuchtem Depot Verkauf und Rückkauf<br/>der Mutter sowie einen Kauf je Zielwertpapier
    S-->>B: Status: Angewendet
    opt Korrektur
        A->>S: Abspaltung bearbeiten: neue Einstandsaufteilung
        S->>S: Auswertungen rechnen mit den neuen Anteilen,<br/>die Buchungen bleiben unverändert
    end
{{< /mermaid >}}

## Abspaltung erfassen
Ein Administrator öffnet **Basisdaten → Wertpapieraktion** und wählt im Kontextmenü der Tabelle **Abspaltung erfassen**. Er wählt das Mutterwertpapier und gibt den Ex-Tag an. Spaltet ein Unternehmen am selben Tag mehrere Gesellschaften ab, gehören alle in dieselbe Abspaltung, wie im [Beispiel Vivendi](#beispiel-vivendi).

In der Tabelle **Zielwertpapiere** steht eine Zeile pro neuer Gesellschaft, höchstens zehn. **Zielwertpapier aus den Instrumenten hinzufügen** übernimmt ein Wertpapier, das GT bereits kennt. **Zielwertpapier über ISIN und Handelswährung hinzufügen** ist für ein Wertpapier gedacht, das noch fehlt: GT sucht es beim Speichern bei den Datenanbietern, ausgehend von der Börse des Mutterwertpapiers, und legt es mit Name, Ticker und Konnektoren an. Findet die Suche keine Kotierung, lehnt GT das Speichern ab. Prüfen Sie nach dem Speichern Börse und Konnektoren der neu angelegten Wertpapiere, besonders wenn ein Zielwertpapier an einer anderen Börse gehandelt wird als das Mutterwertpapier.

Pro Zielwertpapier erfasst der Administrator die folgenden Angaben:
- **Aus Anzahl** und **Wird Anzahl** geben das Verhältnis in der Stückelung des Ex-Tags an. Bei einer Abspaltung im Verhältnis 4 zu 1 erhält ein Depot für 100 Stück des Mutterwertpapiers 25 Stück des Zielwertpapiers.
- **Einstandsaufteilung** ist der veröffentlichte Anteil des Einstands, der auf das Zielwertpapier übergeht.
- **Quelle der Einstandsaufteilung** belegt, woher dieser Anteil stammt, beispielsweise das Formular 8937 der amerikanischen Steuerbehörde IRS oder eine Mitteilung des Unternehmens. Das Feld nimmt einen freien Text mit höchstens 255 Zeichen auf. GT rechnet nicht damit, doch lässt sich der Anteil damit später nachvollziehen.
- **Deutsche steuerliche Einordnung** und bei Bedarf eine abweichende **Einstandsaufteilung für die deutsche Steuer** bestimmen die Rechnung der Steuerhilfe Deutschland, siehe [Auswertungen](#auswertungen).

Unter der Tabelle zeigt GT, was **Beim Mutterwertpapier verbleibend** ist und was **Steuerlich verbleibend**. Die Einstandsaufteilungen aller Zielwertpapiere müssen zusammen unter 100 % bleiben, damit das Mutterwertpapier einen Einstand behält. Dasselbe gilt für die deutschen Anteile der Zielwertpapiere mit **Aufteilung des Einstands** oder **Ungeklärt**. Ein Zielwertpapier mit **Steuerpflichtige Ausschüttung** oder **Anschaffungskosten 0** verbraucht keinen steuerlichen Einstand des Mutterwertpapiers.

Fehlen veröffentlichte Anteile, schätzt **Aufteilungen aus Schlusskursen vorschlagen** alle auf einmal. GT sucht dafür ab dem Ex-Tag während zehn Tagen den ersten Tag, an dem das Mutterwertpapier und alle Zielwertpapiere einen Schlusskurs haben und die nötigen Wechselkurse vorliegen. Der Anteil eines Zielwertpapiers ist der Wert seiner Zuteilung geteilt durch den Wert des Mutterwertpapiers samt aller Zuteilungen an diesem Tag. Der Vorschlag ist nur für Zielwertpapiere möglich, die bereits gespeichert sind. Wie GT mit einem Split des Datenanbieters und mit der Kurshistorie des Mutterwertpapiers umgeht, beschreibt der Abschnitt [Split des Datenanbieters und Kurshistorie des Mutterwertpapiers](#HISTORYBASIS).

## Split des Datenanbieters und Kurshistorie des Mutterwertpapiers {#HISTORYBASIS}
Viele Datenanbieter, etwa Yahoo und EOD Historical Data, melden eine Abspaltung als Split des Mutterwertpapiers am Ex-Tag und rechnen dessen Kurse vor dem Ex-Tag um diesen Faktor herunter. Für General Electric meldet Yahoo am 04.01.2023 (GE HealthCare) einen Split von 1000 zu 1281 und am 02.04.2024 (GE Vernova) einen von 1000 zu 1253. Als Split gespeichert, würde dieser Faktor jede vor dem Ex-Tag gekaufte Aktie vermehren. Aus 300 Aktien würden 384.3, und der Wert der neuen Anteile wäre zusammen mit den Buchungen der Abspaltung doppelt gezählt.

Für ein Mutterwertpapier mit einer erfassten Abspaltung übernimmt GT deshalb den Split nicht, den der Konnektor genau am Ex-Tag liefert. Splits an anderen Tagen und von Hand erfasste Splits bleiben bestehen. Die Kurse vor dem Ex-Tag speichert GT so, wie an diesen Tagen gehandelt wurde: Hat die Kursquelle sie für die Abspaltung heruntergerechnet, rechnet GT sie beim Laden mit dem Kursfaktor wieder hinauf. Die Bereinigung um echte Splits bleibt dabei erhalten. Ohne erfasste Abspaltung bleibt der Split des Datenanbieters stehen, und GT behandelt das Ereignis näherungsweise wie einen Split. Das Löschen einer Abspaltung stellt diesen Zustand samt der gelieferten Kurshistorie wieder her.

### Kursbasis
Ob eine Kurshistorie für eine Abspaltung heruntergerechnet ist, hängt von der Kursquelle und vom einzelnen Ereignis ab, nicht davon, ob Kurse und Splits vom selben Konnektor stammen. So liefert onvista die Kurse von Pfizer für die Abspaltung von Viatris bereinigt, jene von Mercedes-Benz für Daimler Truck dagegen unbereinigt. Yahoo hat die Kurse von Mercedes-Benz bereinigt, ohne einen Split zu melden. EOD Historical Data bereinigt nur den Schlusskurs, Eröffnung, Hoch und Tief bleiben dort unverändert. GT hält deshalb pro Abspaltung eine **Kursbasis** fest: **Unbereinigt**, **Bereinigt** mit einem **Kursfaktor** oder **Ungeklärt**. Sie gilt für die Kursquelle des Mutterwertpapiers, für die sie bestimmt wurde.

GT bestimmt die Kursbasis jedes Mal, bevor es die Kurshistorie des Mutterwertpapiers vollständig neu lädt. Hat ein Administrator die Kursbasis gesetzt und wurde sie noch nicht angewendet, gilt seine Angabe. Sind die gespeicherten Kurse vor dem Ex-Tag sicher unbereinigt, vergleicht GT sie mit den neu gelieferten Kursen vor und nach dem Ex-Tag; das Verhältnis ergibt den Kursfaktor genau. Sicher unbereinigt sind die Kurse, wenn sie geladen wurden, bevor der Ex-Tag eintrat, oder wenn sie bereits unter einer bestimmten Kursbasis gespeichert wurden. Ist kein Vergleich möglich, bleibt eine bereits angewendete Angabe des Administrators bestehen. Andernfalls prüft GT den Kurssprung am Ex-Tag in den gelieferten Kursen. Er entscheidet nur, wenn er deutlich ist: Die verworfene Lesart müsste eine Marktbewegung von mindestens 10 % und dem Dreifachen der anderen bedeuten. Einen Kursfaktor übernimmt GT dabei nur, wenn der Split von derselben Kursquelle gemeldet wurde. In allen übrigen Fällen bleibt die Kursbasis **Ungeklärt**, und GT speichert die Kurse so, wie die Quelle sie liefert.

{{< mermaid >}}
graph TD
    A[Vollständiges Neuladen der Kurshistorie] --> B{Kursbasis vom Administrator<br/>gesetzt, noch nicht angewendet?}
    B -->|Ja| Z1[Angabe des Administrators]
    B -->|Nein| C{Gespeicherte Kurse vor dem<br/>Ex-Tag sicher unbereinigt?}
    C -->|Ja, Vergleich möglich| Z2[Kursfaktor aus dem Vergleich<br/>gespeicherter und gelieferter Kurse]
    C -->|Nein| D{Angewendete Angabe<br/>des Administrators?}
    D -->|Ja| Z1
    D -->|Nein| E{Deutlicher Kurssprung<br/>am Ex-Tag?}
    E -->|Kurse zeigen den Abschlag| Z3[Unbereinigt]
    E -->|Kurse heruntergerechnet,<br/>Split derselben Kursquelle| Z4[Bereinigt mit dem<br/>Faktor des Splits]
    E -->|nicht eindeutig| Z5[Ungeklärt:<br/>Kurse wie geliefert]
{{< /mermaid >}}

Meldet eine Kursquelle den Split, bevor sie ihre Kurshistorie bereinigt hat, sind die gelieferten Kurse noch unbereinigt. GT erkennt das und rechnet nichts hinauf. Beim nächsten vollständigen Neuladen findet der Vergleich mit den gespeicherten Kursen den Faktor der inzwischen bereinigten Reihe.

### Ablauf nach dem Erfassen
Nach dem Erfassen oder Löschen einer Abspaltung und nach jeder Änderung der Kursbasis stellt GT die [Hintergrundaufgabe 81]({{% relref "/admindata/taskdatachangemonitor/taskdescription/splitdividend/#JOB81" %}}) in die Warteschlange. Sie liest die Splits, bestimmt die Kursbasis, lädt die Kurshistorie des Mutterwertpapiers neu und baut danach dessen Bestände auf. Solange sie wartet oder läuft, lehnt GT Vorschau und Anwenden mit einem Hinweis ab. Versuchen Sie es nach einigen Minuten erneut.

Die Buchungen einer Abspaltung verwenden Schlusskurse ab ihrem Ex-Tag. Diese können für eine spätere Abspaltung desselben Mutterwertpapiers oder eines Zielwertpapiers heruntergerechnet sein. Deshalb lehnt GT Vorschau, Anwenden und den Vorschlag der Aufteilungen ab, solange eine solche spätere Abspaltung die Kursbasis **Ungeklärt** hat. Eine ungeklärte Kursbasis der Abspaltung selbst sperrt nichts. Sie kann aber die Kurse des Mutterwertpapiers vor dem Ex-Tag zu tief belassen, und der Ertrag je Wertpapier zeigt dann über den Ex-Tag einen Gewinn in der Grössenordnung des Werts der neuen Anteile.

### Kursbasis prüfen und setzen
Die Spalte **Kursbasis** in der Tabelle der Wertpapieraktionen zeigt dem Administrator, wo eine Klärung nötig ist. Im Dialog **Abspaltung bearbeiten** zeigt die Schaltfläche **Splits des Anbieters und Kursbasis** die Splits, die der Split-Konnektor innerhalb von zehn Tagen um den Ex-Tag meldet, den **Splitfaktor des Anbieters** mit seinem **Anteil der Abspaltung am Faktor des Anbieters**, die aktuelle Kursbasis mit ihrer **Kursquelle der Entscheidung** sowie den **Kurssprung der gespeicherten Historie** und den **Kurssprung der gelieferten Historie**. Ein Kurssprung erscheint mit der Marktbewegung, die er bedeutet, falls die Kurse bereinigt beziehungsweise unbereinigt sind. Wurde die Einstandsaufteilung zuvor aus Schlusskursen vorgeschlagen, erscheint zusätzlich der **Aus den Schlusskursen abgeleitete Faktor**. Dieselbe Schaltfläche steht schon beim Erfassen zur Verfügung, sobald Mutterwertpapier und Ex-Tag gewählt sind.

Unter **Kursbasis** wählt der Administrator **Automatisch**, **Unbereinigt** oder **Bereinigt** mit dem **Kursfaktor**, durch den die Kursquelle die Kurse vor dem Ex-Tag geteilt hat. Der Faktor des Splits eines anderen Konnektors kann vom Faktor der Kursquelle abweichen. Das Speichern lädt die Kurshistorie des Mutterwertpapiers neu, und die Notiz der Abspaltung hält die Änderung fest. Eine gesetzte Kursbasis gilt nur für die Kursquelle, für die sie gesetzt wurde. Wechselt die Kursquelle des Mutterwertpapiers, entscheidet GT wieder selbst. **Automatisch** gibt die Entscheidung an GT zurück.

### Beispiel General Electric
General Electric bezieht Kurse und Splits von Yahoo. Die folgende Tabelle zeigt die Schlusskurse, wie Yahoo sie heute liefert, und wie GT sie mit den Kursfaktoren 1.281 und 1.253 speichert:

| Datum | Schlusskurs von Yahoo | Kursfaktor | Gespeicherter Schlusskurs |
|-------|----------------------:|------------|--------------------------:|
| 03.01.2023 | 52.94 | 1.281 × 1.253 | 84.98 |
| 04.01.2023 | 56.03 | 1.253 | 70.20 |
| 01.04.2024 | 139.95 | 1.253 | 175.36 |
| 02.04.2024 | 136.47 | 1 | 136.47 |

Wurde die Kurshistorie vor den beiden Ex-Tagen geladen, ergibt der Vergleich der gespeicherten mit den gelieferten Kursen die beiden Faktoren genau. Wurde sie erst danach geladen, entscheidet der Kurssprung. Ein Depot mit 300 Aktien, die am 01.12.2022 gekauft wurden, erhält 100 Aktien von GE HealthCare und 75 Aktien von GE Vernova und behält seine 300 Aktien von General Electric.

### Echter Split am Ex-Tag
Fällt ein echter Split auf den Ex-Tag, liefert der Anbieter beide Ereignisse als eine einzige Zahl. Erfassen Sie den echten Split dann von Hand beim Mutterwertpapier. GT teilt den Faktor des Anbieters durch diesen Split und verwendet nur den Rest als Kursfaktor der Abspaltung. Bei einem Split von 1 zu 2 hat ein Depot mit 100 Aktien damit Anspruch auf die neuen Anteile für 200 Aktien. Der Dialog zeigt den Splitfaktor des Anbieters neben dem aus den Schlusskursen abgeleiteten Faktor, sodass eine solche kombinierte Zahl auffällt. Erfassen Sie für die Abspaltung selbst keinen Split von Hand, denn einen von Hand erfassten Split verwirft GT nie.

## Vorschau prüfen und anwenden
Eine Abspaltung wirkt erst auf Ihre Bestände, wenn Sie sie für Ihren Mandanten anwenden. Das kann jeder Benutzer für seinen eigenen Mandanten, Administratorrechte braucht es dafür nicht. Klicken Sie in der Tabelle der Wertpapieraktionen mit der rechten Maustaste auf die Zeile der Abspaltung und wählen Sie **Abspaltung anwenden...**. Ist die Abspaltung in Ihrem Mandanten bereits angewendet, bietet das Menü stattdessen **Abspaltung rückgängig machen** und **Einbehaltene Steuer der Abspaltung...** an.

Beim Öffnen lädt der Dialog die Vorschau selbst, Sie müssen nichts auslösen. Er zeigt von oben nach unten:

- **Aktionsdatum** und **Schlusskurs Mutterwertpapier**: der Ex-Tag und der Schlusskurs des Mutterwertpapiers an diesem Tag.
- Die Tabelle der Zielwertpapiere mit Verhältnis, Schlusskurs, Kursdatum, Wechselkurs zur Währung des Mutterwertpapiers, Einstandsaufteilung und deutscher Einordnung.
- Eine Zeile pro Depot, das am Ex-Tag das Mutterwertpapier hält, mit **Depot**, **Stückzahl Mutterwertpapier**, **Währung Konto**, dem Wechselkurs **Mutter → Kontowährung** und den Beträgen von **Abspaltung: Verkauf des Mutterwertpapiers** und **Abspaltung: Rückkauf des Mutterwertpapiers**. Die Spalte **Vorhandene Buchungen** listet eigene Buchungen des Mutterwertpapiers um den Ex-Tag auf, etwa einen von Hand erfassten Verkauf mit Rückkauf. Hat GT Ihre eigenen Buchungen der Abspaltung vollständig erkannt, stehen sie dort zuoberst unter **Buchungen, die verbunden werden**. In der Spalte **Entscheidung** wählen Sie **Buchen**, **Eigene Buchungen verbinden** oder **Überspringen**.
- Aufgeklappt zeigt die Depotzeile pro Zielwertpapier die Stückzahl, den Bruchteil, den Wechselkurs, den Betrag und unter **Eigene Buchung**, ob GT in der Nähe des Ex-Tags eine eigene Buchung dieses Zielwertpapiers gefunden hat (**Erfasst**) oder nicht (**Fehlt**). In derselben Zeile tragen Sie eine einbehaltene Steuer ein, siehe unten.
- Unten der Knopf **Abspaltung anwenden**.

Hält kein Depot Ihres Mandanten am Ex-Tag das Mutterwertpapier, meldet der Dialog «Keine Bestände des betroffenen Wertpapiers gefunden». Prüfen Sie dann, ob der Kauf vor dem Ex-Tag erfasst ist. Fehlt der Schlusskurs des Mutterwertpapiers am Ex-Tag, meldet er «Kein Schlusskurs für das Aktionsdatum gefunden».

Treffen Sie pro Depot eine Entscheidung. Sie gilt für alle Zielwertpapiere des Depots gemeinsam, denn ein teilweises Buchen würde den Einstand des Mutterwertpapiers verfälschen.

| Entscheidung | Wann GT sie vorschlägt | Wirkung |
|---|---|---|
| **Buchen** | Es gibt keine eigenen Buchungen. | GT erzeugt die Buchungen der Abspaltung und teilt den Einstand auf. |
| **Eigene Buchungen verbinden** | Für jedes Zielwertpapier ist genau ein passender Kauf erfasst. | GT ordnet Ihre Buchungen der Abspaltung zu. Stückzahlen, Beträge und Notizen bleiben unverändert. |
| **Überspringen** | Nur ein Teil ist erfasst, mehrere Käufe passen, oder die Stückzahl stimmt nur ungefähr. | GT bucht nichts und lässt Ihre Buchungen, wie sie sind. |

Wählen Sie trotz eigener Buchungen **Buchen**, verlangt GT eine Bestätigung, denn sonst zählt die Abspaltung doppelt. Löschen Sie Ihre eigenen Buchungen deshalb vorher. **Überspringen** ist ebenfalls ein Entscheid: Die Abspaltung gilt danach als angewendet. Wollen Sie noch nicht entscheiden, schliessen Sie den Dialog.

### Eigene Buchungen verbinden {#LINKOWNBOOKINGS}
Haben Sie die Abspaltung schon selbst erfasst, müssen Sie nichts löschen. GT erkennt pro Zielwertpapier einen Kauf, der am Ex-Tag oder in den zehn Tagen danach liegt und dessen Stückzahl dem Anspruch entspricht. Hat Ihre Bank einen Bruchteil nicht eingebucht, zählt auch der ganzzahlige Teil: Bei einem Anspruch von 10.25 Stück gelten Käufe von 10.25 und von 10 Stück. Haben Sie zusätzlich am selben Tag den ganzen Bestand des Mutterwertpapiers verkauft und zurückgekauft, gehören diese beiden Buchungen ebenfalls dazu.

{{% callout style="warning" title="Der Einstand wird nicht aufgeteilt" %}}
Verbundene Buchungen bleiben gewöhnliche Käufe und Verkäufe. Der Einstand des Mutterwertpapiers geht nicht anteilig auf die Zielwertpapiere über, und die [Steuerhilfe Deutschland]({{% ref "/reportportfolio/germantax" %}}) rechnet mit den Beträgen, die Sie erfasst haben. Wünschen Sie die Aufteilung, löschen Sie Ihre eigenen Buchungen und wählen **Buchen**.
{{% /callout %}}

Mit **Abspaltung anwenden** führt GT Ihre Entscheidungen aus und meldet, wie viele Depots gebucht und wie viele übersprungen wurden. GT erzeugt für jedes gebuchte Depot in einem Schritt einen Verkauf und Rückkauf des Mutterwertpapiers sowie einen Kauf je Zielwertpapier. Ein Zielwertpapier in einer anderen Währung rechnet GT mit dem Wechselkurs in die Kontowährung um. Der Saldo des Geldkontos ändert sich dadurch insgesamt nicht, ausser um eine einbehaltene Steuer. Erfassen Sie den Verkauf allfälliger Bruchteile separat, sobald er auf der Abrechnung erscheint. Haben sich Bestände oder Kurse seit dem Öffnen der Vorschau geändert, etwa durch das tägliche Kursupdate, bucht GT nichts und lädt die Vorschau selbst neu. Ihre Entscheidungen und erfassten Steuern bleiben stehen. Prüfen Sie die Vorschau und wählen Sie erneut **Abspaltung anwenden**.

### Einbehaltene Steuer
Behält die Bank auf ein Zielwertpapier mit der Einordnung **Steuerpflichtige Ausschüttung** Steuern ein, tragen Sie den Betrag in der aufgeklappten Zeile unter **Steuer (jede Art)** ein, in der Währung des Geldkontos. GT erfasst ihn beim Kauf dieses Zielwertpapiers und belastet das Geldkonto damit. Wie die Quellensteuer einer Dividende mindert er den Ertrag der Position und gehört nicht zum Einstand. Nachträglich ändern Sie den Betrag bei der angewendeten Abspaltung mit **Einbehaltene Steuer der Abspaltung**, beispielsweise auf 0 nach einer Erstattung.

## Einstand und Korrektur
GT teilt den Einstand nach den erfassten Anteilen auf. Alle Zielwertpapiere erhalten ihren Anteil vom selben Einstand des Mutterwertpapiers unmittelbar vor dem Ex-Tag, die Reihenfolge der Zeilen spielt keine Rolle. Bei FIFO oder LIFO übernimmt jedes abgespaltene Los das ursprüngliche Kaufdatum. Bei Durchschnittseinstand wird der auf das betroffene Depot entfallende Anteil am Einstand der ausgewählten Bestände aufgeteilt. Die Abspaltung selbst erzeugt keinen realisierten Gewinn.

Ein Administrator kann eine Abspaltung mit **Abspaltung bearbeiten** korrigieren. Solange sie bei keinem Mandanten angewendet ist, darf er Zielwertpapiere hinzufügen oder entfernen und Verhältnisse ändern. Danach lassen sich nur noch Einstandsaufteilung, Quelle, deutsche Einordnung, deutsche Einstandsaufteilung, Notiz und Kursbasis ändern. Mutterwertpapier und Ex-Tag bleiben immer gleich. Für eine Änderung muss die Abspaltung gelöscht und neu erfasst werden, was nur geht, wenn sie bei keinem Mandanten angewendet ist. Eine überall rückgängig gemachte Abspaltung lässt sich löschen. Die Notiz der Abspaltung hält jede Änderung mit der ISIN des betroffenen Zielwertpapiers fest. Die gespeicherten Buchungen behalten ihre Kurse. Spätere Auswertungen verwenden den geänderten Einstand, auch für Verkäufe aus früheren Jahren.

## Rückgängig machen
Mit **Abspaltung rückgängig machen** entfernt GT alle zugehörigen Systembuchungen des Depots, auch die Käufe aller Zielwertpapiere samt erfasster Steuer. Eigene Buchungen, die Sie verbunden haben, bleiben bestehen und verlieren nur die Verbindung. Sie lassen sich danach erneut verbinden. Eine spätere Buchung eines Zielwertpapiers im selben Depot, auch der Verkauf von Bruchteilen, und eine weitere angewendete Wertpapieraktion für ein Zielwertpapier verhindern das. Die Meldung nennt Datum und Wertpapier, die Sie zuerst rückgängig machen müssen. Korrigieren Sie danach bei Bedarf Ihre ursprünglichen Buchungen und wenden Sie die Abspaltung erneut an.

## Auswertungen
Im [Positionschart]({{% ref "/watchlistinstrument/positionchart" %}}) bleibt die Stückzahl des Mutterwertpapiers über den Ex-Tag gleich. Das investierte Kapital geht zum historischen Einstand auf die Zielwertpapiere über, jedes erhält den Teil, der seinem Anteil entspricht. Das gilt auch in der Hauptwährung und erzeugt keinen realisierten Erfolg. Bei einem Zielwertpapier zählt dieser Einstand als Kauf. Der Marktwert der neuen Anteile verlässt das Mutterwertpapier als ein einziger Abfluss, ebenso im [Ertrag je Wertpapier]({{% ref "/reportportfolio/securityperiodperformance" %}}). Der Kursrückgang des Mutterwertpapiers am Ex-Tag erscheint deshalb nicht als Verlust.

Die [Steuerhilfe Deutschland]({{% ref "/reportportfolio/germantax" %}}) folgt der **Deutschen steuerlichen Einordnung**, die der Administrator für jedes Zielwertpapier erfasst. Bei **Aufteilung des Einstands** geht der Anteil des Euro-Einstands jedes Kaufs auf das Zielwertpapier über, das Kaufdatum bleibt. Ein Bestand aus der Zeit vor 2009 bleibt damit auch beim Zielwertpapier Altbestand. Weicht der für die deutsche Steuer massgebliche Anteil vom veröffentlichten Anteil ab, erfasst der Administrator ihn unter **Einstandsaufteilung für die deutsche Steuer**. Bei **Steuerpflichtige Ausschüttung** zählt der Marktwert der neuen Anteile als Dividende, eine erfasste einbehaltene Steuer erscheint als deren Steuer, und das Zielwertpapier gilt als am Ex-Tag gekauft. Bei **Anschaffungskosten 0** behält das Mutterwertpapier seinen ganzen steuerlichen Einstand, die neuen Aktien gelten als am Ex-Tag zu 0 EUR gekauft, und ihr Verkauf ist voll steuerpflichtig. So buchen manche deutsche Banken eine ausländische Abspaltung ein. Die Steuerhilfe weist mit einem Hinweis darauf hin, die wirtschaftliche Einstandsaufteilung bleibt davon unberührt. Ist auf einem Zielwertpapier Steuer erfasst, das nicht als Ausschüttung besteuert wird, etwa nach einer Änderung der Einordnung, weist die Steuerhilfe ebenfalls darauf hin. Solange die Einordnung **Ungeklärt** ist, rechnet die Steuerhilfe wie bei einer Aufteilung des Einstands, weist aber spätere Verkäufe beider Wertpapiere ohne Betrag aus. Gleichen Sie die Einordnung mit der Abrechnung Ihrer Bank ab.

Eine Simulation übernimmt die Abspaltung mit dem Portfolio. Der Einstand aller beteiligten Wertpapiere ist in der Simulation derselbe wie im Mandanten, aus dem sie erstellt wurde. Rückgängig machen lässt sich die übernommene Abspaltung in der Simulation nicht.

## Beispiel Vivendi
Am 16.12.2024 spaltete Vivendi drei Gesellschaften gleichzeitig ab. Für jede Vivendi-Aktie erhielten die Aktionäre eine Aktie von Canal+, eine von Havas und eine von Louis Hachette Group und behielten ihre Vivendi-Aktie. Canal+ wird an der London Stock Exchange in Pfund gehandelt, Havas an der Euronext Amsterdam und Louis Hachette Group an der Euronext Growth Paris in Euro. Vivendi bezeichnet Canal+ und Louis Hachette Group als Teilabspaltungen und Havas als Sachausschüttung.

Der Administrator erfasst eine einzige Abspaltung mit dem Mutterwertpapier Vivendi, dem Ex-Tag 16.12.2024 und drei Zeilen in der Tabelle **Zielwertpapiere**. Als Einstand der neuen Aktien hat Vivendi deren Eröffnungskurse am 16.12.2024 mitgeteilt, für Canal+ umgerechnet zum Wechselkurs der Europäischen Zentralbank vom 13.12.2024. Zusammen mit der Eröffnung von Vivendi selbst zu 2.40 EUR ergeben sie die Einstandsaufteilungen:

| Zielwertpapier | Aus Anzahl | Wird Anzahl | Eröffnungskurs | Einstandsaufteilung | Deutsche steuerliche Einordnung |
|----------------|-----------:|------------:|---------------:|--------------------:|---------------------------------|
| Canal+ | 1 | 1 | 2.90 GBP = 3.49 EUR | 39.26 % | Aufteilung des Einstands |
| Havas | 1 | 1 | 1.80 EUR | 20.25 % | Steuerpflichtige Ausschüttung |
| Louis Hachette Group | 1 | 1 | 1.20 EUR | 13.50 % | Aufteilung des Einstands |

Der Anteil von Canal+ beträgt 3.49 / (2.40 + 3.49 + 1.80 + 1.20) = 39.26 %. Unter der Tabelle zeigt GT **Beim Mutterwertpapier verbleibend** 26.99 %. Weil Havas als Ausschüttung keinen steuerlichen Einstand verbraucht, ist **Steuerlich verbleibend** 47.24 %. Als **Quelle der Einstandsaufteilung** eignet sich ein Hinweis auf die Mitteilung von Vivendi vom 16.12.2024 mit den Eröffnungskursen. Die deutsche Einordnung folgt der Unterscheidung von Vivendi. Deutsche Banken haben die Zuteilungen nicht einheitlich behandelt, gleichen Sie die Einordnung deshalb mit Ihrer Abrechnung ab.

{{% callout info %}}
Havas hat seine Aktien im November 2025 im Verhältnis 10 zu 1 zusammengelegt und dabei die ISIN gewechselt. Die bisherige ISIN NL0015002AH0 wurde letztmals am 17.11.2025 gehandelt, ab dem 18.11.2025 notiert Havas an der Euronext Amsterdam unter NL0015002K83. Die Datenanbieter finden Havas nur noch unter der neuen ISIN, die Suche mit NL0015002AH0 ergibt deshalb keine Kotierung. Erfassen Sie Havas vorher als Wertpapier mit der ISIN NL0015002K83, aktiv ab dem 16.12.2024, und übernehmen Sie es mit **Zielwertpapier aus den Instrumenten hinzufügen**. Die Zusammenlegung übernimmt GT als Split vom Split-Konnektor, aus 350 Havas-Aktien werden ab dem 18.11.2025 rechnerisch 35.
{{% /callout %}}

Yahoo liefert die Kurse von Vivendi vor dem Ex-Tag heruntergerechnet, ohne einen Split zu melden, für den 13.12.2024 beispielsweise einen Schlusskurs von 1.82 EUR. Wurde die Kurshistorie erst nach dem Ex-Tag geladen, bleibt die Kursbasis deshalb **Ungeklärt**. Der Administrator setzt dann **Bereinigt** mit dem Kursfaktor, den er erhält, wenn er den an der Börse gehandelten Schlusskurs vom 13.12.2024 durch den Schlusskurs von Yahoo teilt, siehe Abschnitt **Kursbasis prüfen und setzen**.

Ein Depot mit 350 Vivendi-Aktien, die vor dem Ex-Tag gekauft wurden, erhält je 350 Aktien von Canal+, Havas und Louis Hachette Group und behält seine 350 Vivendi-Aktien. GT bucht fünf Transaktionen: Verkauf und Rückkauf von Vivendi und je einen Kauf der drei Zielwertpapiere, den Kauf von Canal+ umgerechnet von Pfund in die Kontowährung. Hat die Bank auf die Havas-Aktien Steuern einbehalten, tragen Sie den Betrag in der aufgeklappten Zeile bei Havas ein. Danach trägt Vivendi noch 26.99 % des bisherigen Einstands, Canal+ 39.26 %, Havas 20.25 % und Louis Hachette Group 13.50 %, alle mit dem ursprünglichen Kaufdatum. In der Steuerhilfe Deutschland übernehmen Canal+ und Louis Hachette Group 39.26 % und 13.50 % des Euro-Einstands mit dem Kaufdatum, Vivendi behält 47.24 %, und Havas zählt mit seinem Marktwert am Ex-Tag als Dividende.

## Warum diese Buchungen?
Eine Abspaltung verschiebt Einstand vom Mutterwertpapier auf die Zielwertpapiere, ohne dass Geld fliesst. GT kennt dafür keinen eigenen Transaktionstyp. Ein solcher Typ müsste von jedem Teil der Anwendung verstanden werden: von der Prüfung der Stückzahlen, den Beständen und Kontoständen, dem Import und Export von Transaktionen, der Transaktionsliste und allen Auswertungen. Stattdessen bucht GT pro Depot gewöhnliche Transaktionen, einen Verkauf und einen Rückkauf des Mutterwertpapiers und einen Kauf je Zielwertpapier, die zusammen den Kontostand nicht verändern. Alles, was mit Käufen und Verkäufen rechnet, bleibt damit ohne Anpassung richtig.

Die Buchungen sind zu Marktwerten des Ex-Tags bewertet. Der Verkauf des Mutterwertpapiers erfolgt zum Kurs vor der Abspaltung, also zum Schlusskurs des Ex-Tags plus dem Wert der neuen Anteile aller Zielwertpapiere, der Rückkauf zum Schlusskurs des Ex-Tags. So verlässt genau der Marktwert der neuen Anteile das Mutterwertpapier und kommt bei den Zielwertpapieren an. Den Einstand teilen die Berechnungen erst bei jeder Auswertung nach den erfassten Anteilen auf. Sie erkennen die Buchungen an ihrer Rolle und behandeln sie nicht als Verkauf und Käufe. Deshalb muss nichts umgebucht werden, wenn ein Administrator den Anteil korrigiert oder Sie die Methode für den Einstand wechseln.

Ein Beispiel mit einem Zielwertpapier: Ein Depot hält 100 Aktien des Mutterwertpapiers mit einem Einstand von 5800. Das Verhältnis ist 4 zu 1, die Einstandsaufteilung 20 %, und die Schlusskurse am Ex-Tag betragen 64 für das Mutterwertpapier und 48 für das abgespaltene Wertpapier. Der Verkaufskurs von 76 ist der Schlusskurs von 64 plus ein Viertel von 48. Die drei Buchungen heben sich auf dem Geldkonto auf, während 20 % des Einstands zum abgespaltenen Wertpapier wandern:

{{< mermaid >}}
graph LR
    M1["Mutter vor dem Ex-Tag<br/>100 Stück, Einstand 5800"] -->|"Verkauf 100 × 76 = +7600"| K["Geldkonto<br/>Saldo unverändert"]
    K -->|"Rückkauf 100 × 64 = −6400"| M2["Mutter nach dem Ex-Tag<br/>100 Stück, Einstand 4640"]
    K -->|"Kauf 25 × 48 = −1200"| T["Abgespaltenes Wertpapier<br/>25 Stück, Einstand 1160"]
    M1 -.->|"20 % des Einstands, Kaufdaten bleiben"| T
{{< /mermaid >}}

Der Preis für diesen Weg: Die Buchungen erscheinen in der Transaktionsliste. Sie lassen sich nicht einzeln ändern oder löschen, sondern nur gemeinsam mit **Abspaltung rückgängig machen** entfernen. Ebenso lehnt GT eine Änderung an einer früheren Buchung des Mutterwertpapiers ab, wenn sie die Stückzahl am Ex-Tag verändern würde. Machen Sie in diesem Fall die Abspaltung rückgängig, korrigieren Sie die Buchung und wenden Sie die Abspaltung erneut an.

## Einschränkungen
- Eine Abspaltung hat höchstens zehn Zielwertpapiere. Pro Mutterwertpapier und Ex-Tag ist nur eine Abspaltung möglich.
- Die Entscheidung gilt für alle Zielwertpapiere eines Depots gemeinsam. Ein einzelnes Zielwertpapier lässt sich weder buchen noch verbinden.
- Aufteilungen aus Schlusskursen lassen sich nur für gespeicherte Zielwertpapiere vorschlagen.
- Die Vorschau zeigt nicht, wie sich der Einstand des Mutterwertpapiers im Depot ändert. Die Wirkung sehen Sie nach dem Buchen in den Auswertungen.
- Eine einbehaltene Steuer ist nur bei einem Zielwertpapier mit der Einordnung **Steuerpflichtige Ausschüttung** möglich und höchstens so hoch wie der Betrag seines Kaufs.
- Eine Aufspaltung, bei der das Mutterunternehmen in mehrere Nachfolger aufgeht, und ein Umtausch von Anteilen des Mutterwertpapiers gegen neue Anteile sind keine Abspaltung im Sinne dieser Aktion.
- Ein Depot mit einem Leerverkauf des Mutterwertpapiers erhält keine neuen Anteile.
- Hat ein Zielwertpapier am Ex-Tag noch keinen Schlusskurs, verwendet GT den ersten Schlusskurs der folgenden zehn Tage. An den Tagen ohne Kurs fehlt sein Wert in den Tageswerten des Portfolios.
- Solange die Kursbasis einer Abspaltung **Ungeklärt** ist, speichert GT die Kurse des Mutterwertpapiers vor dem Ex-Tag so, wie die Kursquelle sie liefert. Eine Abspaltung, deren neue Anteile weniger als etwa 10 % des Werts des Mutterwertpapiers ausmachen, entscheidet GT nur über den Vergleich mit gespeicherten Kursen oder über die Angabe des Administrators.
- Den Split eines Datenanbieters, der nicht genau auf den Ex-Tag fällt, übernimmt GT als Split. Der Dialog **Abspaltung bearbeiten** listet die Splits um den Ex-Tag auf.
- Ein echter Split am Ex-Tag muss von Hand erfasst werden. Fehlt er, fehlt er auch in der berechtigten Stückzahl.
- Kurse aus dem Archiv, die nach einem Wechsel der Kursquelle ergänzt werden, behalten die Kursbasis, unter der sie archiviert wurden.
- Kurse, die ein anderer GTNet-Teilnehmer für ein Mutterwertpapier vor dem letzten Ex-Tag liefert, übernimmt GT nicht, weil deren Kursbasis unbekannt ist. Diese Tage füllt nur der Konnektor.
- Das Handelsvolumen vor dem Ex-Tag bleibt so, wie die Kursquelle es liefert. Bei EOD Historical Data und Alpha Vantage bleibt im Schlusskurs die Bereinigung um Dividenden enthalten, GT entfernt nur den Kursfaktor der Abspaltung.
- Eine Korrektur der Einstandsaufteilung wirkt rückwirkend, auch auf realisierte Gewinne und die Steuerhilfe früherer Jahre.
- Den Barausgleich für Bruchteile erfassen Sie selbst als Verkauf.
