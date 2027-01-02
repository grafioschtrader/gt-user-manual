---
title: "Unbestätigte Replikation"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 30
aliases: ["/admindata/sectorreplication/"]
archetype: "default"
---
Öffnen Sie **Administrative Daten** → **Nur Admin** → **Durchblick** → **Unbestätigte Replikation**. Die Liste enthält öffentliche Fonds mit veröffentlichten Einzelpositionen, deren Replikationsart noch offen ist. Oben stehen die Fonds mit dem höchsten gehaltenen Marktwert über alle Mandanten. Die Einschätzung anhand des Namens ist ein Hinweis. Prüfen Sie die Produktunterlagen des Emittenten.

## Physisch oder synthetisch?
Bei einem physischen Fonds bilden die gehaltenen Titel die Anlage ab. Ein synthetischer Fonds kann einen anderen Korb als Sicherheit halten und die Rendite des Index über einen Swap beziehen. Der Ersatzkorb würde ein falsches Bild der Sektoren vermitteln.

```mermaid
graph TD
  A["Produktunterlagen prüfen"] --> B{"Hebelfaktor gleich 1?"}
  B -->|Nein| P["Ungehebelten physischen Stellvertreter wählen"]
  B -->|Ja| C{"Replikation"}
  C -->|Physisch| D["Eigene Bestände verwenden"]
  C -->|Synthetisch| E{"Anbieter beschreibt die Indexanteile?"}
  C -->|Unbekannt| F["Kennzeichnung beibehalten"]
  E -->|Ja| G["Quelle der Sektorverteilung bestätigen"]
  E -->|Nein| P
```

Wählen Sie **Replikation festlegen**. Solange «Unbekannt» gilt, zeigt GT verfügbare Bestände mit dem Hinweis «Replikation unbestätigt». Bei «Synthetisch» verwirft GT den eigenen Bestand — mit Ausnahme der Anlageklasse **Rohstoffe**, denn synthetische Rohstoff-ETFs (wie der L&G All Commodities UCITS ETF) liefern ihre Rohstoff-Indexaufschlüsselung direkt und behalten ihr veröffentlichtes Rohstoffprofil auch bei bestätigter synthetischer Replikation. Entfernen Sie für andere Anlageklassen eine selbst importierte Bestandsdatei zuvor. Eine zusammengefasste Verteilung von Eulerpool oder Yahoo dürfen Sie als **Quelle der Sektorverteilung** auswählen, wenn diese den abgebildeten Markt beschreibt.

## Stellvertreter und Emittent
Öffnen Sie die [Sektorzuordnung des Wertpapiers]({{% relref "/watchlistinstrument/sectorpanel" %}}) und wählen Sie **Stellvertreter wählen**. Suchen Sie ein zugängliches, als physisch bestätigtes Wertpapier auf denselben Index mit Hebelfaktor 1. Für Wertpapiere der Anlageklasse **Rohstoffe** gilt eine eigene Regel: Alle Glieder der Kette müssen zur Anlageklasse **Rohstoffe** gehören, das Endziel benötigt ein eigenes veröffentlichtes Rohstoffprofil mit mindestens 50 % Abdeckung durch wirtschaftliche Rohstoffgruppen — unabhängig davon, ob es physisch oder synthetisch repliziert. Zwischenstufen dürfen auch ein Rohstoff-CFD oder ein abgeleitetes Rohstoffinstrument sein (beispielsweise ein abgeleitetes Gold-Instrument über einen Gold-CFD auf einen physischen Gold-ETF). Ein öffentliches Wertpapier darf nur ein öffentliches Ziel verwenden. Entfernen Sie ein bestehendes manuelles Profil vor der Wahl. Fehlt eine nutzbare Zusammensetzung, bleibt der Anteil «Nicht klassifiziert».

GT verwendet die Gewichte des Stellvertreters und wendet den Hebel des gehaltenen Produkts einmal an. Kontrollieren Sie besonders bei Short-Produkten das Vorzeichen. Mit Faktor 1 zeigt GT eine positive Beteiligung. Bei einem einfach abgeleiteten Wertpapier mit direkter 1:1-Verknüpfung kann GT die Referenz selbst bestimmen.

Erkennt GT den Anbieter anhand des Produktlinks nicht, können Sie unter **Emittenten-Referenz** die iShares-Produktnummer, die Fonds-ISIN von Xtrackers, den US-Ticker von SPDR oder bei einem UCITS-Fonds Ticker und Börsenkürzel wie `ZPRR GY`, die ISIN eines UCITS-Fonds von Invesco (bei Rohstoff-ETFs auch eine US-ISIN), den Fonds-Ticker von VanEck oder die ISIN eines Amundi-Fonds angeben. Bei VanEck unterscheidet sich der Ticker eines irischen UCITS-Fonds oft vom Handelssymbol, zum Beispiel `UCTSMH` für den VanEck Semiconductor UCITS ETF. GT erstellt die Abrufadresse aus dieser Kennung. Aktivieren Sie dazu die passende [Datenquelle]({{% relref "/admindata/adminonly/lookthrough" %}}).

Für einen UCITS-ETF von L&G genügt ein Produktlink zu L&G oder LGIM, wenn beim Wertpapier die ISIN der Anteilsklasse hinterlegt ist. Andernfalls geben Sie diese ISIN als **Emittenten-Referenz** an. GT übernimmt die Replikationsart von der Produktseite. Fehlt sie, bleibt die Replikation unbestätigt. Bei synthetischen Aktien- oder Anleihefonds veröffentlicht GT den eigenen Korb nicht; bei synthetischen Rohstoff-ETFs wie dem L&G All Commodities UCITS ETF liest und veröffentlicht GT dagegen direkt die Index-Rohstoffgewichte. Die Quelle `landg` ist in `gt.sector.sources` standardmässig deaktiviert, siehe [L&G einschalten]({{% relref "/admindata/adminonly/lookthrough#landg-einschalten" %}}). Der Abruf verwendet das Profil eines Finanzberaters in der Schweiz.
