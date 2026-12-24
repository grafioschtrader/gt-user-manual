---
title: "Dashboard"
date: 2026-12-14T18:00:00+01:00
draft: false
weight: 5
aliases: ["/intro/dashboard/"]
archetype: "default"
---
Nach der Anmeldung öffnet GT die Hauptansicht auf dem **Dashboard**. Es steht als erstes **Hauptelement** im **Navigationsbaum**, auf derselben Ebene wie die Portfolios. Über das Fragezeichen in der Menüleiste gelangen Sie auf diese Seite, die beiden folgenden Seiten beschreiben die einzelnen Widgets.

Das Dashboard gibt eine persönliche Übersicht: welche Nachrichten und Anträge Aufmerksamkeit verlangen, und wie sich die gehaltenen Instrumente sowie der Mandant an den letzten Handelstagen entwickelt haben. Jede Karte fasst zusammen; wo eine vollständige Bearbeitung nötig ist, führt **Vollständige Ansicht öffnen** zur bestehenden Ansicht. Die Anordnung der Karten gehört zum Benutzer, nicht zum Klienten, und wird mit den [persönlichen Daten]({{% relref "/intro/settings" %}}) exportiert.

{{% callout info %}}
Ein Administrator kann das Dashboard für die ganze Installation mit `g.use.dashboard=false` in `application.properties` ausschalten. Dann entfällt das Hauptelement im Navigationsbaum, und nach der Anmeldung erscheint wieder die bisherige Hauptansicht.
{{% /callout %}}

{{< include "/fragments/dashboard-frame" >}}

{{% callout note %}}
Braucht das Dashboard nach der Anmeldung plötzlich einige Sekunden, wurden meist kurz zuvor die historischen Kurse eines gehaltenen Instruments neu geladen, beispielsweise nach dem Wechsel des Datenlieferanten. Ein solches Neuladen schreibt die ganze Kursreihe neu, auch wenn sich kein Kurs geändert hat. GT liest die gespeicherten Tageswerte dann nur noch bis zum ältesten neu geschriebenen Kurs und berechnet alle späteren Tage bei der Anfrage, was bei einer langen Kursreihe viele Jahre umfassen kann. Das bleibt so, bis die Hintergrundaufgabe [55]({{% relref "/admindata/taskdatachangemonitor/taskdescription" %}}#JOB55) wieder gelaufen ist. Sie ist um 07:00 und 22:00 UTC eingeplant; ein Administrator kann sie im **Stapelverarbeitungs Monitor** sofort starten. Den Hintergrund beschreibt [Architektur von GT - Bestandstabelle]({{% relref "/reportportfolio/periodperformance/holdingtable" %}}).
{{% /callout %}}

## Welche Widgets Sie sehen
Welche Karten der Katalog anbietet, hängt von der [Benutzerrolle]({{% relref "/intro/userrights" %}}) und davon ab, ob bereits ein Klient besteht. Nachrichten und Datenänderungsanträge stehen jedem angemeldeten Benutzer zur Verfügung. Die Anlagekarten erscheinen erst, wenn ein Klient eingerichtet ist. Zusätzliche Karten für die Rolle **Administrator** beschreibt [Widgets für Administratoren]({{% relref "/dashboard/adminwidgets" %}}).
