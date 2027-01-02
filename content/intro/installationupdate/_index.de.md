---
title: "Installation und Update"
date: 2026-12-07T12:00:00+01:00
draft: false
weight: 50
archetype: "default"
---
Die folgenden Informationen sind für den "normalen" Benutzer von Grafioschtrader nicht relevant. Im [Wiki des Projekt Grafioschtrader auf GitHub](https://github.com/grafioschtrader/grafioschtrader/wiki) gibt es Anleitungen beim Vorgehen von Installation, Update und Änderungen an application.properties.

## Installation
Aufgrund des Client-Server-Modells ist die Installation von GT umfangreich. Die Videos der YouTube-Playliste [Installation und Update](https://www.youtube.com/playlist?list=PLHbd4_zqbsPJZjoZktsKBQVx7JR_9AuGR) können Ihnen dabei helfen. Vor der Installation empfehlen wir Ihnen den Inhalt von [Unterschiedliche Installationsarten](./installationbefore/). Am einfachsten gelingt die Installation mit dem Linux-Installer oder mit Docker; [Einfache Installation](./easyinstall/) vergleicht die beiden Wege und beschreibt ihren Aufbau. Nach der Installation von GT sind einige geteilte Daten standardmässig schon vorhanden, siehe dazu [Nach der Installation von GT](./installationafter/).

## Deinstallation
Wie eine Installation mit dem Linux-Installer oder mit Docker wieder entfernt wird, beschreibt [Einfache Installation](./easyinstall/#deinstallation).

## Update Grafioschtrader
Bei den meisten Softwaresystemen ist nach der Installation vor dem Update. Dies ist bei Grafioschtrader nicht anders.

## Einstellungen an application.properties
Gewisse systemweite Einstellungen müssen über `application.properties` bzw. in `application-production.properties` angepasst bzw. erweitert werden.

## Demo-Konten
Wie eine öffentliche Instanz Demo-Konten anbietet, was Besucher darin tun können und wie GT diese Konten jede Nacht zurücksetzt, beschreibt [Demo-Konten einrichten](./demoaccount/). 
