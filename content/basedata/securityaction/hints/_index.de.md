---
title: "Offene Hinweise"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
Erhält ein Wertpapier eine neue ISIN, führt GT die alte weiter, bis ein Administrator die Wertpapieraktion erfasst. Bis dahin fehlen Dividenden, Splits und oft auch die Kurse. GT sammelt deshalb Hinweise auf fehlende Wertpapieraktionen und legt sie dem Administrator als Arbeitsliste vor. Aus einem Hinweis entsteht nie von selbst eine Wertpapieraktion: Der Administrator prüft die Angaben und speichert sie.

## Woher ein Hinweis kommt
+ **Dividendenabruf** und **Splitabruf**: Der Datenanbieter DivvyDiary leitet eine Abfrage mit der alten ISIN dauerhaft auf eine neue um. Er nennt dabei weder Datum noch Verhältnis und überspringt möglicherweise einen Zwischenschritt.
+ **GTNet**: Eine andere GTNet-Instanz hat eine Wertpapieraktion erfasst, die hier fehlt. Sie liefert Datum, Verhältnis und Nachfolger gleich mit.

Kennt auch das GTNet die Bedingungen nicht, kann ein Sprachmodell auf Wunsch im Web danach suchen, siehe [Mit KI recherchieren](#mit-ki-recherchieren).

GT führt pro Wertpapier höchstens einen Hinweis. Er steht immer beim Wertpapier, von dem der nächste fehlende Schritt ausgeht. Private Wertpapiere und Wertpapiere ohne gültige ISIN erhalten keinen Hinweis.

## Die Arbeitsliste
Ein Administrator sieht über der TreeTable der [Wertpapieraktion]({{% relref "/basedata/securityaction" %}}) die Schaltfläche **Offene Hinweise** mit der Anzahl offener Hinweise. Sie wechselt zur Liste, und **Wertpapieraktion** führt zurück. Die Liste zeigt für jedes Wertpapier die **Alte ISIN**, die **Gemeldete ISIN**, die Quellen unter **Gemeldet von**, die erste und die letzte Meldung, die Anzahl **Meldungen**, den **Status** und unter **Recherche** eine wartende, laufende oder fehlgeschlagene Recherche. Abgeschlossene Hinweise blenden Sie im Menü **Ansicht** mit **Auch abgeschlossene Hinweise anzeigen** ein.

Hat ein Wertpapier in den [Instrumentdefekten]({{% relref "/watchlistinstrument/instrumentdefects" %}}) einen Hinweis, öffnet ihn der Administrator dort mit **Hinweis auf fehlende Wertpapieraktion anzeigen**.

| Status | Bedeutung |
|---|---|
| **Offen** | Bekannt ist nur, dass etwas fehlt. |
| **Bereit zum Erfassen** | Der nächste Schritt ist vollständig und kann übernommen werden. |
| **Benötigt eine Entscheidung** | Angaben fehlen, widersprechen sich oder erklären die gemeldete ISIN nicht. |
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
+ **GTNet-Partner fragen** fragt die anderen Instanzen sofort nach diesem Wertpapier und den bekannten Nachfolgern.
+ **Mit KI recherchieren** lässt ein Sprachmodell im Web nach den fehlenden Schritten suchen.
+ **Hinweis verwerfen** verlangt einen Grund. Meldet der Datenanbieter später dieselbe ISIN erneut, bleibt der Hinweis verworfen. Eine andere gemeldete ISIN oder ein bisher unbekannter Schritt öffnet ihn wieder, ebenso **Hinweis wieder öffnen**.

Hat sich der Hinweis geändert, während der Dialog offen war, lehnt GT das Speichern ab und lädt den Hinweis neu. Ihre Eingaben bleiben erhalten.

### Split mit unveränderter ISIN
Ist der nächste Schritt ein Split, bei dem die ISIN gleich bleibt, zeigt GT zuerst die bekannten Schritte, die offenen Fragen und die Quellen. Wählen Sie bei unterschiedlichen Bedingungen die richtige **Variante**. **Split-Reiter öffnen** öffnet danach den Dialog des Wertpapiers auf dem Reiter mit den Splits, der vorgeschlagene Split ist dort bereits eingetragen. Er ist erst gespeichert, wenn Sie das Wertpapier auf dem ersten Reiter speichern. Kennt GT das Datum oder das Verhältnis nicht, enthält der Reiter nur die gespeicherten Splits, und Sie ergänzen den fehlenden selbst.

Ist der Split gespeichert, gilt der Schritt als erfasst. GT bietet dann einen weiteren bekannten Schritt an. Andere Varianten desselben Tages sind damit erledigt. Wurden die Splits inzwischen von anderer Seite geändert, lehnt GT das Speichern der Splits ab. Schliessen Sie den Dialog in diesem Fall und öffnen Sie den Hinweis erneut.

### Mehrere Schritte nacheinander
Ein Fonds mit der ISIN US74347G2912 wechselte am 07.11.2024 im Verhältnis 5 zu 1 auf US74347G1849 und am 19.11.2026 im Verhältnis 2 zu 1 auf US74350X2071. Der Datenanbieter meldet nur die letzte ISIN. GT bietet zuerst den Wechsel von 2024 an und fragt nach dem Speichern, ob es den zweiten öffnen soll. Eine einzige ISIN-Änderung im Verhältnis 10 zu 1 wäre für Stücke falsch, die zwischen den beiden Daten gekauft wurden.

## Mit KI recherchieren
Ein Sprachmodell sucht auf Wunsch im Web nach den fehlenden Schritten. Fehlen einem Wertpapier ohne Hinweis die Kurse, klärt [Ursache mit KI abklären]({{% relref "/watchlistinstrument/instrumentdefects#ursache-mit-ki-abklären" %}}) den Grund; belegt eine Quelle dabei eine Wertpapieraktion, erscheint hier ein Hinweis. Das kostet Geld und gibt Angaben an Dritte weiter. GT startet eine Recherche deshalb nie von selbst und zeigt vor jedem Start, was sie höchstens kostet, wer sie bezahlt und welche Angaben die Installation verlassen.

Zwei Schlüssel sind nötig. Fehlt einer, ist der Menüeintrag gesperrt und GT nennt unter der Liste den Grund.
- Ihr Mandant braucht einen aktiven Anbieter unter [Einstellungen > Sprachmodell-Schlüssel]({{% relref "/intro/settings" %}}). Seine Schlüssel bezahlen die Aufrufe des Sprachmodells. Ein Schlüssel für ein Sprachmodell unter **Verbindungs-API-Key** genügt nicht; er dient nur als Ausweichlösung für Regelvorschläge benutzerdefinierter Felder.
- Die Installation braucht einen Schlüssel für **Brave Search**, den ein Administrator unter [Verbindungs-API-Key]({{% relref "/admindata/connectorapikey" %}}) erfasst. Er bezahlt die Websuchen.

Eine Recherche macht höchstens drei Websuchen, liest höchstens sechs Seiten und befragt das Sprachmodell höchstens dreimal. Fällt ein Anbieter aus, versucht GT den nächsten Ihres Mandanten, was die Zahl der Aufrufe erhöhen kann. Pro Benutzer und Tag sind standardmässig 60 Websuchen erlaubt; der Administrator ändert diesen Wert unter [Limite Informationsklasse]({{% relref "/admindata/entitylimit" %}}) bei **Websuchen nach Wertpapieraktionen pro Tag**.

Die Recherche läuft im Hintergrund und dauert einige Minuten, siehe [Aufgabe 60]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB60" %}}). Die Liste zeigt ihren Stand und aktualisiert sich dabei selbst. Schlägt sie fehl, steht der Grund in der Spalte **Recherche**, und GT speichert nichts. Sie endet auch, wenn jemand den Hinweis inzwischen verwirft oder der Datenanbieter eine andere ISIN meldet.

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
Nimmt Ihre Installation am [GTNet]({{% relref "/admindata/gtnet" %}}) teil, fragt sie einmal pro Woche nach fehlenden Wertpapieraktionen, siehe [Aufgabe 59]({{% relref "/admindata/taskdatachangemonitor/taskdescription/gtnet#JOB59" %}}). Die Abfrage enthält die ISINs der offenen Hinweise und aller aktiven öffentlichen Wertpapiere, die in einer Watchlist oder einer Transaktion vorkommen.

{{% callout style="warning" title="Offenlegung" %}}
Jeder angefragte Partner erfährt dadurch, welche öffentlichen Wertpapiere bei Ihnen von Interesse sind. Stückzahlen, Mandanten, Benutzer und private Wertpapiere werden nie übermittelt. Ein Partner braucht für diese Abfragen keine Vereinbarung. Möchten Sie einen Partner nicht mehr fragen, setzen Sie bei seinen Austauscheinstellungen die **Priorität** der Wertpapier-Metadaten auf 0. Die wöchentliche Abfrage schaltet der Betreiber der Installation mit `gt.security.action.peer.cron=-` in den Einstellungen des Servers aus.
{{% /callout %}}

Umgekehrt beantwortet Ihre Installation solche Abfragen, wenn Ihr eigener Eintrag Anfragen für **Wertpapier-Metadaten** annimmt. Sie gibt nur Aktionen weiter, an denen kein privates Wertpapier beteiligt ist. Der **Kommentar** einer Wertpapieraktion und ihre deutsche steuerliche Einordnung verlassen Ihre Installation nicht.

## Einschränkungen
- Für Wertpapiere ohne Splits, zum Beispiel Obligationen, und für Wertpapiere an einem Handelsplatz ohne Marktpreise lässt sich kein Split erfassen. GT nennt dies als offene Frage und zeigt **Split-Reiter öffnen** nicht an.
- Ist an diesem Tag bereits ein Split mit einem anderen Verhältnis gespeichert, meldet GT die Abweichung und bietet den Schritt nicht an. Korrigieren Sie den gespeicherten Split bei Bedarf im Dialog des Wertpapiers.
- Ein Schritt, der erst in der Zukunft wirksam wird, lässt sich erst ab diesem Tag erfassen.
- Eine Recherche schlägt höchstens drei Schritte vor. Bei einer längeren Kette starten Sie nach dem Erfassen eine weitere beim Nachfolger.
- Nennt eine Quelle die Handelswährung des Nachfolgers einer Fusion oder Abspaltung nicht, bleibt sie leer und Sie ergänzen sie. Dasselbe gilt für die Kostenaufteilung einer Abspaltung.
- Partner mit einer Version vor 0.41.0 beantworten diese Abfragen nicht.
- Von den Datenanbietern löst nur DivvyDiary einen Hinweis aus. Bei Wertpapieren mit anderen Konnektoren ist GT auf das GTNet angewiesen.
