---
title: "Sektorallokation"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 42
archetype: "default"
---
Wie viel Ihres Vermögens steckt in Technologieaktien, wenn Sie neben einzelnen Aktien auch Fonds halten? Öffnen Sie beim Mandanten oder bei einem Portfolio den [Durchblick]({{% relref "/reportportfolio/lookthrough" %}}) und darin das Register **Sektoren**. Wählen Sie den Stichtag und klappen Sie eine Sektorzeile auf. Für jedes Wertpapier sehen Sie, mit welchem Gewicht es zum Betrag in der Hauptwährung beiträgt. Markieren Sie ein Wertpapier, öffnet **Produkt Hyperlink** im Kontextmenü seine Produktseite und **Sektorzuordnung des Wertpapiers...** seine Sektorzuordnung.

## Ein Fonds in mehreren Sektoren
Sie halten eine Technologieaktie für 1’000 CHF und einen Fonds für 4’000 CHF. Der Fonds besteht zu 25 % aus Technologieaktien, zu 60 % aus Gesundheitsaktien und zu 15 % aus Staatsanleihen. Auf den Konten liegen weitere 500 CHF.

| Zeile | Betrag | Ohne Liquidität | Mit Liquidität |
|---|---:|---:|---:|
| Technologie | 2’000 CHF | 40 % | 36,36 % |
| Gesundheit | 2’400 CHF | 48 % | 43,64 % |
| Staaten | 600 CHF | 12 % | 10,91 % |
| Barmittel | 500 CHF | – | 9,09 % |
| **Total** | | **5’000 CHF** | **5’500 CHF** |

Aktivieren Sie **Mit Liquidität**, um die Kontosalden einzubeziehen. Die Beiträge der Wertpapiere bleiben gleich. Barmittel und Rohstoffe im Fonds zählen zu **Sonstige Anlagen**. **Nicht klassifiziert** zeigt, für welchen Anteil die Angaben fehlen. GT verteilt diese Lücke nicht auf die bekannten Sektoren.

Für eine gröbere Übersicht fasst **Makrogruppen** die elf Wirtschaftssektoren in «Zyklisch», «Konjunktursensitiv» und «Defensiv» zusammen. Die Änderung wirkt nach **Übernehmen**.

## Anleihen nach Emittent
Die 600 CHF im Beispiel stehen auch mit **Makrogruppen** unter **Staaten**. Für Anleihen von Gemeinden, staatlich garantierten Emittenten oder supranationalen Institutionen gibt es die eigene Zeile **Staatsnahe Emittenten**.

Bei Unternehmensanleihen zählt die Branche des Emittenten. Die Anleihe einer Bank erscheint beispielsweise unter **Finanzen**. Meldet der Anbieter lediglich eine Unternehmensanleihe, erscheint sie unter **Unternehmen ohne Branchenangabe**. Diese Zeile bleibt wie die beiden staatlichen Kategorien auch bei der Zusammenfassung nach Makrogruppen sichtbar.

## Wann ein Fonds als Ganzes zählt
Wählen Sie im [Depotbericht]({{% relref "/reportportfolio/securityaccountreport" %}}) **Dominanter Sektor**, wenn Sie jede Position nur einmal sehen möchten. Das geht auch für ein einzelnes Depot. Der eindeutig grösste Anteil muss standardmässig mindestens die Hälfte aller absoluten Gewichte erreichen. Im Beispiel stehen die ganzen 4’000 CHF unter «Gesundheit». Bei Gleichstand oder einem zu kleinen grössten Anteil erscheint «Diversifiziert». Ohne Profil erscheint «Nicht klassifiziert».

## Wie vollständig sind die Angaben?
**Mit Wirtschaftssektor** zeigt den Anteil der elf Wirtschaftssektoren an den absoluten Beiträgen vor der Verrechnung. GT weist Staaten, staatsnahe Emittenten und Unternehmen ohne Branchenangabe mit eigenen Prozentwerten aus. Im Beispiel sind 88 % einem Wirtschaftssektor zugeordnet und 12 % entfallen auf Staaten. «Davon Sektor der Aktie» und «Davon Schätzung nach Anlageklasse» beziehen sich auf den Teil mit Wirtschaftssektor. Eine Verteilung des Anbieters kann einen Fonds aufteilen, obwohl seine einzelnen Aktien unbekannt sind. Bei einem Immobilienfonds kann die Anlageklasse als Schätzung dienen.

Die Hinweise unter der Tabelle nennen betroffene Positionen und Beträge. Prüfen Sie bei veralteten oder undatierten Daten, unbestätigter Replikation oder einer ausstehenden Bestätigung die [Sektorzuordnung des Wertpapiers]({{% relref "/watchlistinstrument/sectorpanel" %}}). Fehlt ein Kurs oder Wechselkurs, geht die Position mit null in die Berechnung ein.

{{% callout style="info" title="Zurückliegender Stichtag" %}}
Bestände, Kurse und Wechselkurse beziehen sich auf den Stichtag. GT verwendet dazu die aktuell veröffentlichte Sektorzuordnung und Fondszusammensetzung. Eine spätere Änderung kann daher auch die Aufteilung eines früheren Bestands ändern.
{{% /callout %}}

## Hebel und negative Beträge
Bei einem inversen Fonds im Wert von 1’000 CHF mit Hebel −1 ergeben die Sektorbeiträge zusammen −1’000 CHF. Der **Hebelausgleich** von +2’000 CHF bringt das Total wieder auf 1’000 CHF. Er ist eine rechnerische Differenz. CFD und Forex gehen mit ihrem Kontowert einmal in **Ausserhalb der Klassifikation** ein. Anteile können negativ sein oder über 100 % liegen. Bei einem Total von null oder weniger zeigt GT nur die Beträge.

## Diagramm
**Zeige Diagramm** stellt die Verteilung unter der Tabelle dar. Unter **Diagrammtyp** wählen Sie **Kacheldiagramm**, **Sonnendiagramm** oder **Balkendiagramm**. GT merkt sich die Wahl. Dasselbe Diagramm gibt es auch in den Registern **Unternehmen** und **Länder** des Durchblicks.

Jede Kachel zeigt den Nettobetrag einer Zeile. Halten Sie eine Aktie und zugleich einen Short-CFD auf dieselbe Aktie, verrechnet GT beide in derselben Kachel. Da eine Kachel keine negative Fläche haben kann, zeigen Kachel- und Sonnendiagramm immer nur eine Seite, zuerst die positiven Beträge. Gibt es negative Beträge, etwa durch einen inversen Fonds, einen Short-CFD oder einen CFD mit Verlust, erscheint das Häkchen **Negative Seite zeigen**. Damit wechseln Sie zu den negativen Beträgen und wieder zurück. Die Fläche einer Kachel entspricht dem Betrag ohne Vorzeichen, die Beschriftung zeigt den Betrag mit Vorzeichen und seinen Anteil am Total. Oben im Diagramm stehen die Summe der gezeigten Seite und das Nettototal, zum Beispiel «Positive Seite 900 CHF · Netto 1’000 CHF». Hat eine Seite keine Beträge, erscheint der Hinweis «Auf dieser Seite gibt es keine Position.»

Der **Hebelausgleich** gehört zu keiner Seite. Als rechnerische Differenz würde er als Kachel die Position überdecken, die ihn verursacht. Unter dem Diagramm steht deshalb nur ein Hinweis wie «Nicht dargestellt: Hebelausgleich 400 CHF». Das **Balkendiagramm** zeigt alle Zeilen mit beiden Vorzeichen, den Hebelausgleich eingeschlossen.

Mit **Makrogruppen** fasst GT die Sektoren zusammen, bevor es verrechnet. Eine Short-Position in Energie und eine Long-Position in Technologie fallen dann beide unter «Konjunktursensitiv», und die negative Kachel kann verschwinden. Im Diagramm der Unternehmen erscheinen auf jeder Seite die 15 grössten Unternehmen einzeln und der Rest unter «Übrige Unternehmen».
