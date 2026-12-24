---
title: "Unternehmensschlüssel"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
Unter **Administrative Daten** → **Nur Admin** → **Durchblick** → **Unternehmensschlüssel** finden Sie Aktien und Anleihenemittenten auch dann, wenn kein [Sektorkonflikt]({{% relref "/admindata/adminonly/lookthrough/sectorconflict" %}}) vorliegt.

## Ein Unternehmen suchen
Geben Sie mindestens zwei Zeichen ein und wählen Sie **Suchen**. Sie können nach dem Anfang der ISIN, des Emittentenschlüssels oder des Unternehmensschlüssels suchen oder einen Teil des Namens eingeben. GT zeigt bis zu 50 Treffer für Aktien und bis zu 50 für Anleihenemittenten. Zu jedem Treffer sehen Sie auch die weiteren Einträge mit demselben Unternehmensschlüssel.

## Einträge zusammenfassen oder trennen
Ein Unternehmen kann mehrere Aktiengattungen haben, etwa Alphabet mit den Aktien A und C. Der Unternehmensschlüssel fasst sie zusammen, sodass der [Durchblick]({{% relref "/reportportfolio/lookthrough" %}}) das Unternehmen in einer einzigen Zeile zeigt. Bei ISIN aus den USA und Kanada schlägt GT den Emittententeil der ISIN, die Stellen 3 bis 8, als Schlüssel vor. Die Spalte **Herkunft des Unternehmensschlüssels** zeigt dann «CUSIP-Emittent». Ein Schlüssel ändert keine Sektorgewichte.

Markieren Sie eine Aktie oder einen Anleihenemittenten und wählen Sie **Unternehmensschlüssel festlegen**. Geben Sie für alle Einträge desselben Unternehmens denselben Schlüssel ein. Er besteht aus höchstens 20 Buchstaben, Ziffern, Punkten, Unterstrichen oder Bindestrichen. GT speichert ihn in Grossbuchstaben. Fasst der Vorschlag Einträge verschiedener Unternehmen zusammen, lösen Sie den falschen Eintrag mit **Vom Unternehmen trennen** heraus. Für beide Entscheidungen ist eine Begründung erforderlich. Die Herkunft lautet danach «Manuell» oder «Manuell getrennt». Eine automatische Änderung des Vorschlags überschreibt sie nicht. Mit **Manuellen Unternehmensschlüssel zurückziehen** gilt wieder der Vorschlag von GT.
