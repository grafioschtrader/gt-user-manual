---
title: "ISIN-Änderung"
date: 2026-12-28T12:00:00+01:00
lastmod: 2026-12-24T12:00:00+01:00
draft: false
weight: 5
archetype: "default"
---
Wenn ein Wertpapier eine neue ISIN erhält — etwa durch eine Unternehmensfusion, Umstrukturierung oder regulatorische Änderung — müssen alle Bestände vom alten auf das neue Wertpapier übertragen werden. GT unterstützt diesen Vorgang als systemweite Aktion: Ein Administrator erstellt die ISIN-Änderung einmalig, und jeder betroffene Mandant kann sie auf seine eigenen Bestände anwenden.

## Ablauf im Überblick
Das folgende Diagramm zeigt den typischen Ablauf einer ISIN-Änderung — von der Entdeckung durch den Benutzer bis zur Anwendung auf die eigenen Bestände:

{{< mermaid >}}
sequenceDiagram
    participant B as Benutzer
    participant S as System (GT)
    participant A as Administrator

    B->>S: Entdeckt ISIN-Änderung<br/>(z.B. über Watchlist)
    B->>A: Meldet ISIN-Änderung<br/>per interner Mail
    A->>S: Erstellt ISIN-Änderung<br/>(Wertpapieraktion)
    S->>S: Referenziert bestehendes oder erstellt<br/>neues Wertpapier, zählt betroffene Mandanten
    S->>S: Sucht ein neues Wertpapier bei den Datenanbietern,<br/>wählt die Konnektoren und lädt die Kursdaten
    S->>B: Benachrichtigung<br/>per interner Mail
    B->>S: ISIN-Änderung anwenden
    S-->>B: Vorschau pro Depot: Stückzahlen, Betrag<br/>und vorhandene Buchungen
    B->>S: Bestätigt die Vorschau
    S->>S: Ordnet Transaktionen ab Aktionsdatum<br/>dem neuen Wertpapier zu
    S->>S: Erzeugt Verkauf (alte ISIN)<br/>und Kauf (neue ISIN)
    S-->>B: Status: Angewendet
{{< /mermaid >}}

## Administrator-Ablauf
Der Administrator erstellt eine ISIN-Änderung in der [Wertpapieraktion]({{% ref "/basedata/securityaction" %}}) über **Rechtsklick** in die Tabelle → **ISIN-Änderung erstellen**. Hat eine andere GTNet-Instanz die ISIN-Änderung bereits erfasst, kann er sie auch im Reiter [Instrumentdefekte]({{% relref "/watchlistinstrument/instrumentdefects#wertpapieraktion-oder-früheres-ende" %}}) mit **Wertpapieraktion übernehmen** öffnen; der Dialog ist dann bereits ausgefüllt. Meldet ein Datenanbieter oder das GTNet eine fehlende ISIN-Änderung von sich aus, steht sie in der Arbeitsliste [Offene Hinweise]({{% relref "/basedata/securityaction/hints" %}}).

### Dialogfelder
| Feld | Pflicht | Beschreibung |
|------|---------|--------------|
| **Altes Wertpapier** | Ja | Das bestehende Wertpapier, dessen ISIN sich ändert. Wird über die Suchschaltfläche ausgewählt. Führen mehrere Wertpapiere dieselbe ISIN in verschiedenen Währungen, gilt die ISIN-Änderung nur für das ausgewählte. |
| **Neue ISIN** | Ja | Die neue ISIN, die das Wertpapier erhält. Existiert bereits ein Wertpapier mit dieser ISIN in der Währung des alten Wertpapiers, wird es referenziert; andernfalls erstellt GT automatisch ein neues Wertpapier. |
| **Aktionsdatum** | Ja | Datum, an dem die Änderung wirksam wird. Der Schlusskurs dieses Datums wird für die erzeugten Transaktionen herangezogen, siehe [Kurs für das Paar](#kurs-für-das-paar). |
| **Aus Anzahl** | Nein | Anzahl alter Anteile. Standardwert 1. Bei einer reinen ISIN-Änderung ohne Aktiensplit bleibt dieser Wert auf 1. |
| **Wird Anzahl** | Nein | Anzahl neuer Anteile, die daraus entstehen. Standardwert 1. Werden aus einem alten zehn neue Anteile, wird hier 10 eingetragen. Werden bei einem Reverse Split fünf alte zu einem neuen Anteil, steht 5 in **Aus Anzahl** und 1 in **Wird Anzahl**. |
| **Preis Barausgleich** | Nein | Nur ausfüllen, wenn der Fonds oder Emittent die Bruchteile des neuen Wertpapiers bar auszahlt, etwa bei einer Fondsfusion. Einzutragen ist der Preis je Anteil des neuen Wertpapiers in dessen Währung. Leer lassen, wenn Bruchteile eingebucht werden. Siehe [Fondsfusion mit Barausgleich](#fondsfusion-mit-barausgleich). |
| **Kommentar** | Nein | Optionale Notiz zur ISIN-Änderung. |

Nach dem Speichern referenziert GT das bestehende Wertpapier oder erstellt ein neues mit der angegebenen ISIN, zählt die betroffenen Mandanten und sendet ihnen eine interne Mailbenachrichtigung über die verfügbare ISIN-Änderung. Muss GT ein neues Wertpapier erstellen, sucht es dieses zuerst bei den Datenanbietern; das Speichern kann deshalb bis zu einer Minute dauern.

Hält am Aktionsdatum kein Depot eines Mandanten mehr Stücke des alten Wertpapiers, setzt GT dessen **Aktiv bis Datum** auf das Aktionsdatum. Das gilt auch, wenn das Wertpapier früher gehandelt und vor dem Aktionsdatum vollständig verkauft wurde. Niemand muss die ISIN-Änderung dann anwenden, und das alte Wertpapier wird nicht mehr unter einer ISIN abgefragt, welche die Datenanbieter nicht mehr kennen. Ein früheres **Aktiv bis Datum** bleibt erhalten. Hält ein Depot am Aktionsdatum noch Stücke, bleibt das alte Wertpapier aktiv, denn die Mandanten übertragen ihre Bestände erst beim Anwenden. Wird die ISIN-Änderung gelöscht, stellt GT das frühere **Aktiv bis Datum** nicht wieder her. Der Nachfolger übernimmt ein Enddatum des alten Wertpapiers nur, wenn es in der Zukunft liegt oder die Fälligkeit einer Anleihe ist. Sonst bleibt sein Ende offen.

Eine ISIN-Änderung behält die Handelswährung bei. Wird der Nachfolger in einer anderen Währung gehandelt, lehnt GT die Erfassung ab; erfassen Sie dann eine [Fusion]({{% relref "/basedata/securityaction/merger" %}}). Das gilt auch, wenn nur die [Handelswährung bei gleicher ISIN]({{% relref "/basedata/securityaction/merger" %}}#currencychange) wechselt. Ein Wertpapier hat zudem nur einen Nachfolger: Ist für das alte Wertpapier bereits eine ISIN-Änderung oder eine Fusion erfasst, nimmt GT keine zweite an. Ändert später auch die neue ISIN, erfassen Sie die nächste ISIN-Änderung für das neue Wertpapier, siehe [Mehrere ISIN-Änderungen nacheinander](#mehrere-isin-änderungen-nacheinander).

Ist für das alte Wertpapier bereits eine [Abspaltung]({{% relref "/basedata/securityaction/spinoff" %}}) mit einem späteren Ex-Tag erfasst, lehnt GT die ISIN-Änderung ab, denn diese Abspaltung gehört zur neuen ISIN. Löschen Sie die Abspaltung, erfassen Sie die ISIN-Änderung und danach die Abspaltung am neuen Wertpapier. Haben Mandanten die Abspaltung bereits angewendet, müssen sie diese zuerst rückgängig machen.

### Wie GT das neue Wertpapier erstellt
Existiert noch kein Wertpapier mit der neuen ISIN, führt GT dieselbe [Suche bei den Datenanbietern]({{% relref "/watchlistinstrument/instrument/securityderived/security/securitylookup" %}}) aus, die im Bearbeitungsdialog eines Wertpapiers über **Anbieter-Suche** erreichbar ist. Gesucht wird die neue ISIN am Handelsplatz, in der Währung und mit der Anlageklasse des alten Wertpapiers; dessen Ticker dient als zusätzlicher Suchbegriff. Ein Treffer über den Ticker zählt nur, wenn er genau übereinstimmt, denn ein ähnlicher Ticker gehört zu einem anderen Wertpapier. Anders als im Bearbeitungsdialog wählt GT Listing und Konnektoren selbst. Das ist nötig, weil die URL-Erweiterungen vieler Konnektoren die ISIN enthalten und jene des alten Wertpapiers für die neue ISIN keine oder falsche Daten liefern würden.

Für jeden der vier Konnektoren **Historischer Konnektor**, **Intraday Konnektor**, **Dividenden Konnektor** und **Split Konnektor** geht GT gleich vor:
- GT behält den Konnektor des alten Wertpapiers, wenn seine Probeabfrage für die neue ISIN erfolgreich war, und setzt die URL-Erweiterung, die die Suche für die neue ISIN ermittelt hat.
- Andernfalls wählt GT den ersten Konnektor, dessen Probeabfrage erfolgreich war.
- Ein historischer Konnektor kommt in beiden Fällen nur in Frage, wenn er Kurse ab dem Aktionsdatum liefert, denn dieses Datum wird beim neuen Wertpapier zu **Handel ab**.
- Findet sich kein geeigneter Konnektor, bleibt für diesen Konnektor die Einstellung des alten Wertpapiers erhalten.

{{< mermaid >}}
graph TD
    A[Konnektor des alten Wertpapiers] --> B{Probeabfrage mit neuer<br/>URL-Erweiterung erfolgreich?}
    B -->|Ja| C[Konnektor behalten,<br/>neue URL-Erweiterung setzen]
    B -->|Nein| D{Anderer Konnektor mit<br/>erfolgreicher Probeabfrage?}
    D -->|Ja| E[Ersten solchen Konnektor wählen]
    D -->|Nein| F[Einstellung des alten<br/>Wertpapiers übernehmen]
{{< /mermaid >}}

Schüttet das Instrument gemäss den Datenanbietern nichts aus, erhält es keinen Dividenden-Konnektor. Liefert die Suche mehrere Listings, bevorzugt GT jenes, bei dem der historische Konnektor des alten Wertpapiers funktioniert. Name, **Ticker/Symbol**, **Stückelung**, **Ausschüttungshäufigkeit**, **Emittentenland**, **Hyperlink Handelsplatz** und **Produkt Hyperlink** stammen aus den gefundenen Daten; fehlt eine Angabe, übernimmt GT jene des alten Wertpapiers. Währung, Anlageklasse, Handelsplatz und Hebelfaktor entsprechen immer dem alten Wertpapier, und **Handel ab** wird auf das Aktionsdatum gesetzt.

Findet die Suche die neue ISIN nicht, etwa weil die Datenanbieter sie noch nicht führen oder beim alten Wertpapier ein falscher Handelsplatz eingetragen ist, kopiert GT das alte Wertpapier. Der Name erhält dann den Zusatz „ (new ISIN)“, und alle vier Konnektoren werden mit ihren URL-Erweiterungen übernommen. Notizen und Watchlist-Zuordnungen werden in keinem Fall übernommen.

In beiden Fällen speichert GT das neue Wertpapier wie der Bearbeitungsdialog: Die Konnektoren werden geprüft, und historische Kurse, Dividenden und Splits werden im Hintergrund geladen. Scheitert diese Prüfung, wird die ISIN-Änderung nicht gespeichert. Erfassen Sie in diesem Fall das neue Wertpapier zuerst selbst; die ISIN-Änderung verweist danach auf dieses.

{{% callout style="warning" title="Connector-Einstellungen prüfen" %}}
Die Probeabfragen sind eine Momentaufnahme, und eine Kopie des alten Wertpapiers übernimmt dessen Einstellungen unverändert. Prüfen Sie nach der Erstellung der ISIN-Änderung, ob Name, Ticker und Handelsplatz des neuen Wertpapiers stimmen, ob es tatsächlich historische Kursdaten aufweist und ob die Konnektoren korrekte Daten liefern, besonders wenn der Name auf „ (new ISIN)“ endet. Passen Sie die Einstellungen des neuen Wertpapiers bei Bedarf an.
{{% /callout %}}

{{% callout style="info" title="Performance-Watchlist" %}}
Das neue Instrument wird nicht automatisch zur als Performance gekennzeichneten Watchlist hinzugefügt. Um es hinzuzufügen, öffnen Sie die entsprechende Watchlist und verwenden Sie den Suchdialog **Bestehendes Instrument hinzufügen** mit aktivierter Checkbox **Mit aktivem Bestand**.
{{% /callout %}}

### Löschen einer ISIN-Änderung
Der Administrator kann eine ISIN-Änderung über **Rechtsklick** → **ISIN-Änderung löschen** wieder entfernen. Dies ist nur möglich, wenn die Aktion bei keinem Mandanten angewendet ist. Haben alle Mandanten sie wieder rückgängig gemacht, lässt sie sich löschen.

## Benutzer-Ablauf

### ISIN-Änderung anwenden
Hat ein Administrator eine ISIN-Änderung erstellt, sieht jeder betroffene Mandant die Aktion in seiner TreeTable mit dem Status **Offen**. Um die Änderung anzuwenden: **Rechtsklick** auf die entsprechende Zeile → **ISIN-Änderung anwenden...**. Sind mehrere Aktionen offen, führt Sie [Wertpapieraktionen ausführen]({{% ref "/basedata/securityaction" %}}#PENDINGACTIONS) in der richtigen Reihenfolge durch alle.

GT zeigt zuerst eine Vorschau und bucht noch nichts. Oben stehen das alte und das neue Wertpapier, das Aktionsdatum, das Verhältnis und der **Kurs des alten Wertpapiers** mit seiner Herkunft, siehe [Kurs für das Paar](#kurs-für-das-paar). Darunter folgt eine Zeile pro betroffenes Depot mit der **Anzahl** alter Stücke, den **Stücken des Nachfolgers**, einem allfälligen **Bruchteil**, dem **Betrag** in der Währung des Geldkontos und unter **Spätere Transaktionen** der Zahl der Transaktionen, die zum neuen Wertpapier wechseln. **Vorhandene Buchungen** zeigt, was GT als bereits durchgeführt erkannt hat. Die Spalte **Buchung** sagt, was beim Anwenden geschieht:

| Buchung | Bedeutung |
|---|---|
| **Verkauf und Kauf buchen** | GT erzeugt das Paar zum selben Wert. |
| **Eigene Buchungen verbinden, Beträge bleiben** | Sie haben Verkauf und Kauf schon selbst erfasst. |
| **Früheres Paar des Systems übernehmen und neu bewerten** | Ein Paar, das GT früher erzeugt hat, gehört zu keiner Anwendung mehr. |
| **Bereits durchgeführt, bleibt unverändert** | Der Wechsel ist im Depot schon vollzogen. |
| **Nur spätere Transaktionen wechseln** | Am Aktionsdatum waren keine Stücke im Depot, es gibt aber spätere Transaktionen. |

Vergleichen Sie die Stückzahlen mit der Abrechnung Ihrer Bank und wählen Sie im Dialog **ISIN-Änderung anwenden**. Haben sich Bestände, Kurse oder Transaktionen seit dem Öffnen geändert, bucht GT nichts und lädt die Vorschau neu. Prüfen Sie sie dann nochmals.

Beim Anwenden führt GT folgende Schritte aus:
1. Alle bestehenden Transaktionen des Mandanten, die ab dem Aktionsdatum das alte Wertpapier betreffen, werden **dem neuen Wertpapier zugeordnet**. Dies umfasst Dividenden, Kauf-/Verkaufstransaktionen und alle weiteren Vorgänge, die nach dem Inkrafttreten der ISIN-Änderung erfasst wurden.
2. GT bestimmt den Kurs für das Paar, in der Regel den Schlusskurs des alten Wertpapiers am Aktionsdatum, siehe [Kurs für das Paar](#kurs-für-das-paar).
3. Für jedes betroffene Depot wird eine **Verkaufstransaktion** für das alte Wertpapier und eine **Kauftransaktion** für das neue Wertpapier erzeugt, basierend auf den verbleibenden Beständen vor dem Aktionsdatum. Splits, die nach dem Kauf stattfanden, sind darin berücksichtigt.
4. Sind Splitfaktoren gesetzt (Aus Anzahl / Wird Anzahl ungleich 1:1), werden die Stückzahl und der Kurs auf der Kaufseite entsprechend angepasst. Ist derselbe Split schon beim alten Wertpapier erfasst, rechnet GT ihn nur einmal, siehe [ISIN-Änderung mit Split](#isin-änderung-mit-split).
5. Ist ein **Preis Barausgleich** erfasst und ergibt die Umrechnung einen Bruchteil, wird dieser Bruchteil des neuen Wertpapiers zum erfassten Preis verkauft. Im Depot bleiben nur ganze Anteile, und der Barausgleich wird dem Konto gutgeschrieben.
6. Der Status wechselt auf **Angewendet**.

#### ISIN-Änderung mit Split
Ein Reverse Split mit neuer ISIN kann in GT zweimal vorkommen: als Splitverhältnis der ISIN-Änderung und als Split des alten Wertpapiers, den eine Datenquelle liefert. GT erkennt den Split des alten Wertpapiers als dasselbe Ereignis, wenn sein Verhältnis bis auf ein halbes Prozent übereinstimmt und sein Datum höchstens fünf Tage vom Aktionsdatum entfernt ist. Es rechnet die Stücke dann nur einmal um. Die folgende Tabelle zeigt, was GT für einen Bestand von 100 alten Anteilen bucht, wenn fünf alte zu einem neuen Anteil werden:

| Splitverhältnis der ISIN-Änderung | Split des alten Wertpapiers | Verkauf alt | Kauf neu |
|------|------|------|------|
| 5 zu 1 | keiner | 100 | 20 |
| 5 zu 1 | 5 zu 1 am Aktionsdatum | 20 | 20 |
| keines | 5 zu 1 am Aktionsdatum | 20 | 20 |
| keines | keiner | 100 | 100 |

In der letzten Zeile fehlt der Split ganz, und der neue Bestand ist zu hoch. Prüfen Sie als Administrator deshalb vor dem Speichern, ob mit der neuen ISIN auch ein Split verbunden ist. Alle anderen Splits sind davon unabhängig und werden zusätzlich gerechnet: Wurden 100 Anteile gekauft und Jahre vor der ISIN-Änderung im Verhältnis 1 zu 2 geteilt, überträgt GT 200 Anteile.

Nach dem Erfassen der ISIN-Änderung bleibt dieser Split beim alten Wertpapier, auch wenn die Datenquelle ihn nicht mehr liefert. Liefert sie ihn erst später, ergänzt GT ihn, solange kein Mandant die ISIN-Änderung angewendet hat. Dem neuen Wertpapier wird er nicht nochmals zugeschrieben. Sobald ein Mandant die ISIN-Änderung angewendet hat, lässt sich der Split auch von Hand nicht mehr ändern, bis die Anwendung rückgängig gemacht ist.

#### Mehrere ISIN-Änderungen nacheinander
Ändert die ISIN eines Wertpapiers mehrmals, wenden Sie die Aktionen in der Reihenfolge ihrer Aktionsdaten an. Am einfachsten geht das mit [Wertpapieraktionen ausführen]({{% ref "/basedata/securityaction" %}}#PENDINGACTIONS). GT zeigt Ihnen auch die späteren Aktionen an und benachrichtigt Sie darüber, selbst wenn Sie erst das älteste Wertpapier halten. Solange eine frühere Aktion offen ist, ist der Menüeintrag zum Anwenden der späteren deaktiviert und nennt das Datum jener, die zuerst an der Reihe ist. Beim Rückgängigmachen gilt die umgekehrte Reihenfolge: zuerst die späteste Aktion. Dasselbe gilt, wenn auf die ISIN-Änderung eine Fusion oder eine Abspaltung folgt.

#### Bereits durchgeführte ISIN-Änderung
Vor dem Buchen prüft GT für jedes Depot, ob die ISIN-Änderung dort schon durchgeführt wurde. Das ist der Fall, wenn höchstens zehn Tage vor oder nach dem Aktionsdatum der gesamte Bestand des alten Wertpapiers verkauft und das neue Wertpapier im selben Depot gekauft wurde. Die gekaufte Stückzahl muss dem Splitverhältnis entsprechen; eine Abweichung von weniger als einem Stück wird akzeptiert, weil Banken Bruchstücke bar ausgleichen. Für ein solches Depot bucht GT kein zweites Paar, und eine Meldung nennt die Zahl dieser Depots.

Ein Paar, das Sie selbst erfasst haben, behält Kurse, Beträge und Kommentar. GT verknüpft es aber mit der Anwendung, damit die Auswertungen es wie ein von GT gebuchtes Paar behandeln, etwa die [Steuerhilfe Deutschland](#steuerhilfe-deutschland). Ein Paar mit dem Kommentar «System-Created», das GT früher erzeugt hat und das keiner Anwendung mehr zugeordnet ist, übernimmt GT in die neue Anwendung. Dabei bewertet GT es neu: Der Verkauf erhält den Schlusskurs seines Tages in der damals gehandelten Basis, der Kauf denselben Betrag. Ältere Programmversionen hatten solche Paare mit dem splitbereinigten Kurs gebucht.

#### Kurs für das Paar
Verkauf und Kauf eines Paars erhalten denselben Betrag, damit die Umbuchung wertneutral ist. GT bewertet das Paar mit dem ersten Kurs, den es in dieser Reihenfolge findet:
1. Den Schlusskurs des alten Wertpapiers am Aktionsdatum.
2. Fehlt dieser und ist ein **Preis Barausgleich** erfasst, den Umtauschwert eines alten Anteils: den Preis Barausgleich mal **Wird Anzahl** geteilt durch **Aus Anzahl**. Das setzt voraus, dass das alte und das neue Wertpapier dieselbe Währung haben.
3. Fehlt auch dieser, den letzten Schlusskurs des alten Wertpapiers vor dem Aktionsdatum. Das gilt nur, wenn danach keine Kurse mehr folgen, wenn also die Kurse des alten Wertpapiers vor dem Aktionsdatum enden. Das ist typisch bei einer Fondsfusion, bei der der Handel einige Tage vor dem Umtausch eingestellt wird.

Musste GT auf die zweite oder dritte Stufe ausweichen, nennt die Meldung nach dem Anwenden den verwendeten Kurs und bei der dritten Stufe dessen Datum. Prüfen Sie dann die erzeugten Transaktionen. Ein übernommenes Paar an einem anderen Datum als dem Aktionsdatum erhält immer den Schlusskurs seines eigenen Tages.

{{% callout style="warning" title="Voraussetzung" %}}
Findet GT keinen dieser Kurse, kann die Aktion nicht angewendet werden. Das geschieht, wenn das alte Wertpapier am Aktionsdatum keinen Schlusskurs hat, danach aber weitere Kurse folgen, und kein Preis Barausgleich in seiner Währung erfasst ist. Erfassen Sie in diesem Fall einen Kurs des alten Wertpapiers für das Aktionsdatum. War die Änderung in allen Depots bereits durchgeführt, ist kein Kurs nötig.

Hält beim Erfassen der ISIN-Änderung ein Depot noch Stücke des alten Wertpapiers und fehlt ein solcher Kurs, warnt GT den Administrator gleich nach dem Speichern, dass das Anwenden scheitern wird.
{{% /callout %}}

### ISIN-Änderung rückgängig machen
Eine bereits angewendete ISIN-Änderung kann über **Rechtsklick** → **ISIN-Änderung rückgängig machen** rückgängig gemacht werden. Dabei werden alle automatisch erzeugten Verkaufs- und Kauftransaktionen gelöscht, auch ein übernommenes Paar und der Verkauf eines Bruchteils. Ein selbst erfasstes Paar bleibt bestehen und verliert nur die Verknüpfung. Die Transaktionen, die GT beim Anwenden dem neuen Wertpapier zugeordnet hat, gehen an das alte zurück; Transaktionen, die Sie direkt auf dem neuen Wertpapier erfasst haben, bleiben dort. Der Status wechselt auf **Rückgängig gemacht**. Die Aktion kann danach erneut angewendet werden.

{{% callout style="warning" title="Frühere Anwendungen prüfen" %}}
GT rechnet bereits angewendete ISIN-Änderungen nicht nach. Bis und mit Version 0.40 liess GT Splits des alten Wertpapiers ausser Acht. Hatte Ihr altes Wertpapier zwischen einem Kauf und dem Aktionsdatum oder am Aktionsdatum selbst einen Split, kann deshalb ein Rest beim alten Wertpapier geblieben oder die Stückzahl des neuen falsch sein. Vergleichen Sie den Bestand mit dem Depotauszug Ihrer Bank. Stimmt er nicht, machen Sie die ISIN-Änderung rückgängig und wenden Sie sie erneut an.
{{% /callout %}}

### Steuerhilfe Deutschland
Die [Steuerhilfe Deutschland]({{% relref "/reportportfolio/germantax" %}}) behandelt eine angewendete ISIN-Änderung nicht als Verkauf. Die Stücke des alten Wertpapiers gehen mit ihrem Kaufdatum und ihrem Einstand in Euro auf das neue Wertpapier über, und es entsteht kein Gewinn. Erst ein späterer Verkauf des neuen Wertpapiers wird besteuert. Ist das alte oder das neue Wertpapier ein Fonds, bleiben die Summen dieser Stücke ohne Betrag, weil eine Fondsverschmelzung eigenen Regeln folgt. Den Verkauf eines bar ausgeglichenen Bruchteils rechnet die Hilfe wie jeden anderen Verkauf.

Erfassen Sie den Wechsel dagegen nur selbst als Verkauf des alten und Kauf des neuen Wertpapiers, zählt die Hilfe ihn als Veräusserung. Der Gewinn fällt im Jahr des Wechsels an, und die neuen Stücke gelten als an diesem Tag gekauft. Aktien, die vor 2009 gekauft wurden, verlieren dabei ihren Altbestand. Wenden Sie danach die ISIN-Änderung an, erkennt GT Ihr Paar als [bereits durchgeführt](#bereits-durchgeführte-isin-änderung) und verknüpft es mit der Anwendung. Ab dann rechnet die Hilfe es wie ein von GT gebuchtes Paar. Einen Barausgleich, den Sie im Verkauf mitgebucht haben, rechnet sie dabei nicht als Verkauf eines Bruchteils: Die ganzen Stücke des neuen Wertpapiers übernehmen den ganzen Einstand.

{{% callout style="warning" title="ISIN-Wechsel über die Wertpapieraktion durchführen" %}}
Wenn Sie die Steuerhilfe Deutschland nutzen, führen Sie einen ISIN-Wechsel immer über eine ISIN-Änderung der Wertpapieraktionen durch. Fehlt die ISIN-Änderung noch, melden Sie sie dem Administrator. Haben Sie Verkauf und Kauf bereits selbst erfasst, wenden Sie die ISIN-Änderung trotzdem an. Die Meldung danach nennt die Zahl der Depots, in denen GT Ihr Paar erkannt hat.
{{% /callout %}}

## Praxisbeispiele
Inverse und gehebelte ETFs verlieren durch den täglichen Reset-Mechanismus und den sogenannten Volatilitätszerfall langfristig an Wert. Wenn der Kurs zu stark fällt, führen Emittenten einen Reverse Split durch, um die Börsenmindestpreise einzuhalten. In den USA erfordert ein Reverse Split eine neue CUSIP-Nummer und damit auch eine neue ISIN, da sich die Wertpapierstruktur wesentlich ändert. Solche ISIN-Änderungen mit gleichzeitigem Split sind ein typischer Anwendungsfall für die GT-Funktion.

### Beispiele: ProShares Inverse-ETFs
| Name | Reverse Split | Wirksam ab | Alte ISIN | Neue ISIN |
|------|---------------|------------|-----------|-----------|
| ProShares Short QQQ (PSQ) | 1:5 | 10.04.2024 | US74347B7148 | US74349Y8378 |
| ProShares Short S&P500 (SH) | 1:4 | 07.11.2024 | US74347B4251 | US74349Y7537 |

### Erfassung in GT
Für das Beispiel **ProShares Short QQQ** würde der Administrator die ISIN-Änderung wie folgt erfassen: Als **Altes Wertpapier** wird das Instrument mit der ISIN US74347B7148 ausgewählt, als **Neue ISIN** US74349Y8378 eingetragen und das **Aktionsdatum** auf den 10.04.2024 gesetzt. Da gleichzeitig ein Reverse Split von 1:5 stattfand, bei dem aus fünf alten Anteilen ein neuer wurde, wird **Aus Anzahl** auf 5 und **Wird Anzahl** auf 1 gesetzt. GT erzeugt dann beim Anwenden die entsprechenden Verkaufs- und Kauftransaktionen mit angepasster Stückzahl.

### Fondsfusion mit Barausgleich
Wird ein Fonds mit einem anderen verschmolzen, erhalten die Anleger für jeden alten Anteil eine krumme Zahl neuer Anteile. Häufig liefert die Bank nur ganze Anteile und zahlt den Bruchteil bar aus. Ein Beispiel ist der Swisscanto Physical Gold ETF (CH0044781232), der im Oktober 2023 in einen ZKB Gold ETF aufging; für einen alten Anteil gab es 3,3529068604 neue Anteile.

Da **Aus Anzahl** und **Wird Anzahl** ganze Zahlen sind, wird das Verhältnis ohne Komma geschrieben: **Aus Anzahl** 100000000 und **Wird Anzahl** 335290686. Als **Aktionsdatum** dient der Tag, an dem die Bank die Fusion ausgeführt hat. Unter **Preis Barausgleich** wird der Preis eingetragen, zu dem die Bank den Bruchteil abgerechnet hat, im Beispiel 456.06 CHF.

Ein Depot mit 10 alten Anteilen erhält beim Anwenden wertneutral 33,529068604 neue Anteile. Gleich anschliessend verkauft GT den Bruchteil von 0,529068604 Anteilen zu 456.06 CHF, und das Konto erhält rund 241.29 CHF. Im Depot bleiben 33 Anteile. Der Gewinn oder Verlust auf dem Bruchteil ist damit realisiert, so wie es auch die Bank abrechnet.

Im Beispiel enden die Kurse des alten Fonds am 18.10.2023, die Bank tauschte aber erst am 23.10.2023 um. Für das Aktionsdatum gibt es also keinen Schlusskurs. Weil beide Fonds in Franken geführt werden, bewertet GT das Paar mit dem Umtauschwert aus dem Preis Barausgleich: 456.06 CHF mal 3,35290686 ergibt rund 1529.13 CHF je alten Anteil.

{{% callout style="info" title="Preis gilt für alle Mandanten" %}}
Der **Preis Barausgleich** gehört zur ISIN-Änderung und gilt für alle Mandanten, die sie anwenden. Weicht die Abrechnung Ihrer Bank davon ab, passen Sie den erzeugten Verkauf des Bruchteils nach dem Anwenden selbst an.
{{% /callout %}}

{{% callout style="tip" title="Frühzeitig handeln" %}}
ISIN-Änderungen durch Reverse Splits werden vom Benutzer oft erst spät bemerkt, beispielsweise wenn historische Kursdaten nicht mehr aktualisiert werden oder Portfolioberichte unplausible Werte zeigen. Je länger die Änderung unbemerkt bleibt, desto mehr Transaktionen wurden unter der alten ISIN erfasst, die dann manuell korrigiert werden müssten. Die ISIN-Änderungsfunktion von GT ordnet alle betroffenen Transaktionen automatisch dem neuen Wertpapier zu und erspart so eine aufwändige manuelle Nachbearbeitung.
{{% /callout %}}
