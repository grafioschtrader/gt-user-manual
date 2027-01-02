---
title: "Durchblick"
date: 2026-12-23T16:00:00+01:00
draft: false
weight: 41
archetype: "default"
---
Welche Unternehmen stecken in Ihren Fonds, und wie stark hängt Ihr Vermögen an einem einzelnen Unternehmen? Öffnen Sie **Durchblick** beim Mandanten oder bei einem Portfolio. Das Register **Sektoren** zeigt die [Sektorallokation]({{% relref "/reportportfolio/sectorallocation" %}}). **Unternehmen** schaut durch Ihre Fonds hindurch auf die einzelnen Aktien und Anleiheemittenten. **Länder** gruppiert die Anlagen nach Marktklasse und Emittentenland. **Anleihen** gliedert festverzinsliche Anlagen und Wandelanleihen nach Emittententyp, Marktklasse sowie Lokal- und Hartwährung. **Rohstoffe** schlüsselt Rohstoffanlagen zweistufig in Rohstoffgruppen und Einzelrohstoffe auf. **Überschneidung** zeigt, wie stark sich Ihre Fonds gegenseitig überdecken. Wählen Sie jeweils **Bis Datum** und klicken Sie auf **Übernehmen**. Verkaufte Positionen haben am Stichtag keinen Wert und erscheinen deshalb nicht. Alle Beträge stehen in der Hauptwährung. Wie das [Diagramm]({{% relref "/reportportfolio/sectorallocation#diagramm" %}}) positive und negative Beträge darstellt, beschreibt die Sektorallokation. Markieren Sie eine Zeile mit einem Wertpapier, etwa einen Fonds oder eine Position unter einem Unternehmen, Land oder Emittententyp, öffnet **Produkt Hyperlink** im Kontextmenü die Produktseite des Wertpapiers und **[Sektorzuordnung des Wertpapiers]({{% relref "/watchlistinstrument/sectorpanel" %}})...** seine Sektorzuordnung, etwa um ein Referenzwertpapier zu wählen. Haben Sie dort etwas geändert, liest GT das Register nach dem Schliessen mit dem übernommenen Stichtag neu.

## Unternehmen
Sie halten die Aktie A direkt für 1’000 CHF. ETF 1 für 6’000 CHF enthält A zu 5 %, ETF 2 für 3’000 CHF enthält A zu 8 %. Auf den Konten liegen 1’000 CHF.

| Spalte | Wert |
|---|---:|
| Direkt | 1’000 CHF |
| Über Fonds | 540 CHF |
| Betrag | 1’540 CHF |
| Anteil % mit Liquidität | 14,0 % |
| Anteil % ohne Liquidität | 15,4 % |

Hier ist **Mit Liquidität** bereits gesetzt, denn ein Unternehmen wird als Anteil am ganzen Vermögen betrachtet. Klappen Sie eine Zeile auf: Sie sehen die direkte Position und jeden Fonds mit seinem Wert, dem Hebel, dem Gewicht des Unternehmens im Fonds und dem daraus folgenden Betrag. Die Reihenfolge, in der die Bestände der Fonds geladen wurden, ändert nichts am Ergebnis.

### Unternehmen und Börsennotierung
Ein Unternehmen kann mehrere Aktiengattungen haben, etwa Alphabet mit den Aktien A und C. Bei ISIN aus den USA und Kanada fasst GT solche Gattungen über den gemeinsamen Emittententeil der ISIN automatisch zusammen. Die Zeile heisst dann **Unternehmen**. Beim Aufklappen erscheint jede ISIN mit ihrem eigenen Sektor. **Gemischte Sektoren** zeigt an, dass diese Sektoren voneinander abweichen. Andere Gruppierungen legt der Administrator mit einem [Unternehmensschlüssel]({{% relref "/admindata/adminonly/lookthrough/sectorcompany" %}}) fest. Ohne Gruppierung steht jede Aktiengattung in einer eigenen Zeile mit der Bezeichnung **Börsennotierung**. Die Kennzahl «Grösstes Unternehmen» behauptet dann nicht mehr, als GT tatsächlich weiss.

### Anleiheemittenten
Halten mehrere Fonds Anleihen desselben Emittenten, fasst GT die identifizierten Beträge je Anlageklasse zusammen. Mit einem gemeinsamen Unternehmensschlüssel können Sie auch die Aktien und Anleihen eines Unternehmens zusammen betrachten.

Wählen Sie **Total je Unternehmen**. Falls Zuordnungen fehlen, sehen Sie unter **Emittenten ohne Unternehmenszuordnung** die Anzahl und den Gesamtbetrag der Anleiheemittenten, die noch keiner Firma zugeordnet sind. Dazu zählen auch Unternehmen ohne Branchenangabe und Emittenten mit unbekanntem Typ. Staaten und staatsnahe Emittenten bleiben bei dieser Kennzahl ausser Betracht.

### Rang und Netto-Short
Einen **Rang** erhalten nur Unternehmen mit einem positiven Betrag. Ein Unternehmen mit negativem Betrag, etwa über einen inversen Fonds, steht unterhalb der übrigen Unternehmen und ist mit **Netto-Short** markiert.

### Die Zeilen nach den Unternehmen
Nach den Unternehmen folgen die Teile des Vermögens, die keinem Unternehmen zugeordnet sind. Alle Zeilen zusammen ergeben die **Gesamtsumme** in der Fusszeile.

Die Liste ist auf mehrere Seiten verteilt. Über den Spalten filtern Sie nach Name und ISIN oder wählen Anlageklasse, Zeilenart, Sektor und Land aus. Die Fusszeile zeigt auch bei einem Filter die Gesamtsumme aller Zeilen.

- **Nicht aufgeschlüsselt** ist der Teil eines Fonds mit Aktien oder Anleiheemittenten, die GT nicht kennt. Ein Fonds ohne bekannte Zusammensetzung steht ganz in dieser Zeile.
- **Sonstige Anlagen** umfasst Rohstoffe und Barmittel innerhalb der Fonds.
- **Hebelausgleich** ist bei gehebelten und inversen Produkten die rechnerische Differenz zum Wert der Position, wie in der [Sektorallokation]({{% relref "/reportportfolio/sectorallocation" %}}#hebel-und-negative-beträge).
- **Ausserhalb der Klassifikation** nimmt CFD und Forex mit ihrem Kontowert auf.
- **Barmittel** sind die Kontosalden, sofern **Mit Liquidität** gesetzt ist.
- **Private Position** ist ein privates Wertpapier im direkten Bestand. **Nicht identifiziert** ist eine direkt gehaltene Aktie, die GT keinem Unternehmen zuordnen kann.

```mermaid
graph LR
  F[Fonds mit Hebel] --> U[Bekannte Unternehmen und Emittenten]
  F --> R[Nicht aufgeschlüsselt]
  F --> N[Sonstige Anlagen]
  F --> H[Hebelausgleich]
```

Unter der Tabelle stehen die **Gehaltenen Fonds** mit genau dieser Aufteilung: **Engagement** ist der Wert mal Hebel, **Identifiziert** der Teil mit bekannten Unternehmen und **Identifizierter Anteil** dessen Anteil an der Zusammensetzung. Diese Beträge sind in den Zeilen oben schon enthalten und werden nicht ein zweites Mal gezählt.

### Kennzahlen
Über der Tabelle stehen die **Anzahl Unternehmen**, der Anteil der **Zehn grössten Unternehmen**, das **Grösste Unternehmen** mit seinem Anteil und der Zahl seiner Quellen sowie der **Grösste Sektor**. Die Anteile beziehen sich auf dieselbe Gesamtsumme wie die Tabelle. GT rechnet sie nicht auf den bekannten Teil hoch. **Abdeckung nach Sektor** und **Abdeckung durch identifizierte Unternehmen** zeigen, wie viel davon GT kennt. Eine zusammengefasste Sektorverteilung eines Anbieters erhöht nur die erste Abdeckung. Eine Aktie mit bekannter ISIN, aber ohne Sektor gilt hier als identifiziert. In der Sektorallokation erscheint sie unter **Nicht klassifiziert**.

{{% callout style="info" title="Noch keine Einzelpositionen" %}}
Mit den vorgegebenen Datenquellen liefert keine Quelle die Einzelpositionen eines Fonds. Die Sektoren können dann gut gefüllt sein, während **Unternehmen** nur Ihre direkt gehaltenen Aktien und die Fonds als **Nicht aufgeschlüsselt** zeigt. GT weist darauf mit einem Hinweis hin. Importieren Sie die Bestände eines Fonds in der [Sektorzuordnung des Wertpapiers]({{% relref "/watchlistinstrument/sectorpanel" %}}#bestandsdatei-importieren), oder lassen Sie den Administrator eine [Datenquelle für Fondspositionen]({{% relref "/admindata/adminonly/lookthrough" %}}#datenquellen-der-installation) aktivieren.
{{% /callout %}}

## Länder

Unter jeder Anlageklasse stehen die **Industrieländer**, **Schwellenländer**, **Grenzmärkte** und die Länder ohne Einstufung. Eine fett gedruckte Zeile zeigt den Nettobetrag der Gruppe und ihre Anteile am Gesamtwert und an der Anlageklasse. Die Fusszeile zählt jeden Betrag einmal. Beim Sortieren bleiben die Länder in ihrer Gruppe. Klappen Sie eine Länderzeile auf, um die direkten Positionen und die beteiligten Fonds zu sehen.

Massgebend ist das Land des Emittenten. Liegt nur das Risikoland vor, zeigt **Davon Risikoland** den entsprechenden Betrag. So zählt Hongkong mit der Voreinstellung auch in einem Schwellenländerfonds zu den Industrieländern. **Nicht eingestuft** bedeutet, dass das Land bekannt ist und die [Marktklasse]({{% relref "/admindata/adminonly/lookthrough/sectormarketclass" %}}) fehlt. **Unbekanntes Land** steht ausserhalb der Marktklassen.

Im **Kacheldiagramm** und im **Sonnendiagramm** wählen Sie innerhalb der Anlageklasse die Marktklasse und danach das Land. Abschlusszeilen wie **Unbekanntes Land** bleiben direkt unter der Anlageklasse.

## Anleihen

Das Register **Anleihen** betrachtet ausschliesslich die Anleiheklassen (festverzinsliche Wertpapiere und Wandelanleihen) ohne Barmittel auf Konten. Innerhalb jeder Anlageklasse gruppiert GT die identifizierten Anleiheemittenten zuerst nach **Emittententyp** (**Staaten**, **Staatsnahe Emittenten**, **Unternehmen** und **Unbekannt**) und darunter nach der [Marktklasse]({{% relref "/admindata/adminonly/lookthrough/sectormarketclass" %}}) des Emittentenlands (**Industrieländer**, **Schwellenländer**, **Grenzmärkte** oder **Nicht eingestuft**). Eine fett gedruckte Zeile fasst jeden Emittententyp zusammen; die Fusszeile zählt jeden Betrag nur einmal und schliesst auf die Summe der Anleiheklassen. Klappen Sie eine Zeile auf, sehen Sie die beteiligten Fonds und direkt gehaltenen Anleihen.

Nach den Emittentengruppen folgen die Abschlusszeilen, damit jede Anlageklasse exakt mit dem übrigen Durchblick übereinstimmt: **Keine Anleihen** sammelt Aktienanteile innerhalb einer Anleiheklasse, **Nicht aufgeschlüsselt** den nicht einzeln identifizierten Teil von Fonds, **Sonstige Anlagen** Kasse oder Derivate im Fonds, **Private Position** und **Nicht identifiziert** direkte Anleihen ohne zugeordneten Emittenten sowie **Hebelausgleich** bei gehebelten Produkten. Übersteigt ein sehr breiter Anleihefonds die maximale Zahl erfasster Emittenten pro Fonds (`gt.sector.holdings.file.max.rows`, Standard 5’000), bleiben die übrigen Emittenten in den Sektorgewichten erhalten, erscheinen im Durchblick jedoch unter **Nicht aufgeschlüsselt** ohne Aufteilung nach Emittententyp oder Währung.

Über der Tabelle zeigen **Anleiheemittenten mit bekanntem Emittententyp** und **Anleiheemittenten mit bekannter Marktklasse** die jeweilige Abdeckung bezogen auf das Bruttoengagement der identifizierten Anleihegruppen (ohne Abschlusszeilen). Im **Kacheldiagramm** und **Sonnendiagramm** folgen auf die Anlageklasse der Emittententyp und die Marktklasse; Abschlusszeilen stehen direkt unter der Anlageklasse und der **Hebelausgleich** im Hinweis unter dem Diagramm.

### Lokalwährung und Hartwährung

Für jede Anleihegruppe und jede Zwischensumme je Emittententyp teilt GT den **Betrag** in der Hauptwährung auf **Lokalwährung**, **Hartwährung** und **Unbekannte Währung** auf. Bei direkt gehaltenen Anleihen vergleicht GT die Währung des Wertpapiers mit der Landeswährung des Emittentenlands. Bei Fonds zählt niemals die Anteilsklassenwährung des Fonds, sondern ausschliesslich die Stückelungswährung der einzelnen Anleihen aus der Bestandsdatei. So lassen sich etwa Schwellenländer-Staatsanleihen in Lokalwährung klar von in USD denominierten Schwellenländeranleihen unterscheiden.

{{% callout style="info" title="Grenzen der Währungszuordnung" %}}
Die Währungsaufteilung hängt von den gelieferten Bestandsdaten und den Standardwährungen der Länder ab:

- **Fondsquellen und Bestandsdateien**: Derzeit liefert nur iShares die Währung einzelner Anleihepositionen. Anleihen aus anderen Fondsquellen sowie aus hochgeladenen Bestandsdateien (die keine Währungsspalte führen) erscheinen unter **Unbekannte Währung**.
- **Landeswährung**: GT ermittelt die Lokalwährung aus der offiziellen Landeswährung des Emittentenlands ohne manuelle Ausnahmeliste. Emittenten des Euroraums zählen EUR als Lokalwährung. Länder, deren offizielle Währung der US-Dollar ist (etwa Ecuador, Britische Jungferninseln oder Timor-Leste), zählen USD als Lokalwährung; bei Panama und El Salvador gelten USD-Anleihen dagegen als Hartwährung, da dort eigene ISO-Landeswährungen hinterlegt sind.
- **Supranationale Emittenten**: Supranationale Institutionen und die Europäische Union haben keinen Ländercode. Sie stehen unter **Staatsnahe Emittenten** mit der Marktklasse **Nicht eingestuft**, und ihr Betrag bleibt unter **Unbekannte Währung**.
{{% /callout %}}

## Rohstoffe

Das Register **Rohstoffe** betrachtet ausschliesslich offene Positionen der Anlageklasse **Rohstoffe** ohne Barmittel auf Konten. Im Register **Sektoren** bleiben Rohstoffinstrumente unverändert unter **Andere Anlagen**, damit physische Güter und Unternehmensbranchen klar getrennt bleiben.

GT gliedert Rohstoffanlagen zweistufig in fünf wirtschaftliche **Rohstoffgruppen** (**Edelmetalle**, **Energie**, **Industriemetalle**, **Landwirtschaft** und **Viehwirtschaft**) sowie 26 konkrete **Einzelrohstoffe** (wie Gold, Silber, WTI-Rohöl, Brent-Rohöl, Erdgas, Kupfer, Aluminium, Mais, Weizen oder Sojabohnen). Veröffentlicht ein Fonds alle Rohstoffgruppen vollständig, nennt aber nur seine grössten Einzelrohstoffe namentlich, weist GT die bekannten Einzelrohstoffe aus und schliesst den verbleibenden Anteil genau innerhalb der jeweiligen Gruppe als Restzeile (beispielsweise **Übrige Edelmetalle** oder **Übrige Energierohstoffe**). Mit der Option **Nur Rohstoffgruppen** wechseln Sie von der Detailansicht mit fett gedruckten Gruppenzwischensummen und **Anteil an Gruppe %** zu einer flachen Übersicht der Rohstoffgruppen. Klappen Sie eine Zeile auf, sehen Sie die beteiligten Wertpapiere mit Kontowert, Hebel, Engagement, Gewicht und Betrag.

Nach den wirtschaftlichen Rohstoffgruppen folgen die Abschlusszeilen, damit die Tabelle exakt auf die **Gesamtsumme** in der Fusszeile schliesst: **Nicht-Rohstoffe / Sicherheiten** (etwa Bargeld- oder Geldmarktsicherheiten in Futures-Fonds), **Nicht klassifiziert**, **Hebelausgleich** bei gehebelten Produkten sowie **Ausserhalb der Klassifikation**. Über der Tabelle zeigen **Rohstoffgruppen**, **Einzelrohstoffe** und — sofern vorhanden — **Nicht-Rohstoffe / Sicherheiten** die Bruttoabdeckung vor Saldierung, sodass Short-Positionen die Deckungskennzahlen nicht verzerren.

Im **Kacheldiagramm** und **Sonnendiagramm** bohren Sie in der Detailansicht von **Rohstoffe** über die Rohstoffgruppe bis zum Einzelrohstoff (bei aktivierter Option **Nur Rohstoffgruppen** einstufig auf die Gruppen). Abschlusszeilen stehen direkt auf der ersten Ebene, der **Hebelausgleich** im Hinweis unter dem Diagramm. Das **Balkendiagramm** ordnet alle Blätter absteigend nach Betrag.

{{% callout style="info" title="Grenzen der Rohstoffaufteilung" %}}
- **Nur zwei Datenquellen eingeschaltet**: Von den Rohstoffquellen sind nach der Installation `invesco` für die US-Rohstoff-Futures-ETFs von Invesco und `six` für die an der SIX Swiss Exchange kotierten Rohstoff-ETFs und -ETCs eingeschaltet. Solange der Administrator keine weiteren [Rohstoffquellen]({{% relref "/admindata/adminonly/lookthrough" %}}#quellen-einschalten) wie `just_etf` oder `landg` einschaltet, erscheinen die übrigen Rohstoffinstrumente unter **Nicht klassifiziert**. Davon ausgenommen sind manuell gepflegte Verteilungen und deren Stellvertreter.
- **Breite Körbe und US-Edelmetall-ETFs**: Synthetische Multi-Rohstoff-Fonds ohne frei zugängliche Index-Aufschlüsselung, Long/Short-Rohstoffstrategien, US-Futures-Fonds ohne ausgewiesene Rohstoff-Futures sowie in den USA kotierte physische Edelmetall-ETFs liefern automatisch höchstens ihre Rohstoffgruppe oder bleiben unklassifiziert. Für diese Instrumente erfassen Sie in der [Sektorzuordnung des Wertpapiers]({{% relref "/watchlistinstrument/sectorpanel" %}}) eine manuelle Rohstoffverteilung oder wählen einen Stellvertreter.
- **Top-N-Aufschlüsselung**: Anbieter wie L&G veröffentlichen die Rohstoffgruppen vollständig, aber nur die rund zehn grössten Einzelrohstoffe namentlich; der verbleibende Anteil erscheint als Gruppen-Rest (etwa **Übrige Agrarrohstoffe**).
- **Undatierte Stammdaten**: Angaben von SIX, justETF und extraETF sowie manuelle und abgeleitete Profile tragen keinen Stichtag und erscheinen deshalb in den Hinweisen unter **Sektordaten ohne Datum oder veraltet**.
- **Zusammengefasste Kontrakte und Nischenrohstoffe**: Eng verwandte Kontrakte werden zusammengefasst (Sojabohnen, Sojaöl und Sojaschrot unter **Sojabohnen**; alle Weizensorten unter **Weizen**; Henry Hub und TTF unter **Erdgas**; Lebend- und Mastrind unter **Rind**). Rohstoffe ausserhalb der 26 Typen (etwa Lithium, Kobalt, Ethanol oder CO₂-Zertifikate) bleiben ohne Administrator-Zuordnung unklassifiziert.
- **Mischfonds**: Rohstoffbeimischungen innerhalb von Mischfonds werden nicht in das Register **Rohstoffe** herausgelöst.
{{% /callout %}}

## Überschneidung
Zwei Fonds überschneiden sich in dem Umfang, in dem sie dieselben Unternehmen halten. Für jedes gemeinsame Unternehmen zählt GT das kleinere der beiden Gewichte und addiert diese Werte. Hält Fonds A Apple zu 5 % und Microsoft zu 3 %, Fonds B Apple zu 4 % und Microsoft zu 6 %, beträgt die Überschneidung 4 % plus 3 %, also 7 %.

Die Matrix zeigt die **Überschneidung nach Unternehmen** für jedes Paar Ihrer Fonds mit bekannter Zusammensetzung. Auf der Diagonalen steht der identifizierte Anteil des Fonds selbst. Mehr kann er mit keinem anderen Fonds gemeinsam haben. Die Liste darunter führt jedes Paar mit seinem **Status** auf. **Obergrenze** ist der kleinere identifizierte Anteil der beiden Fonds. **Überschneidung nach Aktiengattung** zählt nur gleiche Aktiengattungen: Hält ein Fonds Alphabet A und der andere Alphabet C, überschneiden sie sich nach Unternehmen vollständig, nach Aktiengattung aber nicht. Klappen Sie ein Paar auf, um die fünf grössten gemeinsamen Unternehmen mit ihrem Gewicht in jedem Fonds zu sehen.

GT misst die Überschneidung an der Zusammensetzung vor dem Hebel des Produkts. Der Hebel eines Produkts ändert die Überschneidung deshalb nicht. Hat ein Fonds negative Gewichte in seiner Zusammensetzung, lautet der Status **Nicht vergleichbar**. Kennt GT von einem der beiden Fonds keine einzige Position, lautet er **Keine vergleichbaren Daten**. In beiden Fällen bleibt die Zelle der Matrix leer. Eine leere Zelle bedeutet also nicht, dass sich die Fonds nicht überschneiden.

{{% callout style="info" title="Zurückliegender Stichtag" %}}
Bestände, Kurse und Wechselkurse beziehen sich auf den Stichtag. GT verwendet dazu die aktuell veröffentlichte Zusammensetzung der Fonds und die aktuelle Zuordnung der Unternehmen.
{{% /callout %}}
