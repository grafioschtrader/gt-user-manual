---
title: "dashboard-messages"
date: 2026-11-30T12:00:00+01:00
headless: true
---
## Ungelesene Nachrichten
Die Karte zeigt ungelesene Nachrichten aus Ihrem Posteingang. Das Öffnen des Dashboards markiert keine Nachricht als gelesen. Die gespeicherte Einstellung **Maximale Zeilenanzahl** begrenzt die Tabelle, voreingestellt auf fünf Zeilen und zulässig von 1 bis 20. Die Überschrift nennt die Gesamtzahl ungelesener Nachrichten, auch wenn die Tabelle kürzer ist.

Die Tabelle enthält **Spitzname**, **Betreff** und **Erstellungszeit**. Fehlen Einträge, erscheint **Keine offenen Einträge.** **Vollständige Ansicht öffnen** führt zum [Nachrichtensystem]({{% relref "/admindata" %}}), wo Sie lesen, antworten und den Gelesen-Status setzen.

## Offene Datenänderungsanträge
Die Karte zeigt offene [Datenänderungswünsche]({{% relref "/basedata" %}}). Sie hat zwei Listen, **Für Sie** und **Von Ihnen eingereicht**. Ein Antrag kann in beiden Listen erscheinen, etwa wenn Sie selbst Eigentümer der betroffenen Entität sind und den Wunsch gestellt haben. Die **Maximale Zeilenanzahl** gilt für jede Liste getrennt, ebenfalls von 1 bis 20, voreingestellt fünf.

Die Tabellen enthalten **Informationsobjekt**, **Bemerkung Datenänderung** und **Erstellungszeit**. **Vollständige Ansicht öffnen** führt zur Registerkarte **Datenänderungswunsch für Sie** bzw. **Ihre Datenänderungswünsche**.

Welche Anträge unter **Für Sie** stehen, folgt denselben Rechten wie die vollständige Ansicht. Benutzer der Rollen **Benutzer mit Limits** und **Benutzer ohne Limits** sehen die offenen Wünsche zu Entitäten, deren Eigentümer sie sind. Benutzer der Rollen **Privilegierter Benutzer** und **Administrator** sehen alle offenen Datenänderungswünsche der Instanz, weil sie geteilte Daten unabhängig vom Eigentümer bearbeiten dürfen.
