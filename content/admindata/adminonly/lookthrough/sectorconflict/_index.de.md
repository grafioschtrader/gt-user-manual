---
title: "Sektorkonflikte"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 10
aliases: ["/admindata/sectorconflict/"]
archetype: "default"
---
Unter **Administrative Daten** → **Nur Admin** → **Durchblick** → **Sektorkonflikte** prüfen Sie Aktien, für die Quellen unterschiedliche Sektoren liefern oder eine Zuordnung gesperrt ist. Dieselbe Aktie kann in mehreren Fonds und direkt in einem Depot vorkommen. Eine Korrektur gilt für alle diese Bestände.

## Über die Zuordnung entscheiden
Vergleichen Sie ISIN und Kotierung. Unter **Beobachtungen** sehen Sie die Quelle, den Datensatz und die Bezeichnung des Anbieters. Verschiedene Anbieter können ein Unternehmen unterschiedlich einordnen. Prüfen Sie bei einem systematischen Übersetzungsfehler zuerst die [Zuordnung der Sektorschlüssel]({{% relref "/admindata/adminonly/lookthrough" %}}).

Bei der automatischen Wahl haben FinanceDatabase und das Aktienprofil von Eulerpool Vorrang vor den Angaben in einer Bestandsdatei. Anschliessend berücksichtigt GT Yahoo. Es stehen nur die aktivierten Quellen zur Verfügung. Eine manuelle Entscheidung hat Vorrang vor allen Quellen.

Markieren Sie die Aktie und wählen Sie **Sektor festlegen**. Bestätigen Sie den angezeigten Sektor oder wählen Sie einen anderen und geben Sie eine Begründung ein. Um zur automatischen Zuordnung zurückzukehren, leeren Sie die Sektorauswahl und begründen Sie die Änderung. GT berechnet die betroffenen Profile neu.

## Gesperrte Zuordnungen
Unter **Gesperrte Kotierungen** stehen Börse und Ticker, wenn die Kennungen nicht eindeutig zusammenpassen. **Zusammenführung gesperrt** weist auf einen Widerspruch zwischen zwei Aktienidentitäten hin. Prüfen Sie die vollständigen Kennungen einschliesslich der Aktienklasse. Ein gleiches Kürzel an zwei Börsen reicht für die Zusammenführung nicht aus. Eine Sektorwahl allein hebt eine solche Sperre nicht auf.

Beide Aktien einer gesperrten Zusammenführung stehen in der Liste. **Partner der Zusammenführung** nennt jeweils die andere. Meist widerspricht eine manuelle Entscheidung der einen Aktie jener der anderen. Ziehen Sie den falschen manuellen Sektor oder [Unternehmensschlüssel]({{% relref "/admindata/adminonly/lookthrough/sectorcompany" %}}) zurück und wählen Sie bei einer der beiden Aktien **Zusammenführung erneut versuchen**. GT berechnet anschliessend die Fonds, Kotierungen und Stellvertreter neu, die diese Aktie halten. Gehören die beiden Aktien gemäss den Quellen nicht mehr zusammen, hebt GT die Sperre auf.

Namen und Sektorangaben aus privaten Bestandsdateien bleiben beim jeweiligen Fonds. Sie erzeugen keine öffentlichen Beobachtungen.

## Unternehmensschlüssel
In dieser Liste können Sie den Unternehmensschlüssel nur für Aktien mit einem Konflikt bearbeiten. Öffnen Sie den Reiter [Unternehmensschlüssel]({{% relref "/admindata/adminonly/lookthrough/sectorcompany" %}}), um auch andere Aktien und Anleihenemittenten zu suchen und demselben Unternehmen zuzuordnen.
