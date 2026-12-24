---
title: "Fehlende Tagesendkurse"
date: 2026-12-19T18:00:00+01:00
draft: false
weight: 5
archetype: "default"
---
Ein wichtiger Aspekt des Periodenertrag-Reports ist die Behandlung fehlender Kursdaten. Fehlende Kursdaten entstehen, wenn an einem Handelstag keine historischen Kurse für gehaltene Wertpapiere verfügbar sind. Dies kann verschiedene Ursachen haben: Der Kursanbieter hat keine Daten geliefert, es sind technische Probleme beim Datenabruf aufgetreten, oder das Wertpapier wurde an diesem Tag tatsächlich nicht gehandelt.

Die Auswirkungen auf den Report sind erheblich. Fehlende Tage werden im Periodenkalender rot markiert, und die Performance kann an diesen Tagen nicht berechnet werden. Genau gleich behandelt wird ein fehlender **Wechselkurs**: Kann ein Wertpapier oder ein Kontosaldo an einem Tag mangels Kurs des Währungspaars nicht in die Hauptwährung umgerechnet werden, so fällt dieser Tag ebenfalls aus dem Report. Das ist beabsichtigt, denn andernfalls würde ein Fremdwährungsbetrag unumgerechnet in die Auswertung einfliessen und einen Gewinn oder Verlust vortäuschen, den es nie gab. Zur Entstehung solcher Lücken siehe [Kurse für jeden Kalendertag]({{% relref "/watchlistinstrument/instrument/currencypair" %}}#kurse-für-jeden-kalendertag). Das System zählt die aufeinanderfolgenden fehlenden Tage und zeigt diese im Feld "Fehlende Tage" an. Bei der Datumsauswahl werden Tage mit fehlenden Kursen automatisch als ungültige Handelstage markiert, sodass diese nicht als Start- oder Enddatum gewählt werden können.

{{% callout warning %}}
Ohne vollständige historische Kursdaten ist eine genaue Performance-Berechnung nicht möglich. Es wird dringend empfohlen, fehlende Kurse vor der Analyse zu beheben, um aussagekräftige Ergebnisse zu erhalten.
{{% /callout %}}

## Übersicht und Interaktion mit fehlenden Kursen

Der Report bietet eine separate Ansicht zur Analyse und Behebung fehlender Kursdaten. Diese kann über das Menü unter "Fehlende Tagesendkurse" aufgerufen werden und zeigt zwei miteinander verbundene Bereiche: Einen Jahreskalender im oberen Bereich und eine Wertpapier-Tabelle im unteren Bereich.

Der **Jahreskalender** zeigt alle Handelstage des ausgewählten Jahres in einer übersichtlichen Darstellung. Die Farbcodierung macht sofort ersichtlich, wo Probleme vorliegen: Grün markierte Tage signalisieren, dass alle Kurse verfügbar sind. Rot markierte Tage zeigen an, dass mindestens einem Instrument ein Kurs fehlt, der sich noch laden lässt. Orange markierte Tage kann der Periodenertrag ebenso wenig bewerten, doch kein Kursanbieter wird den fehlenden Kurs je liefern; der Tooltip des Tages nennt jedes betroffene Instrument mit dem Grund. Gelb markierte Tage sind Tage mit fehlenden Kursen, die vom Benutzer selektiert wurden. Wenn Sie auf einen rot oder orange markierten Tag klicken, reagiert die Wertpapier-Tabelle sofort und zeigt nur noch die Wertpapiere an, die an diesem spezifischen Tag fehlende Kurse aufweisen.

Die **Wertpapier-Tabelle** listet alle Wertpapiere auf, die im gewählten Zeitraum fehlende Kurse haben, auch jene, deren Kurs sich nicht laden lässt. Neben dem Namen des Wertpapiers wird auch die Anzahl der fehlenden Tage angezeigt. Auch hier funktioniert die Interaktion bidirektional: Wenn Sie in der Tabelle auf ein Wertpapier klicken, werden im Kalender automatisch alle Tage gelb markiert, an denen dieses spezifische Wertpapier fehlende Kurse hat. Diese bidirektionale Interaktion ermöglicht es, systematische Datenlücken schnell zu identifizieren und gezielt zu beheben.

In derselben Tabelle erscheinen auch die **Währungspaare**, deren Wechselkurs an einzelnen Tagen fehlt. Sie stehen dort unter ihrer Bezeichnung wie «USD/CHF», während ISIN sowie «Aktiv von» und «Aktiv bis oder Fälligkeitsdatum» bei ihnen leer bleiben, da ein Währungspaar diese Angaben nicht kennt. Im Kalender werden ihre Tage genauso rot markiert wie jene der Wertpapiere, und die Auswahl wirkt in beide Richtungen wie bei einem Wertpapier.

Fehlt einem benötigten Währungspaar der Kurs nicht nur an einzelnen Tagen, sondern gänzlich, so bleibt für den Periodenertrag kein einziger auswertbarer Tag übrig. In diesem Fall bricht der Report mit einer Meldung ab, welche die betroffenen Währungspaare nennt, damit Sie die Ursache nicht im Wertpapierbestand suchen. Wie es zu einem Währungspaar ganz ohne Kursgeschichte kommt, ist unter [Wenn ein Währungspaar ohne Kurse bleibt]({{% relref "/watchlistinstrument/instrument/currencypair" %}}#wenn-ein-währungspaar-ohne-kurse-bleibt) beschrieben.

{{% callout tip %}}
Die Kombination aus Kalender und Tabelle erlaubt zwei Analyseansätze: Sie können entweder von einem problematischen Tag ausgehen und sehen, welche Wertpapiere betroffen sind, oder Sie können ein problematisches Wertpapier auswählen und sehen, an welchen Tagen Kurse fehlen.
{{% /callout %}}

## Wenn sich kein Kurs laden lässt
Der Kalender markiert genau die Tage, die der Periodenertrag nicht bewerten kann: Jeder Tag, den die Datumsauswahl des Periodenertrags sperrt, ist hier rot oder orange, und an jedem solchen Tag nennt die Tabelle mindestens ein Instrument. Bei einem orange markierten Tag hilft erneutes Laden der Kurse nicht, denn die Ursache liegt in den Stammdaten oder in der Buchung. Der Tooltip nennt einen der folgenden Gründe:
- «Ausserhalb des aktiven Zeitraums des Instruments gehalten; für diesen Tag kann kein Kurs geladen werden»: Das Instrument wird vor «Handel ab» oder nach dem **Aktiv bis Datum** gehalten. Buchen Sie die Rückzahlung oder den Verkauf, oder korrigieren Sie das Datum der Transaktion. Ist der aktive Zeitraum selbst falsch, kann ihn die Administration anpassen.
- «Instrument ohne Marktwert; kein Periodenkurs deckt diesen Tag ab»: Das Instrument gehört zu einem Handelsplatz mit der Einstellung **Keine Kursdaten**, etwa ein Festgeld, und für diesen Tag ist kein historischer Kurs für Periode erfasst. Erfassen Sie beim Instrument einen Kurs für die fehlende Periode.
- «Der Handelskalender der Börse ist nicht bis zu diesem Tag nachgeführt»: Der Handelskalender des Handelsplatzes reicht noch nicht bis zu diesem Tag. Das behebt die Administration, indem sie den Kalender nachführt.

Ein fehlender Wechselkurs wird immer rot markiert, denn er lässt sich laden. Hat ein Tag sowohl ladbare als auch nicht ladbare Kurse, ist er ebenfalls rot.

## Gehaltene Positionen nach dem Ende
Jedes Wertpapier hat ein **Aktiv bis Datum**, bei einer Anleihe meist der letzte Handelstag vor der Rückzahlung. Nach diesem Datum liefert kein Kursanbieter mehr einen Kurs. Halten Sie ein solches Wertpapier trotzdem noch, so kann der Periodenertrag ab dem Tag nach dem **Aktiv bis Datum** keinen Tag mehr bewerten, und der Kalender markiert alle diese Tage orange. Das geschieht typischerweise, wenn die Rückzahlung einer Anleihe oder der Verkauf nicht gebucht wurde.

Unter der Wertpapier-Tabelle erscheint deshalb eine zweite Tabelle, sobald Ihr Mandant mindestens eine solche Position hält. Ihre Überschrift lautet «Nach dem Ende des Instruments noch gehalten. Ab dem Tag nach "Aktiv bis Datum" ist kein Tag bewertbar; der Kalender markiert diese Tage orange. Buchen Sie die Rückzahlung oder den Verkauf.» Sie zeigt pro Depot und Wertpapier die Spalten **Name**, **ISIN**, **Währung**, **Aktiv bis Datum**, **Name Portfolio bzw. Bank**, **Name Depot** und **Bestände**. Die Tabelle hängt nicht vom gewählten Jahr ab. Hält Ihr Mandant keine solche Position, fehlt sie ganz.

Wählen Sie eine Zeile aus, so steht Ihnen dasselbe Kontextmenü zur Verfügung wie in der Wertpapier-Tabelle, etwa um die Kurse des Wertpapiers anzusehen. Es ist immer nur eine Zeile in einer der beiden Tabellen ausgewählt. Behoben ist das Problem, sobald Sie die Rückzahlung oder den Verkauf gebucht haben; danach verschwindet die Zeile.

{{% callout info %}}
Die Administration sieht dieselben Positionen über alle Mandanten hinweg unter [Handel ausserhalb aktivem Zeitraum]({{% relref "/admindata/adminonly/securityoutsideactiverange" %}}) und kann Sie mit einer Nachricht darauf aufmerksam machen. Dort erscheinen auch Transaktionen, die vor «Handel ab» oder nach dem **Aktiv bis Datum** gebucht wurden.
{{% /callout %}}

## Lösung des Problems fehlender Kursdaten

Für die Behebung fehlender historischer Kursdaten stehen mehrere Möglichkeiten zur Verfügung. Die einfachste Methode ist das **manuelle Nachladen** der Kursdaten. Über die Wertpapier-Verwaltung können historische Kurse erneut vom Datenanbieter abgerufen werden. Wählen Sie das betroffene Wertpapier aus und triggern Sie eine Aktualisierung der historischen Daten.

Eine besonders elegante Lösung für einzelne fehlende Tage zwischen vorhandenen Kursen ist das **lineare Befüllen fehlender Kursdaten**. Das System kann Kurslücken durch lineare Interpolation füllen, wobei der fehlende Kurs aus den benachbarten vorhandenen Kursen berechnet wird. Diese Methode eignet sich besonders für einzelne fehlende Tage in ansonsten vollständigen Kursreihen, beispielsweise wenn der Datenanbieter an einem einzelnen Tag einen Ausfall hatte.

{{% callout style="info" title="Lineares Befüllen von Kurslücken" %}}
Für eine detaillierte Anleitung zum linearen Befüllen fehlender Kursdaten siehe [Lineares Befüllen fehlender Kursdaten](/gt-user-manual/de/watchlistinstrument/externaldata/historyquote/pricedata/). Diese Funktion interpoliert fehlende Werte basierend auf den umgebenden Kursen und eignet sich ideal für einzelne Lücken in der Zeitreihe.
{{% /callout %}}

Wenn ein Datenanbieter systematisch Lücken aufweist, kann es sinnvoll sein, zu einem **alternativen Datenanbieter** zu wechseln. GT unterstützt verschiedene Datenanbieter, und oft bietet ein anderer Anbieter eine bessere Abdeckung für bestimmte Märkte oder Wertpapiere. Die Umstellung des Datenanbieters erfolgt in den Einstellungen des jeweiligen Wertpapiers.

Für wenige fehlende Tage, insbesondere bei exotischen Wertpapieren mit schlechter Datenabdeckung, besteht auch die Möglichkeit der **manuellen Kurseingabe**. Diese Option ist zwar zeitaufwändig, kann aber in Einzelfällen die einzige Möglichkeit sein, eine vollständige Kurshistorie zu erreichen.
