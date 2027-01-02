---
title: "Fusion mit Barkomponente"
date: 2026-12-25T12:00:00+01:00
draft: false
weight: 15
archetype: "default"
---
Bei einer Übernahme erhalten Sie für jede alte Aktie einen festen Barbetrag, Aktien des Käufers oder beides. Für alle drei Fälle verwenden Sie unter **Basisdaten** die **Wertpapieraktion**. Bei einer Fondsfusion verwenden Sie die [ISIN-Änderung]({{% relref "/basedata/securityaction/securityisinrename" %}}).

## Beispiel Slack und Salesforce
Am 21. Juli 2021 übernahm Salesforce (US79466L3024) die Firma Slack Technologies (US83088V1026). Für jede Slack-Aktie gab es 26.79 USD und 0.0776 Salesforce-Aktien. Wer am Ende des Vortags 100 Slack-Aktien hielt, hatte damit Anspruch auf 2’679 USD und 7.76 Salesforce-Aktien. Bei einem Barausgleich für den Bruchteil bleiben sieben Aktien im Depot. Der Erlös für die übrigen 0.76 Aktien kommt zum Barteil hinzu.

## Fusion erfassen
Als Administrator wählen Sie im Kontextmenü der Tabelle **Wertpapieraktion** den Eintrag **Fusion erfassen**. Wählen Sie das **Übernommene Wertpapier** über die Suche und tragen Sie das **Aktionsdatum** ein. Pro übernommenem Wertpapier ist eine Fusion möglich.

| Gegenleistung | Eingabe |
|---|---|
| Nur Bargeld | Geben Sie den **Barbetrag je alte Aktie** ein und lassen Sie **Neue ISIN** leer. Die Felder für den Nachfolger bleiben gesperrt. |
| Nur Aktien | Füllen Sie **Neue ISIN**, **Währung des Nachfolgers** und das Umtauschverhältnis aus. Lassen Sie den Barbetrag leer. |
| Aktien und Bargeld | Erfassen Sie die Angaben zum Nachfolger und den Barbetrag je alte Aktie. |

Der Barbetrag gilt in der Währung der alten Aktie. Bei Zahlung in einer anderen Währung rechnen Sie den Betrag um und halten die Umrechnung in der Notiz fest. Ein Wahlrecht zwischen Aktien und Bargeld sowie Quellensteuer auf dem Barteil lassen sich mit dieser Aktion nicht erfassen.

Für Slack tragen Sie unter **Verhältnis als Dezimalzahl** 0.0776 ein. GT füllt **Aus Anzahl** mit 1250 und **Wird Anzahl** mit 97. Sie können die beiden ganzen Zahlen auch direkt eingeben. Das empfiehlt sich, wenn sich das Verhältnis mit sechs Nachkommastellen nicht genau darstellen lässt.

**Preis Barausgleich** ist der Preis einer ganzen Nachfolger-Aktie in deren Währung. Lassen Sie das Feld leer, wenn die Bank Bruchteile als Stücke einbucht. Die **Deutsche Steuerbehandlung der Fusion** beschreibt die [Steuerhilfe Deutschland]({{% relref "/reportportfolio/germantax" %}}#merger).

Ist Ihre Installation Teil des [GTNet]({{% relref "/admindata/gtnet" %}}), müssen Sie eine Fusion nicht immer selbst zusammentragen. Hat eine andere Instanz sie für ein öffentliches Wertpapier erfasst, bieten die [Instrumentdefekte]({{% relref "/watchlistinstrument/instrumentdefects" %}}#wertpapieraktion-oder-früheres-ende) sie als Vorschlag an, sobald das Wertpapier einen Defekt hat. **Wertpapieraktion übernehmen** öffnet diesen Dialog bereits ausgefüllt. Die deutsche Steuerbehandlung legen Sie selbst fest.

GT sucht den Nachfolger anhand von ISIN und Währung und versucht bei Bedarf, ihn über die Datenlieferanten anzulegen. Für die Bewertung braucht GT den ersten verfügbaren Schlusskurs vom Aktionsdatum bis einschliesslich zehn Tage danach. Fehlt dieser Kurs, laden Sie vor dem Anwenden die Kurshistorie des Nachfolgers.

Mit **Fusion bearbeiten** können Sie die Konditionen korrigieren. Der Aktionstyp und das übernommene Wertpapier bleiben fest. Solange ein Mandant die Fusion angewendet hat, können Sie nur die deutsche Steuerbehandlung und die Notiz ändern.

## Fusion anwenden
Wählen Sie die Fusion in der Tabelle **Wertpapieraktion** und öffnen Sie **Fusion anwenden**. Vergleichen Sie die Vorschau mit Ihrer Bankabrechnung. Massgebend ist der Bestand am Ende des Vortags. Die Beträge der Buchungen stehen in der Währung des Geldkontos. Prüfen Sie die vorgeschlagene **Entscheidung** für jedes Depot.

| Entscheidung | Wirkung |
|---|---|
| **Buchen** | GT verkauft die alten Aktien, kauft gegebenenfalls die Nachfolger-Aktien und verkauft den Bruchteil zum angegebenen Preis. Auf dem Geldkonto verbleiben der Barteil und ein allfälliger Bruchteilverkauf. |
| **Eigene Buchungen verbinden** | Diese Wahl erscheint nur, wenn GT Ihren Verkauf und bei einem Nachfolger auch Ihren Kauf erkannt hat. Beträge, Kurse und Notizen bleiben erhalten. |
| **Überspringen** | GT lässt das Depot unverändert. Prüfen Sie die vorhandenen Buchungen, wenn GT nur einen Teil der Fusion oder einen anderen Verkauf erkannt hat. |

Ein Verkauf des alten Wertpapiers am Aktionsdatum oder danach verhindert eine weitere automatische Buchung im selben Depot. Einen Kauf des alten Wertpapiers ab diesem Datum müssen Sie zuerst korrigieren. Haben sich seit der Vorschau Kurse oder Bestände geändert, prüfen Sie die neu geladene Vorschau und bestätigen Sie nochmals.

## Wechsel der Handelswährung bei gleicher ISIN {#currencychange}
Eine Börse kann die Handelswährung eines Wertpapiers umstellen, ohne dass sich die ISIN ändert. Ihre Anteile bleiben dabei unverändert, und es fliesst kein Geld. In GT gehört zu einem Wertpapier jedoch genau eine Währung. Die neue Handelswährung braucht deshalb ein eigenes Wertpapier mit derselben ISIN, und den Bestand übertragen Sie mit einer Fusion. Die [ISIN-Änderung]({{% relref "/basedata/securityaction/securityisinrename" %}}) eignet sich dafür nicht, weil sie die Handelswährung beibehält.

Ein Beispiel ist der Xtrackers MSCI Europe UCITS ETF 1C (LU0274209237). Die SIX Swiss Exchange stellte seinen Handel am 7. Dezember 2023 von EUR auf CHF um. Aus 100 Anteilen in EUR wurden 100 Anteile in CHF.

| Feld | Eingabe |
|---|---|
| **Übernommenes Wertpapier** | Das Wertpapier in der bisherigen Handelswährung, im Beispiel EUR |
| **Aktionsdatum** | Der erste Handelstag in der neuen Währung, im Beispiel der 7. Dezember 2023 |
| **Neue ISIN** | Dieselbe ISIN wie bisher |
| **Währung des Nachfolgers** | Die neue Handelswährung, im Beispiel CHF |
| **Aus Anzahl** und **Wird Anzahl** | Je 1 |
| **Barbetrag je alte Aktie** und **Preis Barausgleich** | Leer lassen |

Beim Anwenden bucht GT einen Verkauf in der alten und einen Kauf in der neuen Währung zum gleichen Wert, umgerechnet zum Wechselkurs des Aktionsdatums. Das Geldkonto bleibt unverändert. Der Einstand des neuen Wertpapiers beginnt mit diesem Kauf. Der bis dahin aufgelaufene Gewinn oder Verlust erscheint in den [realisierten Gewinnen]({{% relref "/reportportfolio/realizedgains" %}}) als **Systembuchung**, obwohl am Markt nichts verkauft wurde.

{{% notice style="warning" %}}
Ändern Sie nicht die Währung des bestehenden Wertpapiers. Die früheren Kurse und Transaktionen würden sonst in der falschen Währung gelesen. Prüfen Sie auch die Kurse rund um die Umstellung: Ein Datenanbieter kann die Kurse beider Währungen in derselben Kursreihe liefern. Löschen Sie beim alten Wertpapier die Kurse ab dem Aktionsdatum, und lassen Sie das neue Wertpapier erst an diesem Tag beginnen.
{{% /notice %}}

## Fusion rückgängig machen
Wählen Sie **Fusion rückgängig machen** und bestätigen Sie die Rückfrage. GT entfernt die Systembuchungen Ihres Mandanten und löst die Verbindung zu eigenen Buchungen. Ihre eigenen Buchungen bleiben bestehen. Sind spätere Verkäufe auf die gelieferten Aktien angewiesen oder baut eine weitere Wertpapieraktion auf der Fusion auf, müssen Sie zuerst diese Abhängigkeit auflösen.
