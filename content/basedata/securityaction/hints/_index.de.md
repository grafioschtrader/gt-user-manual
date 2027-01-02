---
title: "Offene Hinweise"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
Erhält ein Wertpapier eine neue ISIN, führt GT die alte weiter, bis ein Administrator die Wertpapieraktion erfasst. Bis dahin fehlen Dividenden, Splits und oft auch die Kurse. GT sammelt deshalb Hinweise auf fehlende Wertpapieraktionen und legt sie dem Administrator als Arbeitsliste vor. Aus einem Hinweis entsteht nie von selbst eine Wertpapieraktion: Der Administrator prüft die Angaben und speichert sie.

## Woher ein Hinweis kommt
+ **Dividendenabruf** und **Splitabruf**: Der Datenanbieter DivvyDiary leitet eine Abfrage mit der alten ISIN dauerhaft auf eine neue um. Er nennt dabei weder Datum noch Verhältnis und überspringt möglicherweise einen Zwischenschritt.
+ **GTNet**: Eine andere GTNet-Instanz hat eine Wertpapieraktion erfasst, die hier fehlt. Sie liefert Datum, Verhältnis und Nachfolger gleich mit.
+ **Erfasster Reverse Split**: In GT ist ein Reverse Split erfasst, der die ISIN vermutlich ersetzt hat, siehe [Verdacht nach einem Reverse Split](#verdacht-nach-einem-reverse-split).
+ **Nasdaq-Meldung**: Die Nasdaq hat einen Reverse Split mit einer neuen CUSIP angekündigt, siehe [Meldungen der Nasdaq](#meldungen-der-nasdaq). Diese Quelle ist standardmässig ausgeschaltet.

Kennt auch das GTNet die Bedingungen nicht, kann ein Sprachmodell auf Wunsch im Web danach suchen, siehe [Mit KI recherchieren](#mit-ki-recherchieren).

GT führt pro Wertpapier höchstens einen Hinweis. Er steht immer beim Wertpapier, von dem der nächste fehlende Schritt ausgeht. Private Wertpapiere und Wertpapiere ohne gültige ISIN erhalten keinen Hinweis.

### Verdacht nach einem Reverse Split
In den meisten Ländern erhält eine Aktie bei einem Reverse Split eine neue ISIN. Der Datenanbieter liefert GT aber nur den Split. GT sucht deshalb täglich nach öffentlichen Wertpapieren, die alle folgenden Bedingungen erfüllen:
+ Der letzte Reverse Split liegt mindestens sieben Tage zurück, und das Wertpapier war in GT schon vorher erfasst. Ein später erfasstes Wertpapier trägt bereits die heutige ISIN.
+ Weder eine ISIN-Änderung noch eine Fusion ist erfasst.
+ Das Wertpapier ist noch aktiv oder hat Transaktionen.

Vor dem Anlegen fragt GT die Consorsbank und onvista nach der ISIN. Nennen sie einen Kurs, der mehr als drei Tage nach dem Split liegt, ist die ISIN noch in Gebrauch, und es entsteht kein Hinweis. Nennt onvista eine andere ISIN, steht sie unter **Gemeldete ISIN**.

Der Hinweis ist ein Verdacht und kein Beleg. Er bleibt deshalb **Offen**, bis eine Quelle den Schritt nennt oder Sie ihn erfassen. **Von Hand ergänzen** trägt Datum und Verhältnis des Splits schon ein. Die neue ISIN ergänzen Sie, nachdem Sie sie in einer Mitteilung des Emittenten oder der Börse geprüft haben. Den erfassten Split rechnet GT dabei nicht ein zweites Mal. Hat die ISIN nicht gewechselt, verwerfen Sie den Hinweis; er bleibt verworfen, bis ein weiterer Reverse Split folgt.

Beispiel: TUI legte am 24.02.2023 zehn Aktien zu einer zusammen. Trägt das Wertpapier in GT noch die ISIN DE000TUAG000, zeigt der Hinweis als gemeldete ISIN DE000TUAG505.

### Meldungen der Nasdaq
Die Nasdaq veröffentlicht vor jedem Reverse Split eines dort gehandelten Wertpapiers eine Meldung mit Ticker, Verhältnis, Datum und neuer CUSIP. GT liest sie ohne Sprachmodell und berechnet aus der CUSIP die neue ISIN. Das geschieht auf zwei Wegen:
+ **Täglich**: Setzt ein Administrator die globale Einstellung `gt.security.action.nasdaq.notices` auf 1, liest [Aufgabe 62]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB62" %}}) jeden Tag die aktuellen Meldungen, das sind etwa jene der letzten zwei Wochen. Betrifft eine davon ein aktives öffentliches Wertpapier an einem Handelsplatz in den USA, entsteht ein Hinweis, meist schon vor dem Split. Ticker und Emittentennummer, die ersten sechs Stellen der CUSIP, müssen übereinstimmen.
+ **Bei einer Recherche**: [Mit KI recherchieren](#mit-ki-recherchieren) sucht bei solchen Wertpapieren zuerst nach früheren Meldungen der Nasdaq.

{{% callout style="warning" title="Nutzungsbedingungen" %}}
Die Nasdaq erlaubt ohne schriftliche Zustimmung nur die persönliche, nicht kommerzielle Nutzung ihrer Website. Prüfen Sie die Bedingungen, bevor Sie den täglichen Abruf einschalten.
{{% /callout %}}

Eine Meldung nennt nur die neue CUSIP. Die alte entnimmt GT der vorherigen Meldung oder dem Wertpapier. Fehlt eine Meldung dazwischen, wäre dieser Schluss falsch. GT vergleicht die Meldungen deshalb mit den erfassten Splits: Liegt zwischen zwei Meldungen ein weiterer Reverse Split, schlägt es diesen Schritt nicht vor und zeigt eine Lücke. Ohne erfassten Split verbindet GT zwei Meldungen nur, wenn ihre CUSIP direkt aufeinanderfolgen.

Beispiel: 22nd Century Group (XXII) hat von Juli 2023 bis Dezember 2026 acht Reverse Splits durchgeführt und jedes Mal eine neue ISIN erhalten. Findet die Suche die Meldung vom Juni 2025 nicht, bietet GT die drei Schritte davor an und danach keinen, bis die Lücke geschlossen ist.

## Die Arbeitsliste
Ein Administrator sieht über der TreeTable der [Wertpapieraktion]({{% relref "/basedata/securityaction" %}}) die Schaltfläche **Offene Hinweise** mit der Anzahl offener Hinweise. Sie wechselt zur Liste, und **Wertpapieraktion** führt zurück. Die Liste zeigt für jedes Wertpapier die **Alte ISIN**, die **Gemeldete ISIN**, die Quellen unter **Gemeldet von**, die erste und die letzte Meldung, die Anzahl **Meldungen**, den **Status**, unter **Erfassung** den Stand einer [Erfassung im Hintergrund](#mehrere-wertpapieraktionen-auf-einmal-erfassen) und unter **Recherche** den Stand oder das Ergebnis der KI-Recherche, siehe [Mit KI recherchieren](#mit-ki-recherchieren). Abgeschlossene Hinweise blenden Sie im Menü **Ansicht** mit **Auch abgeschlossene Hinweise anzeigen** ein.

Hat ein Wertpapier in den [Instrumentdefekten]({{% relref "/watchlistinstrument/instrumentdefects" %}}) einen Hinweis, öffnet ihn der Administrator dort mit **Hinweis auf fehlende Wertpapieraktion anzeigen**.

| Status | Bedeutung |
|---|---|
| **Offen** | Bekannt ist nur, dass etwas fehlt. |
| **Bereit zum Erfassen** | Der nächste Schritt ist vollständig und kann übernommen werden. |
| **Benötigt eine Entscheidung** | Angaben fehlen, widersprechen sich, erklären die gemeldete ISIN nicht oder [weichen von der erfassten Aktion ab](#RECORDEDDIFFERENTLY). |
| **Blockiert durch Abspaltung vom ...** | Eine bereits erfasste Abspaltung verhindert die nächste ISIN-Änderung, siehe [Blockiert durch eine Abspaltung](#blockiert-durch-eine-abspaltung). |
| **Erfasst** | Für dieses Wertpapier fehlt nichts mehr. Ob ein Mandant die Aktion angewendet hat, zeigt weiterhin die TreeTable der Wertpapieraktionen. |
| **Verworfen** | Ein Administrator hat den Hinweis mit einem Grund verworfen. |
| **Überholt** | Das Wertpapier trägt inzwischen eine andere ISIN. |

GT berechnet den Status selbst. Er ändert sich auch, wenn jemand eine Wertpapieraktion auf anderem Weg erfasst, ändert oder löscht.

## Einen Hinweis bearbeiten
```mermaid
graph TD
    A["Umleitung oder Angabe aus dem GTNet"] --> B{"Nächster Schritt vollständig?"}
    B -- ja --> C["Nächsten Schritt erfassen"]
    B -- nein --> D["GTNet-Partner fragen"]
    D --> B
    B -- "weiterhin nein" --> R["Mit KI recherchieren"]
    R --> B
    B -- "kein Beleg" --> E["Von Hand ergänzen"]
    C --> F["Prüfen und speichern"]
    E --> F
    F --> G{"Weiterer Schritt bekannt?"}
    G -- ja --> C
    G -- nein --> H["Erfasst"]
```

Die folgenden Einträge stehen im Kontextmenü eines Hinweises:
+ **Nächsten Schritt erfassen** öffnet den Dialog der Wertpapieraktion mit allen bekannten Angaben. Unter dem Formular stehen die bekannten Schritte mit ihrer Herkunft und die offenen Fragen. Nennen die Quellen unterschiedliche Bedingungen, wählen Sie dort die richtige **Variante**. Werte, die Sie gegenüber dem Vorschlag ändern, führt der Dialog auf.
+ **Von Hand ergänzen** erscheint an dessen Stelle, solange der Hinweis nicht bereit ist. Die gemeldete ISIN trägt GT dabei bewusst nicht als neue ISIN ein, weil dazwischen weitere Schritte liegen können.
+ **Plan anzeigen** erscheint an dieser Stelle, wenn eine bereits erfasste Aktion dem Hinweis widerspricht, siehe [Dem Plan folgen](#dem-plan-folgen).
+ **GTNet-Partner fragen** fragt die anderen Instanzen sofort nach diesem Wertpapier und den bekannten Nachfolgern.
+ **Mit KI recherchieren** lässt ein Sprachmodell im Web nach den fehlenden Schritten suchen.
+ **Mehrere Wertpapieraktionen erfassen...** erfasst viele Hinweise in einem Durchgang, siehe [Mehrere Wertpapieraktionen auf einmal erfassen](#mehrere-wertpapieraktionen-auf-einmal-erfassen).
+ **Hinweis verwerfen** verlangt einen Grund. Meldet der Datenanbieter später dieselbe ISIN erneut, bleibt der Hinweis verworfen. Eine andere gemeldete ISIN oder ein bisher unbekannter Schritt öffnet ihn wieder, ebenso **Hinweis wieder öffnen**.

Hat sich der Hinweis geändert, während der Dialog offen war, lehnt GT das Speichern ab und lädt den Hinweis neu. Ihre Eingaben bleiben erhalten.

### Split mit unveränderter ISIN
Ist der nächste Schritt ein Split, bei dem die ISIN gleich bleibt, zeigt GT zuerst die bekannten Schritte, die offenen Fragen und die Quellen. Wählen Sie bei unterschiedlichen Bedingungen die richtige **Variante**. **Split-Reiter öffnen** öffnet danach den Dialog des Wertpapiers auf dem Reiter mit den Splits, der vorgeschlagene Split ist dort bereits eingetragen. Er ist erst gespeichert, wenn Sie das Wertpapier auf dem ersten Reiter speichern. Kennt GT das Datum oder das Verhältnis nicht, enthält der Reiter nur die gespeicherten Splits, und Sie ergänzen den fehlenden selbst.

Ist der Split gespeichert, gilt der Schritt als erfasst. GT bietet dann einen weiteren bekannten Schritt an. Andere Varianten desselben Tages sind damit erledigt. Wurden die Splits inzwischen von anderer Seite geändert, lehnt GT das Speichern der Splits ab. Schliessen Sie den Dialog in diesem Fall und öffnen Sie den Hinweis erneut.

### Mehrere Schritte nacheinander
Ein Fonds mit der ISIN US74347G2912 wechselte am 07.11.2024 im Verhältnis 5 zu 1 auf US74347G1849 und am 19.11.2026 im Verhältnis 2 zu 1 auf US74350X2071. Der Datenanbieter meldet nur die letzte ISIN. GT bietet zuerst den Wechsel von 2024 an und fragt nach dem Speichern, ob es den zweiten öffnen soll. Eine einzige ISIN-Änderung im Verhältnis 10 zu 1 wäre für Stücke falsch, die zwischen den beiden Daten gekauft wurden. Mit [Mehrere Wertpapieraktionen erfassen](#mehrere-wertpapieraktionen-auf-einmal-erfassen) erledigen Sie beide in einem Durchgang.

### Mehrere Wertpapieraktionen auf einmal erfassen
Verbinden Sie Ihre Installation zum ersten Mal mit einer anderen GTNet-Instanz, können viele Hinweise auf einmal eintreffen. **Mehrere Wertpapieraktionen erfassen...** öffnet dafür einen Dialog mit allen ISIN-Änderungen, Fusionen und Abspaltungen, deren Angaben vollständig und widerspruchsfrei sind. Der Menüeintrag ist ausgegraut, solange kein Hinweis **Bereit zum Erfassen** ist. Splits erfassen Sie weiterhin einzeln.

Folgen bei einem Wertpapier mehrere Aktionen aufeinander, steht jede auf einer eigenen Zeile. Die Zeile zeigt die Werte, die GT erfasst, und unter **Gemeldet von**, wer sie nennt. Einige Spalten helfen Ihnen, die Folgen abzuschätzen:

| Spalte | Bedeutung |
|---|---|
| **Neue Wertpapiere und Verhältnis** | Der Nachfolger bzw. die Zielwertpapiere mit ihrem Verhältnis, bei einer Abspaltung auch mit der Einstandsaufteilung und der Auswahl der **Deutschen steuerlichen Einordnung** |
| **Halter am Vortag** | Zahl der Mandanten, die das alte Wertpapier am Tag vor der Aktion hielten |
| **Betroffene Mandanten** | Nur bei einer ISIN-Änderung: Zahl der Mandanten, die sie anwenden müssen. Sie kann höher sein, weil auch spätere Transaktionen zählen. |
| **Hinweis** | Meldet, wenn die Zahlen vorläufig sind, weil GT das Wertpapier des Schrittes noch nicht kennt, oder wenn das alte Wertpapier endet, obwohl danach noch Kurse geliefert wurden. |

Zu Beginn ist nichts angekreuzt. Kreuzen Sie die gewünschten Zeilen an und wählen Sie **Ausgewählte erfassen**. Die Reihenfolge bleibt dabei gewahrt: Kreuzen Sie einen späteren Schritt an, wählt GT die früheren mit aus. Entfernen Sie das Häkchen bei einem früheren, fallen auch die späteren weg. Eine Abspaltung lässt sich erst ankreuzen, wenn jedes Zielwertpapier eine steuerliche Einordnung hat. Nennen alle Quellen dieselbe, ist sie bereits eingetragen; sie ist ein Vorschlag, den Sie ändern können.

GT erfasst die Schritte nacheinander im Hintergrund, siehe [Aufgabe 82]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB82" %}}). Die Spalte **Erfassung** zeigt **wartet**, **läuft** oder **fehlgeschlagen** mit dem Grund, und die Liste aktualisiert sich selbst. Vor jedem Schritt vergleicht GT die Angaben mit jenen, die Sie im Dialog gesehen haben. Weichen sie inzwischen ab oder scheitert ein Schritt, hält GT bei diesem Wertpapier an. Die früheren Schritte bleiben erfasst, und beim nächsten Mal macht GT dort weiter. Andere Wertpapiere sind davon nicht betroffen. Jeder betroffene Mandant erhält pro Durchgang eine einzige Nachricht, auch wenn mehrere Schritte erfasst wurden.

{{% callout style="warning" title="Ihre Prüfung" %}}
GT prüft nur, ob die Angaben vollständig sind und sich nicht widersprechen, nicht, ob sie stimmen. Eine erfasste Wertpapieraktion gilt für alle Mandanten.
{{% /callout %}}

### Erfasste Aktion weicht von den Meldungen ab {#RECORDEDDIFFERENTLY}
Andere GTNet-Instanzen können auch zeigen, dass bei Ihnen etwas falsch erfasst ist. GT fragt deshalb auch nach bereits ersetzten Wertpapieren. Nennt eine Instanz für dieselbe ISIN-Änderung oder Fusion einen anderen Nachfolger, ein anderes Verhältnis, einen anderen Barbetrag oder ein Datum, das um mehr als fünf Tage abweicht, erscheint ein Hinweis mit dem Status **Benötigt eine Entscheidung** und der Frage «Die in GT erfasste Aktion weicht von den Meldungen der Quellen ab.» Dasselbe gilt für eine abweichend erfasste Abspaltung und einen abweichenden Split.

Öffnen Sie mit **Plan anzeigen** die Gegenüberstellung **Erfasste und gemeldete Bedingungen** und prüfen Sie an einer Mitteilung des Emittenten, wer recht hat. Ist Ihre Aktion richtig, wählen Sie **Hinweis verwerfen**. Aus denselben Meldungen entsteht er nicht wieder. Ist sie falsch, folgen Sie dem [Plan](#dem-plan-folgen).

### Blockiert durch eine Abspaltung
Ist für das alte Wertpapier eine Abspaltung erfasst, die nach der nächsten ISIN-Änderung liegt, gehört sie zur neuen ISIN. GT kann die ISIN-Änderung dann nicht erfassen. Die Liste nennt im **Status** das Datum der Abspaltung, und unter der Liste steht die Erklärung zum markierten Hinweis. Auch hier zeigt **Plan anzeigen**, wie Sie das Problem beheben.

Ein Beispiel ist General Electric: Am 02.08.2021 wechselte die ISIN bei einem Reverse Split im Verhältnis 8 zu 1 von US3696041033 auf US3696043013. Die Abspaltungen von GE HealthCare vom 04.01.2023 und von GE Vernova vom 02.04.2024 gehören deshalb zu US3696043013 und nicht zur alten ISIN.

### Dem Plan folgen
Eine falsch erfasste Aktion lässt sich nicht einfach ändern, sobald Mandanten sie angewendet haben. **Plan anzeigen** listet die nötigen Schritte in der richtigen Reihenfolge auf, sagt, wer sie ausführt, und hakt ab, was erledigt ist. GT führt keinen dieser Schritte von selbst aus. Der Plan nennt nur Anzahlen, keine Mandanten.

```mermaid
graph TD
    A["Mandanten: ausgeführte Aktionen<br/>rückgängig machen"] --> B["Administrator: falsche Aktionen löschen"]
    B --> C["Administrator: richtige Aktionen erfassen"]
    C --> D["GT: Kursbasis der Abspaltungen festlegen"]
    D --> E["Mandanten: erfasste Aktionen ausführen"]
```

1. **Ausgeführte Aktionen rückgängig machen** können nur die Mandanten selbst. Der Plan zeigt, wie viele es noch betrifft, und zählt Simulationen getrennt. Benachrichtigen Sie die Mandanten. Verhindern spätere Buchungen das Rückgängigmachen, nennt der Plan die Zahl dieser Fälle; den Grund sieht der betroffene Mandant.
2. **Falsche Aktionen löschen** Sie in der Tabelle der Wertpapieraktionen, sobald kein Mandant sie mehr angewendet hat. Notieren Sie bei Abspaltungen vorher Einstandsaufteilung, Quelle und deutsche steuerliche Einordnung.
3. **Richtige Aktionen erfassen** Sie danach. Der Hinweis wechselt auf **Bereit zum Erfassen**, sofern die Angaben vollständig sind, und Sie erfassen alle Schritte [in einem Durchgang](#mehrere-wertpapieraktionen-auf-einmal-erfassen). Kennt keine Quelle die Abspaltungen, erfassen Sie diese von Hand am neuen Wertpapier.
4. **Kursbasis der Abspaltungen festlegen** erledigt GT im Hintergrund. Gelingt es nicht, steht dort **Administrator**, und Sie setzen die [Kursbasis]({{% relref "/basedata/securityaction/spinoff" %}}#HISTORYBASIS) selbst.
5. **Erfasste Aktionen ausführen** die Mandanten mit [Wertpapieraktionen ausführen]({{% relref "/basedata/securityaction" %}}#PENDINGACTIONS).

Nach dem Löschen ist der Widerspruch behoben, und der Hinweis verhält sich wieder wie jeder andere. Wie viele Mandanten eine Aktion angewendet haben, zeigt dann die Spalte **Angewendet** in der Tabelle der Wertpapieraktionen. Weicht ein gespeicherter Split ab, nennt der Plan zusätzlich **Gespeicherten Split des Wertpapiers korrigieren**; das geschieht im Dialog des Wertpapiers.

## Mit KI recherchieren
Ein Sprachmodell sucht auf Wunsch im Web nach den fehlenden Schritten. Fehlen einem Wertpapier ohne Hinweis die Kurse, klärt [Ursache mit KI abklären]({{% relref "/watchlistinstrument/instrumentdefects#ursache-mit-ki-abklären" %}}) den Grund; belegt eine Quelle dabei eine Wertpapieraktion, erscheint hier ein Hinweis. Das kostet Geld und gibt Angaben an Dritte weiter. GT startet eine Recherche deshalb nie von selbst und zeigt vor dem Start, was sie höchstens kostet, wer sie bezahlt und welche Angaben die Installation verlassen. Wo GT sonst noch ein Sprachmodell fragt, zeigt [KI und Sprachmodelle]({{% relref "/intro/settings/ai" %}}).

Mit **Diese Meldung nicht mehr zeigen** startet jede weitere Recherche direkt nach der Wahl im Kontextmenü. Das gilt nur für diesen Browser und getrennt von **Ursache mit KI abklären**. Die Meldung erscheint wieder, wenn Sie die Websitedaten von GT im Browser löschen.

Zwei Schlüssel sind nötig. Fehlt einer, ist der Menüeintrag gesperrt und GT nennt unter der Liste den Grund.
- Ihr Mandant braucht einen aktiven Anbieter unter [Einstellungen > Sprachmodell-Schlüssel]({{% relref "/intro/settings/ai/providerkeys" %}}). Seine Schlüssel bezahlen die Aufrufe des Sprachmodells. Ein Schlüssel für ein Sprachmodell unter **Verbindungs-API-Key** genügt nicht; er dient nur als Ausweichlösung für Regelvorschläge benutzerdefinierter Felder.
- Die Installation braucht einen Schlüssel für **Brave Search**, den ein Administrator unter [Verbindungs-API-Key]({{% relref "/admindata/connectorapikey" %}}) erfasst. Er bezahlt die Websuchen.

Bei einem Wertpapier an einem Handelsplatz in den USA sucht GT zuerst nach den [Meldungen der Nasdaq](#meldungen-der-nasdaq). Nennen sie den nächsten fehlenden Schritt, befragt GT kein Sprachmodell, und die Recherche kostet nur diese eine Websuche. Über dem Ergebnis steht dann **in den Meldungen der Nasdaq, ohne Sprachmodell**.

Sonst macht eine Recherche höchstens drei weitere Websuchen, liest dafür höchstens sechs Seiten und befragt das Sprachmodell höchstens dreimal. Fällt ein Anbieter aus, versucht GT den nächsten Ihres Mandanten, was die Zahl der Aufrufe erhöhen kann. Pro Benutzer und Tag sind standardmässig 60 Websuchen erlaubt; der Administrator ändert diesen Wert unter [Limite Informationsklasse]({{% relref "/admindata/entitylimit" %}}) bei **Websuchen nach Wertpapieraktionen pro Tag**.

Die Recherche läuft im Hintergrund und dauert einige Minuten, siehe [Aufgabe 60]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB60" %}}). Die Spalte **Recherche** zeigt ihren Stand und danach das Ergebnis: **Wertpapieraktion gefunden**, **Keine Wertpapieraktion** oder **Unklar**. Die Liste aktualisiert sich dabei selbst. Ist die Spalte leer, liegt kein Ergebnis vor. Schlägt die Recherche fehl, steht dort der Grund, und GT speichert nichts; das Ergebnis einer früheren Recherche bleibt davor stehen. Sie endet auch, wenn jemand den Hinweis inzwischen verwirft oder der Datenanbieter eine andere ISIN meldet.

### Das Ergebnis prüfen
Im Dialog der Wertpapieraktion und in der Ansicht eines Splits steht unter den bekannten Schritten, was die Recherche gefunden hat. Zu jedem Schritt nennt GT höchstens zwei Quellen mit Herausgeber, Titel und Link sowie den Textstellen zu **Wertpapier**, **Datum** und **Bedingungen**. Diese Stellen hat GT selbst aus der Seite kopiert. Einen Schritt, dessen Angaben dort nicht vorkommen, lässt GT weg, ebenso einen, der weder beim Wertpapier des Hinweises beginnt noch zur gemeldeten ISIN führt.

Bei einer neuen ISIN müssen die alte und die neue Kennung in der Quelle beieinanderstehen, weil eine Mitteilung oft viele Wertpapiere aufführt. Weiter auseinander dürfen sie nur auf einer Seite stehen, die kein anderes Wertpapier nennt und deren neue Kennung die gemeldete ISIN ist. Die Aktie hinter einem Hinterlegungsschein (ADR) zählt dabei nicht als anderes Wertpapier. Das Verhältnis kann aus der zweiten Quelle stammen, wenn sie dasselbe Wertpapier und dasselbe Datum nennt. Bei der ersten Quelle fehlen dann die **Bedingungen**.

{{% callout style="warning" title="Ihre Prüfung" %}}
GT erkennt nicht, ob eine Seite vom Emittenten, von einer Depotbank oder einer Börse stammt oder deren Mitteilung nur wiedergibt. Auch die Richtung eines Verhältnisses kann es nicht prüfen. Öffnen Sie deshalb die Quelle und vergleichen Sie Herausgeber, Datum und den Satz zum Verhältnis, bevor Sie speichern. Eine erfasste Wertpapieraktion gilt für alle Mandanten.
{{% /callout %}}

Die Recherche kann auch ergeben, dass die Seiten den Hinweis ohne Wertpapieraktion erklären oder die Frage nicht klären. Der Hinweis bleibt dann offen, bis Sie ihn selbst verwerfen. Eine weitere Recherche ersetzt die Quellen der früheren. Blieb sie ohne Klärung, bleiben die früheren Quellen erhalten. **Recherche verwerfen** entfernt das Ergebnis und alle Schritte, die nur darauf beruhen. Angaben aus dem GTNet bleiben immer erhalten.

### Welche Angaben die Installation verlassen
Der Suchdienst erhält ISIN, CUSIP, Ticker und Namen des Wertpapiers. Das Sprachmodell erhält zusätzlich die erfassten Wertpapieraktionen dieses Instruments und den Text der gefundenen Seiten. Bestände, Transaktionen, Mandanten und Kommentare werden nie übermittelt.

## Was andere GTNet-Instanzen erfahren
Nimmt Ihre Installation am [GTNet]({{% relref "/admindata/gtnet" %}}) teil, fragt sie einmal pro Woche nach fehlenden Wertpapieraktionen, siehe [Aufgabe 59]({{% relref "/admindata/taskdatachangemonitor/taskdescription/gtnet#JOB59" %}}). Die Abfrage enthält die ISINs der offenen Hinweise und aller aktiven öffentlichen Wertpapiere, die in einer Watchlist oder einer Transaktion vorkommen, sowie die früheren ISINs dieser Wertpapiere.

{{% callout style="warning" title="Offenlegung" %}}
Jeder angefragte Partner erfährt dadurch, welche öffentlichen Wertpapiere bei Ihnen von Interesse sind. Stückzahlen, Mandanten, Benutzer und private Wertpapiere werden nie übermittelt. Ein Partner braucht für diese Abfragen keine Vereinbarung. Möchten Sie einen Partner nicht mehr fragen, setzen Sie bei seinen Austauscheinstellungen die **Priorität** der Wertpapier-Metadaten auf 0. Die wöchentliche Abfrage schaltet der Betreiber der Installation mit `gt.security.action.peer.cron=-` in den Einstellungen des Servers aus.
{{% /callout %}}

Umgekehrt beantwortet Ihre Installation solche Abfragen, wenn Ihr eigener Eintrag Anfragen für **Wertpapier-Metadaten** annimmt. Sie gibt nur Aktionen weiter, an denen kein privates Wertpapier beteiligt ist. Bei einer Abspaltung gibt sie auch die deutsche steuerliche Einordnung und die Einstandsaufteilung für die deutsche Steuer weiter; der Empfänger erhält sie als Vorschlag. Der **Kommentar** einer Wertpapieraktion, die Quelle der Einstandsaufteilung und die deutsche Steuerbehandlung einer Fusion verlassen Ihre Installation nicht.

## Einschränkungen
- Für Wertpapiere ohne Splits, zum Beispiel Obligationen, und für Wertpapiere an einem Handelsplatz ohne Marktpreise lässt sich kein Split erfassen. GT nennt dies als offene Frage und zeigt **Split-Reiter öffnen** nicht an.
- Ist an diesem Tag bereits ein Split mit einem anderen Verhältnis gespeichert, meldet GT die Abweichung und bietet den Schritt nicht an. Korrigieren Sie den gespeicherten Split bei Bedarf im Dialog des Wertpapiers.
- Beim Erfassen in einem Durchgang endet die Reihe vor einem Split mit unveränderter ISIN, vor einem Schritt in der Zukunft und vor einem Schritt mit einer offenen Frage. Spätere Schritte bietet GT an, sobald dieser erledigt ist.
- Ein Schritt, der erst in der Zukunft wirksam wird, lässt sich erst ab diesem Tag erfassen.
- Nach dem Erfassen kann für den Nachfolger ein neuer Hinweis erscheinen, wenn für ihn weitere Schritte bekannt sind, die nicht mit ausgewählt waren oder erst später eintreffen.
- Das Sprachmodell schlägt pro Recherche höchstens drei Schritte vor. Bei einer längeren Kette starten Sie nach dem Erfassen eine weitere beim Nachfolger.
- Nennt eine Quelle die Handelswährung des Nachfolgers einer Fusion oder Abspaltung nicht, bleibt sie leer und Sie ergänzen sie. Dasselbe gilt für die Kostenaufteilung einer Abspaltung.
- Partner mit einer Version vor 0.41.0 beantworten diese Abfragen nicht.
- Von den Datenanbietern löst nur DivvyDiary einen Hinweis aus. Bei Wertpapieren mit anderen Konnektoren ist GT auf das GTNet angewiesen, ausser nach einem Reverse Split.
- Von den Meldungen der Nasdaq liest GT nur jene zu einem gewöhnlichen Reverse Split. Fällt er mit einem Zusammenschluss oder einem neuen Ticker zusammen, entsteht daraus kein Hinweis.
- Fehlt der Reverse Split in GT, entsteht daraus auch kein Hinweis. Haben Sie die ISIN direkt am Wertpapier korrigiert, kann ein unnötiger Hinweis erscheinen. Japanische Wertpapiere lässt GT weg, weil ihre ISIN bei einer Zusammenlegung gleich bleibt.
