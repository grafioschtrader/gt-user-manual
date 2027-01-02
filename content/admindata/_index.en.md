---
title: "Administrator data and message system"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 50
archetype: "default"
---
## Administrative data
Only administrators see [Admin only](adminonly/) under **Administrative data**. It opens the **User settings** tab. The other tabs are [Limit information class](adminonly/entitylimit/), [Connector-API-Key](adminonly/connectorapikey/), [Simulation run log](adminonly/simulationrunlog/) and [Trading outside active range](adminonly/securityoutsideactiverange/).

When the sector feature is enabled, select [Look-through](adminonly/lookthrough/) under **Admin only** to open **Sector key mapping**. The other tabs are [Sector conflicts](adminonly/lookthrough/sectorconflict/), [Company keys](adminonly/lookthrough/sectorcompany/), [Unconfirmed replication](adminonly/lookthrough/sectorreplication/) and [Market classes](adminonly/lookthrough/sectormarketclass/).

## Alarms and messaging system
GT implements an alarm and message system. The alarm system is intended for GT malfunctions and is aimed at the main administrator. While the message system is intended for all users.

## Alarms
The [main administrator](../intro/userrights/#hauptadmin) receives **alerts** from GT directly to their e-mail address. For example, if the processing of background tasks no longer works. The rectification of such a fault should be resolved as soon as possible.

{{< include "/fragments/messagesystem" >}}