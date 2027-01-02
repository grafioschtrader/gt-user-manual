---
title: "Simulationsprotokoll"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 60
aliases: ["/admindata/simulationrunlog/"]
archetype: "default"
---
Das **Simulationsprotokoll** zeigt für jede angeforderte [historische Simulation]({{% relref "/algoalert/historicalrun" %}}) der ganzen Instanz, wie gross sie war und wie lange sie gerechnet hat. Es dient als Grundlage, um später eine bessere Grenze für die Dauer einer Simulation festzulegen als die heutige Höchstzahl an Handelstagen in **gt.simulation.max.run.trading.days**. Sie finden es unter **Administrative Daten** im Eintrag **Nur Admin** als Reiter **Simulationsprotokoll**. Nur Administratoren sehen es.

Eine Zeile enthält keinen Bezug zu einem Mandanten, Benutzer, einer Strategie oder einem Wertpapier, nur Daten, Anzahlen, Zeiten und Merkmale. Deshalb bleibt sie erhalten, wenn die Simulation oder das Benutzerkonto gelöscht wird, und sie gehört zu keinem Datenexport. Zeilen, die älter sind als die Anzahl Monate in **gt.simulation.run.log.retention.months** (Standard 36), löscht GT, sobald eine neue Zeile geschrieben wird.

## Ausgang einer Anfrage
Jede Anfrage erhält genau eine Zeile, auch wenn sie nicht gerechnet wurde:
- **Abgeschlossen**, **Abgebrochen** und **Fehlgeschlagen** sind Simulationen, die gerechnet haben.
- **Abgewiesen: Tageslimit** ist eine Anfrage, deren Zeitraum mehr Handelstage umfasst, als **gt.simulation.max.run.trading.days** erlaubt. Sie zeigt den Bedarf, den die gemessenen Läufe nicht enthalten können.
- **Abgewiesen: Server ausgelastet** ist eine Anfrage, für die keiner der zwei Simulationsplätze des Servers frei war.

Abgewiesene Anfragen haben keine **Worker-Zeit**. Eine Simulation, die durch einen Neustart des Servers unterbrochen wurde, erscheint nicht im Protokoll, weil ihre Dauer unbekannt ist. Ein leeres Feld bedeutet immer «für diesen Ausgang nicht bekannt», nie null.

## Eigenschaften und Tabellenspalten
Die Spalten teilen sich in das **Startprofil**, das schon vor dem ersten Simulationstag bekannt ist, und das **gemessene Ergebnis**. Eine spätere Grenze darf nur das Startprofil verwenden, denn nur dieses kennt GT, wenn eine neue Simulation angefordert wird. Das Ergebnis erklärt, warum ein Lauf länger oder kürzer dauerte als erwartet.

Zum Startprofil gehören:
- **Geplante Handelstage** ist der angeforderte Zeitraum in Handelstagen, also die Zahl, die mit dem Tageslimit verglichen wird.
- **Strategietypen** nennt die Nummern der Strategietypen, die irgendwo in der Strategie konfiguriert sind, etwa 1 für das Rebalancing und 72 für das Exposure-Signal.
- **Instrumente**, **Währungen**, **Depots**, **Konten** und **Anlageklassen** beschreiben den Umfang der Simulationsumgebung.
- **Mean-Reversion-Paare** zählt die aktiven Paare aus Strategie und Wertpapier. GT prüft jedes davon an jedem Handelstag, auch wenn es nichts kauft.
- **Signalreihen täglich**, **wöchentlich** und **monatlich** zählen die Exposure-Signale nach ihrer Signalprüfung. Ein Referenzsignal, das mehrere Wertpapiere steuert, ist eine Reihe; ein eigenes Signal pro Wertpapier ergibt eine Reihe pro Wertpapier.
- **Rebalancing-Stichtage pro Jahr**, **Konto-Daueraufträge**, **Wertpapier-Daueraufträge**, **Mit Positionen eröffnet** und **Eröffnungstransaktionen** unterscheiden etwa einen monatlichen Abgleich, einen Erstkauf aus Bargeld oder eine Umgebung mit langer Buchungshistorie.

Zum gemessenen Ergebnis gehören:
- **Worker-Zeit (ms)** ist die Zeit, während der die Simulation einen der zwei Simulationsplätze belegte. **Vorbereitung (ms)** ist die vorgelagerte Prüfung der Anfrage.
- **ms pro Handelstag** ist die Worker-Zeit geteilt durch die ausgewerteten Handelstage und die Zahl, mit der sich Läufe am einfachsten vergleichen lassen.
- **Initialisierung**, **Bewertung**, **Rebalancing**, **Exposure-Signal**, **Mean Reversion**, **Erträge und Gebühren** und **Abschluss** verteilen die Worker-Zeit auf die Arbeitsschritte. **Übrige (ms)** ist der Rest, den kein Schritt erfasst. Ein hoher Rest zeigt, wo sich eine genauere Messung lohnen würde.
- **Fehlgeschlagen im Schritt** nennt bei einem Fehler den Arbeitsschritt, in dem er auftrat.
- **Rebalancing-Pläne**, **Signalprüfungen**, **Geschriebene Ereignisse** und **Gebuchte Transaktionen** zählen, was die Simulation tatsächlich getan hat.
- **Parallel zu anderem Lauf** ist gesetzt, wenn gleichzeitig eine zweite Simulation rechnete. Solche Läufe sollten getrennt von ungestörten Läufen verglichen werden.

Die Tabelle zeigt zuerst die Spalten, mit denen sich Läufe vergleichen lassen. Die übrigen blenden Sie über das Menü **Ansicht** ein.

{{% callout style="info" %}}
Eine Auswertung nur der abgeschlossenen Simulationen sollte immer auch die Zahl der übrigen Ausgänge zeigen. Gerade abgebrochene oder fehlgeschlagene Läufe können die teuren sein, und Anfragen über dem Tageslimit erscheinen nur als Abweisungen.
{{% /callout %}}
