---
title: "Administrative Daten - Nachrichtensystem"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 50
archetype: "default"
---
## Administrative Daten
Unter **Administrative Daten** sehen nur Administratoren den Eintrag [Nur Admin](adminonly/). Er öffnet den Reiter **Benutzer Einstellungen**. Daneben finden Sie [Limite Informationsklasse](adminonly/entitylimit/), [Verbindungs-API-Key](adminonly/connectorapikey/), [Simulationsprotokoll](adminonly/simulationrunlog/) und [Handel ausserhalb aktivem Zeitraum](adminonly/securityoutsideactiverange/).

Bei aktiver Sektorfunktion sehen Sie unter **Nur Admin** den Eintrag [Durchblick](adminonly/lookthrough/). Er öffnet die **Zuordnung der Sektorschlüssel**. Die weiteren Reiter sind [Sektorkonflikte](adminonly/lookthrough/sectorconflict/), [Unternehmensschlüssel](adminonly/lookthrough/sectorcompany/), [Unbestätigte Replikation](adminonly/lookthrough/sectorreplication/) und [Marktklassen](adminonly/lookthrough/sectormarketclass/).

## Alarme und Nachrichtensystem
GT implementiert ein Alarm- und Nachrichtensystem. Das Alarmsystem ist für Funktionsstörungen von GT gedacht und richtet sich an den Hauptadministrator. Während das Nachrichtensystem für alle Benutzer gedacht ist.

## Alarm
Der [Hauptadministrator](../intro/userrights/#hauptadmin) bekommt **Alarme** von GT direkt an seine E-Mail Adresse gemeldet. Beispielsweise wenn die Verarbeitung der Hintergrundaufgaben nicht mehr arbeitet. Die Behebung einer solchen Störung sollte möglichst Zeitnahe gelöst werden. 

{{< include "/fragments/messagesystem" >}}