---
title: "Sektorzuordnung des Wertpapiers"
date: 2026-12-21T12:00:00+01:00
draft: false
weight: 28
archetype: "default"
---
Markieren Sie das Wertpapier beispielsweise in einer Watchlist und wählen Sie im Kontextmenü **Sektorzuordnung des Wertpapiers**. Unter **Veröffentlichtes Profil** finden Sie die Gewichte, mit denen GT die [Sektorallokation]({{% relref "/reportportfolio/sectorallocation" %}}) berechnet. **Grösste Positionen** zeigt die wichtigsten bekannten Aktien des Fonds. Bei einer zusammengefassten Sektorverteilung kann eine Aufteilung vorliegen, ohne dass einzelne Aktien bekannt sind.

## Stand und Herkunft prüfen
Der Stichtag beschreibt den Bestand. **Abgerufen** zeigt, wann GT die Angaben erhalten hat. **Berechnet** kann neuer sein, etwa nach einer Korrektur des Sektors einer Aktie. Unter **Letzter Versuch je Quelle** sehen Sie auch fehlgeschlagene Abfragen. Das letzte brauchbare Profil bleibt bei einem Fehler erhalten. Bei einem Stellvertreter sehen Sie sowohl das Referenzwertpapier als auch dessen Quelle. Stammt der Sektor einer Aktie von einer anderen [GTNet-Instanz]({{% relref "/admindata/gtnet" %}}#sektor--und-durchblickdaten), zeigt **GTNet-Peer** den Gegenpart und **Herkunft** die Quelle, aus der er den Sektor hat. Dasselbe gilt für das veröffentlichte Profil eines Fonds, dessen Zusammensetzung von einem Gegenpart stammt. Wurde der Gegenpart gelöscht, fehlt seine Angabe.

Auch bei bekannter ISIN kann der Sektor fehlen. GT stuft ein Profil als «Teilweise ausgewertet» ein, wenn mehr als 15 % des Bruttogewichts ungeklärt sind. Prüfen Sie bei «Replikation unbestätigt», ob der ausgewiesene Bestand tatsächlich den Index abbildet.

## Welche ETF-Herausgeber Einzelpositionen liefern
Für die Unternehmen und Länder im [Durchblick]({{% relref "/reportportfolio/lookthrough" %}}) braucht GT die Einzelpositionen eines Fonds. GT bezieht sie direkt beim Herausgeber des ETF. Den Herausgeber erkennt GT am **Produkt Hyperlink** des Wertpapiers, sofern dieser auf die Produktseite des Herausgebers zeigt. Ein Link auf eine allgemeine Kursseite, etwa von SIX oder fundinfo, genügt nicht. In diesem Fall kann ein Administrator die [Emittentenreferenz]({{% relref "/admindata/adminonly/lookthrough/sectorreplication" %}}) angeben. Zudem muss ein Administrator die Quelle des Herausgebers in den [Datenquellen]({{% relref "/admindata/adminonly/lookthrough" %}}) einschalten.

| Herausgeber | Einzelpositionen |
|---|---|
| iShares | Ja, über das Schweizer Angebot von iShares. Der Fonds muss dort geführt sein. |
| Xtrackers, auch frühere db x-trackers | Ja. Bei einem Swap-Fonds verwendet GT den gehaltenen Ersatzkorb nicht. |
| Amundi, auch frühere Lyxor-Fonds | Ja. Bei einem Swap-Fonds verwendet GT den gehaltenen Ersatzkorb nicht. |
| Invesco | Für Aktien- und Anleihefonds nur UCITS-Fonds (US-Aktienfonds wie der Invesco QQQ Trust werden nicht abgerufen). Für US-Rohstoff-Futures-ETFs (etwa Invesco DB Commodity Index Tracking Fund) ruft GT die Rohstoff-Futures-Bestände ab. |
| SPDR (State Street) | US-Fonds wie der SPDR S&P 500 ETF Trust über den US-Ticker. UCITS-Fonds über Ticker und Börsenkürzel am Ende des Produktlinks, etwa `zprr-gy`. Die Datei nennt keine Nachbildungsart; soll ein UCITS-Fonds als Referenzwertpapier dienen, setzen Sie die Nachbildung auf physisch. |
| VanEck | Ja. |
| L&G | Ja, die Quelle ist jedoch standardmässig ausgeschaltet. Für Rohstoff-ETFs von L&G liest GT zudem die Index-Gruppen- und Top-10-Rohstoffgewichte, auch bei synthetischer Nachbildung. |
| UBS | Nein. UBS weist automatische Abfragen ab. |
| Vanguard | Nein. Vanguard veröffentlicht frei zugänglich nur die zehn grössten Positionen. |
| ProShares | Nein. Diese Fonds halten Swaps und Futures statt der Aktien des Index. |
| Weitere wie Global X, First Trust, Franklin Templeton, HANetf, J.P. Morgan oder Ossiam | Nein, für sie gibt es keine Anbindung. |

Ohne Einzelpositionen zeigt GT in der Sektorallokation oft trotzdem eine zusammengefasste Sektorverteilung von Yahoo. Im Durchblick erscheint ein solcher Fonds jedoch ohne Unternehmen und ohne Länder. Gold- und andere Rohstoff-ETFs enthalten keine Unternehmen, die GT zuordnen könnte; ihre Aufteilung in Rohstoffgruppen und Einzelrohstoffe zeigt die Sektorzuordnung unter **Rohstoffgewichte** sowie das Register **Rohstoffe** im [Durchblick]({{% relref "/reportportfolio/lookthrough" %}}#rohstoffe). Für Rohstoff-ETFs und -ETCs nutzt GT neben L&G und Invesco US — sofern aktiviert — die Stammdatenquellen **SIX**, **justETF** und optional **extraETF**.

### Nicht unterstützten ETF über einen Stellvertreter abbilden
Für einen ETF ohne Anbindung hilft oft ein ETF auf denselben Index von einem unterstützten Herausgeber. Erfassen Sie diesen ETF als Wertpapier mit dem Produkt Hyperlink seines Herausgebers. Sie müssen ihn nicht besitzen. Öffnen Sie danach die Sektorzuordnung des nicht unterstützten ETF und wählen Sie **Stellvertreter wählen**. GT übernimmt beim nächsten Laden der Sektordaten die Zusammensetzung des Stellvertreters. Beispielsweise kann der UBS ETF (CH) – SMIM die Zusammensetzung des iShares SMIM ETF (CH) verwenden, denn beide bilden den SMIM ab.

Der Stellvertreter muss den Hebelfaktor 1 haben, und seine Replikation muss als physisch bestätigt sein. Bei öffentlichen Wertpapieren wählt ein Administrator den Stellvertreter. Weitere Bedingungen finden Sie unter [Stellvertreter und Emittent]({{% relref "/admindata/adminonly/lookthrough/sectorreplication#stellvertreter-und-emittent" %}}). Bilden die beiden Fonds nicht genau denselben Index ab, etwa ein FTSE- und ein MSCI-Index für Schwellenländer, ist die übernommene Zusammensetzung nur eine Näherung.

## Produktlink, den der Emittent nicht mehr kennt
Schliesst oder fusioniert ein Herausgeber einen Fonds oder verschiebt er dessen Seite, findet er das Produkt unter dem **Produkt Hyperlink** nicht mehr. Scheitern zwei Abfragen nacheinander auf diese Weise, erhält der Ersteller des Wertpapiers die Nachricht «Produktlink eines Fonds vom Emittenten nicht mehr gefunden», bei einem privaten Wertpapier dessen Besitzer. Standardmässig kommt sie intern und per E-Mail; ein Lauf fasst alle betroffenen Fonds eines Benutzers in einer Nachricht zusammen. Zugleich erscheint der Fonds unter [Instrumentdefekte]({{% relref "/watchlistinstrument/instrumentdefects" %}}) mit der Ursache **Produktlink defekt**.

Bis zur Korrektur zeigt der Durchblick die zuletzt bekannten Bestände des Fonds. Sie haben drei Möglichkeiten: Sie korrigieren den Produkt Hyperlink im Wertpapier, Sie bitten einen Administrator um eine [Emittentenreferenz]({{% relref "/admindata/adminonly/lookthrough/sectorreplication" %}}), oder Sie wählen einen [Stellvertreter](#nicht-unterstützten-etf-über-einen-stellvertreter-abbilden). Ein vorübergehender Ausfall des Herausgebers, eine geänderte Datei oder eine Emittentenreferenz lösen keine Nachricht aus. Liefert der Herausgeber wieder Bestände über den Link, verschwindet der Defekt von selbst.

## Eigene Angaben erfassen
Für öffentliche Wertpapiere entscheidet ein Administrator. Bei **Sektor festlegen** gilt die Wahl für alle Kotierungen derselben Aktie und alle Fonds, die diese Aktie enthalten. Für ein privates Wertpapier können Sie mit Schreibzugriff im eigenen Mandanten selbst Angaben erfassen. GT sendet keine privaten Kennungen an Datenanbieter.

Wählen Sie **Manuelle Verteilung**, wenn Sie nur die Anteile der Sektoren kennen. Geben Sie Prozentwerte für das ganze Wertpapier ein. Leere Felder zählen als null. Auch mit negativen Anteilen muss die Summe 100 % sein. Für eine private Einzelaktie können Sie beispielsweise einen einzigen Sektor mit 100 % erfassen.

Bei einer direkt gehaltenen Anleihe wählen Sie unter **Sektor festlegen** genau eine Kategorie. Kennt der Anbieter die Branche des Unternehmens nicht, wählen Sie **Unternehmen ohne Branchenangabe**. Bei einer Wandelanleihe stehen die Wirtschaftssektoren und diese Unternehmenskategorie zur Wahl. Für andere direkt gehaltene Anleihen können Sie zusätzlich **Staaten** oder **Staatsnahe Emittenten** wählen. Bei der manuellen Verteilung eines Mischfonds richtet sich die Auswahl nach dem Anlageteil. Für den Aktienanteil entfallen alle drei Anleihekategorien.

Bei einem Wertpapier der Anlageklasse **Rohstoffe** (einschliesslich physischer Direktanlagen wie Goldbarren) wählen Sie **Rohstoffverteilung bearbeiten**. In jeder Zeile wählen Sie zuerst die **Rohstoffgruppe** und danach den passenden **Einzelrohstoff** (oder **Übrige** für einen Gruppen-Rest; bei **Nicht-Rohstoffe / Sicherheiten** und **Nicht klassifiziert** gilt fest **Übrige**). Die Prozentwerte müssen 100 % ergeben, mindestens eine wirtschaftliche Rohstoffgruppe mit Gewicht ungleich null enthalten und mit einer Begründung bis 255 Zeichen versehen sein. Der Import von Bestandsdateien und die sektorale Verteilung stehen für Rohstoffe nicht zur Verfügung.

### Bestandsdatei importieren
Wenn Sie die Zusammensetzung eines Fonds kennen, wählen Sie **Bestandsdatei importieren**. Verwenden Sie eine UTF-8-Datei mit Semikolon als Trennzeichen. Übernehmen Sie die Kopfzeile genau. Das folgende Beispiel zeigt zwei fiktive Positionen.

```csv
as_of;isin;exchange;ticker;name;weight;asset_class;sector
2026-10-30;CH0000000114;;;Beispiel A;62.5;EQUITY;TECHNOLOGY
2026-10-30;CH0000000122;;;Beispiel B;37.5;EQUITY;HEALTH_CARE
```

Alle Zeilen müssen denselben Stichtag enthalten. Geben Sie die Gewichte in Prozent mit Dezimalpunkt ein. GT akzeptiert eine vollständige Liste mit einer Summe von 99 bis 101 % und gleicht die Rundungsdifferenz aus. Eine Liste nur der grössten Positionen eignet sich dafür nicht.

Verwenden Sie möglichst die ISIN. Bei öffentlichen Fonds können Sie stattdessen den Börsencode (MIC) und den vollständigen Ticker eintragen. Für private Dateien verknüpft GT Aktien ausschliesslich über die ISIN. Ein privater Name und ein ersatzweise eingetragener Sektor bleiben beim Fonds. Ist der Sektor der Aktie bereits bekannt, hat er Vorrang.

Die Datei verwendet die [Schlüssel der Quelle «Bestandsdatei»]({{% relref "/admindata/adminonly/lookthrough" %}}). Die Standardwerte sind `EQUITY` für Aktien, `BOND` für Anleihen, `CONVERTIBLE_BOND` für Wandelanleihen, `NON_EQUITY` für andere Anlagen und `FUND` für enthaltene Fonds. Enthaltene Fonds bleiben unaufgeteilt. Der Sektor darf leer sein. Prüfen Sie bei einer Fehlermeldung die angegebene Zeile. Die bisherige Zusammensetzung bleibt erhalten.

Bei Anleihen ohne ISIN ist der Name erforderlich. Für Anleihen und Wandelanleihen können Sie in der Spalte `sector` neben einer Branche auch `SOVEREIGN` für Staaten, `GOVERNMENT_RELATED` für staatsnahe Emittenten oder `CORPORATE_UNSPECIFIED` für Unternehmen ohne Branchenangabe eintragen. Bei Aktien weist GT diese drei Angaben zurück.

Unter **Importlimiten** sehen Sie die Grenzen je Datei und Mandant sowie den Tagesverbrauch. Jede Eingabezeile zählt, auch wenn GT doppelte Positionen zusammenfasst. Für Importe und manuelle Verteilungen ist eine Begründung mit höchstens 255 Zeichen erforderlich.

## Angaben ändern oder entfernen
Automatische Abfragen überschreiben weder eine manuelle Verteilung noch eine importierte Datei. Nach einer Änderung der Identität prüfen Sie die Zuordnung und wählen gegebenenfalls **Manuelles Profil bestätigen**. Mit **Manuelles Profil entfernen** geben Sie die automatische Ermittlung wieder frei. Solange kein neues Profil vorliegt, bleibt die Position «Nicht klassifiziert». Bei einem gehebelten oder abgeleiteten Produkt prüfen Sie die [Wahl eines Stellvertreters]({{% relref "/admindata/adminonly/lookthrough/sectorreplication" %}}).

Der persönliche Datenexport enthält die manuellen Sektor- und Rohstoffverteilungen, importierten Bestände und zugehörigen Aktien der erfassten Wertpapiere sowie Entscheidungen zur Replikation, Emittenten-Referenz und zum Stellvertreter. Fehlt das Ziel im Export, müssen Sie es nach der Wiederherstellung neu wählen. Automatisch geladene Profile und Abrufversuche werden nicht übertragen. Bei der Kontolöschung verschwinden die privaten Daten. Gemeinsam genutzte Zuordnungen bleiben ohne Verweis auf das gelöschte Benutzerkonto bestehen.
