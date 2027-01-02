---
title: "Durchblick - Sektorschlüssel"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 80
aliases: ["/admindata/sectormapping/"]
archetype: "default"
---
Wenn im Bericht ein grosser Anteil «Nicht klassifiziert» bleibt, öffnen Sie **Administrative Daten** → **Nur Admin** → **Durchblick** → **Zuordnung der Sektorschlüssel**. Prüfen Sie zuerst die nicht zugeordneten Schlüssel mit hohem Gewicht. Die Anzahl betroffener Wertpapiere, Unternehmen und die Beispiele helfen Ihnen, die Bedeutung zu klären.

## Einen Schlüssel zuordnen
Markieren Sie eine Zeile und wählen Sie **Schlüssel zuordnen**. Die Zuordnung gilt für die Kombination aus Quelle, Datensatz und Anbieterschlüssel. Ein Anbieter kann beispielsweise in einem Datensatz «Financial Services» und in einem anderen «financial_services» liefern.

| Datensatz | Passendes Ziel |
|---|---|
| Börse (`exchange`) | Vierstelliger MIC der Börse. Zusammen mit dem Ticker identifiziert er die Kotierung. |
| Anlageklasse (`assetClass`) | Aktie, Anleihe, Wandelanleihe, andere Anlage oder enthaltener Fonds. |
| Land (`country`) | Wählen Sie das Land für die Schreibweise des Anbieters. Die Zuordnung gilt für Aktien und Anleihen dieser Quelle. |
| Anleihen (`bondSector`) | Wirtschaftssektor des Unternehmens oder passende Emittentenkategorie. |
| Rohstoffgruppe (`commodityGroup`) | Wirtschaftliche Rohstoffgruppe, **Nicht-Rohstoffe / Sicherheiten** oder **Nicht klassifiziert**. |
| Einzelrohstoff (`commodityType`) | Konkreter Einzelrohstoff (ohne **Übrige**). |
| Sektorangabe | Passender Wirtschaftssektor. Geben Sie auch die Taxonomie des Anbieters an, soweit bekannt. |

Lassen Sie mehrdeutige Angaben offen. Nach einer Sektorzuordnung wertet GT gespeicherte Beobachtungen neu aus. Bei einer Börse oder Anlageklasse merkt GT die betroffenen Fonds für einen erneuten Abruf vor. Rohstoffschlüssel normalisiert GT auf Kleinschreibung und merkt beim Speichern alle betroffenen Rohstoffwertpapiere dieser Quelle für einen Neuabruf vor. Prüfen Sie danach [Sektorkonflikte]({{% relref "/admindata/adminonly/lookthrough/sectorconflict" %}}) und [unbestätigte Replikationen]({{% relref "/admindata/adminonly/lookthrough/sectorreplication" %}}).

### Länder und Anleihen zuordnen
Bei Anleihen zeigt GT unbekannte Ländernamen mit dem Gewicht der betroffenen Positionen an. Nach der Zuordnung liest GT die betroffenen Fonds beim nächsten Abruf neu ein. Leere Felder, Striche sowie «Supranational» und «European Union» erzeugen keinen offenen Ländereintrag. Ohne eigene Zuordnung bleibt das Land bei diesen Institutionen offen.

Bei iShares stehen «Agency» und «Public Sector Collateralized» für **Staatsnahe Emittenten**. «Corporates» und «Industrial» bezeichnen **Unternehmen ohne Branchenangabe**. Die Sammelbezeichnung «Industrial» reicht für eine Zuordnung zur Industrie nicht aus.

Private Verbriefungen wie «Mortgage Collateralized», «CMBS», «Hybrid Collateralized», «Covered Other», «Whole Business», «Stranded Cost Utility» und «Other» haben keine Vorgabe. Lassen Sie den Schlüssel offen, solange der Emittententyp unklar ist. Wählen Sie einen Wirtschaftssektor wie **Finanzen**, zählt GT die Position als Unternehmensanleihe.

## Datenquellen der Installation
Die Sektorfunktion ist standardmässig aktiv. Mit `gt.use.sector=false` blenden Sie die Ansichten aus und deaktivieren die Verarbeitung. Diese Servereinstellung gilt nach einem Neustart. Welche Quellen GT abfragt, wählen Sie in den [globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}) mit `gt.sector.sources`. Seit GT 0.41.1 sind nach der Installation `derived`, `findb`, `yahoo`, `ishares`, `xtrackers`, `spdr`, `invesco`, `vaneck`, `amundi` und `six` ausgewählt. Die Quelle `landg` gehört nicht dazu, siehe [L&G einschalten](#landg-einschalten). Ein Update stellt eine Installation auf diese Auswahl um, wenn dort noch die frühere Vorgabe `derived,yahoo` steht. Jede andere Auswahl bleibt unverändert. Eine Änderung wirkt sofort. Ohne Auswahl stellt GT keine Anbieteranfragen. Lokale Berechnungen und [Dateiimporte]({{% relref "/watchlistinstrument/sectorpanel" %}}) bleiben möglich.

Prüfen Sie für jede ausgewählte externe Quelle, auch für die Vorgabe, ob die Bedingungen des Anbieters den automatisierten Abruf, die Speicherung und die Anzeige für alle Mandanten Ihrer Installation erlauben. GT liefert keine Lizenz für die Weitergabe von Anbieterdaten. Die Sektornamen sind allgemeine Wirtschaftssektoren. Bei der Installation werden keine fertigen Klassifikationen einzelner Unternehmen mitgeliefert.

| Quelle | Abruf und gespeicherte Angaben | Sichtbarkeit, Export und Weitergabe |
|---|---|---|
| `derived` | GT leitet die Zuordnung lokal aus der Anlageklasse oder einem verknüpften Wertpapier ab. Ein Stellvertreter kann auch Einzelpositionen liefern. | Sichtbar für Leser des Wertpapiers. Nur die Entscheidung für den Stellvertreter kann im persönlichen Export enthalten sein. |
| `yahoo` | GT fragt über das Symbol Aktienprofile und zusammengefasste Fondssektoren ab. Der Aktienanteil bestimmt den Bezug zum Gesamtfonds. Die zehn grössten Titel werden nicht als Bestand gespeichert. | Öffentliche Profile sind für alle Mandanten sichtbar. Kein Export des automatischen Profils. |
| `findb` | GT lädt Aktienlisten von FinanceDatabase über GitHub und speichert die CSV-Dateien unter `gt.sector.findb.dir`. Ein Stand belegt bis zu rund 110 MB, je nach benötigten Börsen. Nach dem Laden eines neuen Stands löscht GT den alten. Die Zuordnung erfolgt lokal nach ISIN oder Kotierung. Keine Fondsbestände. | Zuordnungen öffentlicher Aktien gelten für alle Mandanten. Die CSV-Dateien bleiben auf dem Server. |
| `eulerpool` | Abruf über die ISIN. Dafür muss ein [Verbindungs-API-Key]({{% relref "/admindata/connectorapikey" %}}) hinterlegt sein, ohne Schlüssel lehnt Eulerpool die Anfragen ab. GT prüft Aktienprofile, Fondsbestände und zusammengefasste Sektoren separat. Bei geeigneten Beständen speichert GT die identifizierten Aktien mit Gewicht. | Öffentliche Profile und grösste Positionen sind mandantenübergreifend sichtbar. Kein Export der automatisch abgerufenen Fondsbestände. |
| `ishares` | GT ruft bei BlackRock über die Produktnummer die Positionen und die Replikationsart ab. Identifizierte Aktien werden mit Gewicht gespeichert. | Alle Mandanten sehen das öffentliche Profil und die grössten Positionen. Kein Export der automatisch abgerufenen Fondsbestände. |
| `xtrackers` | GT liest die Bestandsdatei von DWS über die Fonds-ISIN und speichert identifizierte Aktien mit Gewicht. Bei Swap-Fonds kann die Datei den Ersatzkorb enthalten. | Alle Mandanten sehen das öffentliche Profil und die grössten Positionen. Kein Export der automatisch abgerufenen Fondsbestände. |
| `spdr` | GT liest die Bestandsdatei von State Street für US-Fonds über den Ticker, für UCITS-Fonds über Ticker und Börsenkürzel. Nur identifizierbare Aktien werden mit Gewicht gespeichert. Ein Ticker ohne Börse reicht dafür allein nicht aus. | Alle Mandanten sehen das öffentliche Profil und die grössten Positionen. Kein Export der automatisch abgerufenen Fondsbestände. |
| `invesco` | GT ruft bei Invesco über die Fonds-ISIN die Positionen und die Replikationsart eines UCITS-Fonds ab. Ein Produktlink auf eine Seite von Invesco genügt; GT verwendet dann die ISIN des Wertpapiers. Identifizierte Aktien werden mit Gewicht gespeichert. Für US-Rohstoff-Futures-ETFs (US-ISIN) ruft GT zusätzlich die Rohstoff-Futures-Bestände ab und verbucht den nicht in Futures gebundenen Rest als **Nicht-Rohstoffe / Sicherheiten**. US-Aktienfonds von Invesco werden nicht abgerufen. | Alle Mandanten sehen das öffentliche Profil und die grössten Positionen. Kein Export der automatisch abgerufenen Fondsbestände. |
| `vaneck` | GT ruft bei VanEck über den Fonds-Ticker die Positionen und die Produktstruktur ab. Der Ticker stammt aus dem Produktlink oder der Emittenten-Referenz. GT akzeptiert die Antwort nur, wenn das Domizil des Fonds zum Land der ISIN passt. Identifizierte Aktien werden mit Gewicht gespeichert. | Alle Mandanten sehen das öffentliche Profil und die grössten Positionen. Kein Export der automatisch abgerufenen Fondsbestände. |
| `amundi` | GT ruft bei Amundi über die Fonds-ISIN die Positionen und die Replikationsmethode ab, auch für frühere Lyxor-Fonds. Ein Produktlink auf eine Seite von Amundi oder Lyxor genügt; GT verwendet dann die ISIN des Wertpapiers. Identifizierte Aktien werden mit Gewicht gespeichert. Bei Swap-Fonds enthält die Liste den Ersatzkorb und wird nicht veröffentlicht. | Alle Mandanten sehen das öffentliche Profil und die grössten Positionen. Kein Export der automatisch abgerufenen Fondsbestände. |
| `landg` | GT ruft die Bestände eines UCITS-ETF von L&G über die ISIN der Anteilsklasse ab und speichert die identifizierten Aktien mit ihren Gewichten. Der nicht durch Positionen abgedeckte Baranteil bleibt als Rest stehen. Für Rohstoff-ETFs von L&G liest GT zudem die Index-Gruppengewichte und die grössten Einzelrohstoffe samt Stichtag — auch bei synthetischer Nachbildung. | Alle Mandanten sehen das öffentliche Profil und die grössten Positionen. Kein Export der automatisch abgerufenen Fondsbestände. |
| `six` | GT liest bei SIX Swiss Exchange über die ISIN die Stammdaten von Rohstoff-ETFs und -ETCs (Basiswert und Replikationsart, ohne Stichtag). | Öffentliche Profile sind für alle Mandanten sichtbar. Kein Export des automatischen Profils. |
| `just_etf` | GT liest bei justETF über eine europäische ISIN den Anlageschwerpunkt von Rohstoff-ETFs und -ETCs (ohne Stichtag). | Öffentliche Profile sind für alle Mandanten sichtbar. Kein Export des automatischen Profils. |
| `gtnet` | GT fragt verbundene Instanzen nach Sektor, Land und Name von Aktien, die keine eigene Quelle einordnen kann, und nach der Zusammensetzung öffentlicher Fonds. Rohstofffonds werden nicht ausgetauscht. | Zuordnungen öffentlicher Aktien und Profile öffentlicher Fonds gelten für alle Mandanten. Kein Export und keine Weitergabe an andere Instanzen. |
| `extra_etf` | Optionale Quelle (inoffizielle Website-Schnittstelle): GT liest über eine europäische ISIN Rohstofftyp, Rohstoffklasse und Replikationsart von Rohstoff-ETFs und -ETCs (ohne Stichtag). | Öffentliche Profile sind für alle Mandanten sichtbar. Kein Export des automatischen Profils. |

### Welche Quellen einschalten? {#quellen-einschalten}
Für Aktien und Fonds reicht die Vorgabe meistens aus. Eine weitere Quelle lohnt sich, wenn Ihnen bestimmte Angaben fehlen:

- **SIX** (`six`, in der Vorgabe enthalten) nennt den Basiswert von Rohstoff-ETFs und -ETCs, die an der SIX Swiss Exchange kotiert sind. So ordnet GT zum Beispiel Schweizer Gold-, Silber- und Platin-ETFs dem richtigen Rohstoff zu.
- **justETF** (`just_etf`) ergänzt europäische Rohstoff-ETFs und -ETCs, die nicht an der SIX kotiert sind. Bei Energie nennt justETF nur die Rohstoffgruppe, nicht den einzelnen Rohstoff.
- **extraETF** (`extra_etf`) liefert ähnliche Angaben wie SIX und justETF über eine inoffizielle Schnittstelle. Neben diesen beiden bringt die Quelle selten etwas Zusätzliches.
- **Eulerpool** (`eulerpool`) kann Einzelpositionen zu Fonds liefern, deren Anbieter GT nicht direkt abfragt. Prüfen Sie das Ergebnis zuerst an einigen Fonds: GT zieht eine Liste von Einzelpositionen den zusammengefassten Sektoren von Yahoo auch dann vor, wenn die Liste unvollständig ist. Die Sektorverteilung kann dadurch ungenauer werden. Ausserdem haben diese Daten keinen Stichtag.

SIX, justETF und extraETF wirken nur auf Rohstoff-ETFs und -ETCs. Die Sektoren von Aktien und Aktienfonds verändern sie nicht. Breit gestreute Rohstofffonds bleiben auch mit diesen Quellen meist **Nicht klassifiziert**, weil keine davon die Gewichte der einzelnen Rohstoffe nennt.

Eine neu eingeschaltete Quelle fragt GT beim nächsten Lauf ab, siehe [Aktualisierung und Fehler](#aktualisierung-und-fehler).

### L&G einschalten {#landg-einschalten}
L&G ist als einzige Quelle eines Fondsanbieters standardmässig ausgeschaltet. GT schaltet sie auch bei einem Update nicht ein. Um sie zu nutzen, wählen Sie als Administrator in den [globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}) bei `gt.sector.sources` zusätzlich **landg** aus. GT ruft danach die Produktseiten mit dem Profil eines Finanzberaters in der Schweiz ab. Prüfen Sie vor der Aktivierung, ob Sie dieses Profil für qualifizierte Anleger verwenden dürfen und ob Ihre Nutzung einschliesslich der Anzeige für alle Mandanten durch die Bedingungen für den Eigengebrauch gedeckt ist.

### Weitergabe und Export
Über GTNet gibt GT Sektordaten nur weiter, wenn Sie es [erlauben](#sektordaten-über-gtnet). Die Originaldateien der Fondsanbieter werden nicht weitergegeben. Bei einem selbst importierten Bestand sind die zugehörigen Aktien und Kotierungen im persönlichen Export enthalten. Private Kennungen lösen keine Anfrage bei einem Anbieter aus.

### Sektordaten über GTNet
Mit **GTNet-Peer** (`gtnet`) in `gt.sector.sources` bezieht Ihre Installation fehlende Sektoren von anderen [GTNet-Instanzen]({{% relref "/admindata/gtnet" %}}#sektor--und-durchblickdaten). Dazu muss mit mindestens einem Gegenpart der Austausch der **Sektor- und Durchblickdaten** vereinbart sein. GT fragt zuerst FinanceDatabase und Eulerpool, danach die Gegenparts und erst für den Rest Yahoo, sofern diese Quellen eingeschaltet sind. Der Sektor eines Gegenparts gilt nur, solange keine eigene Quelle einen Sektor kennt. In den [Sektorkonflikten]({{% relref "/admindata/adminonly/lookthrough/sectorconflict" %}}) zählt er weder als Bestätigung noch als Widerspruch, denn der Gegenpart kann dieselbe Quelle verwendet haben.

Auch die Zusammensetzung von Fonds kommt so von anderen Instanzen. Einzelpositionen eines Gegenparts verwendet GT nur, wenn keine eigene Quelle verwertbare liefert, aber vor jeder bloss zusammengefassten Sektorverteilung. Wegen des [Ablaufs]({{% relref "/admindata/gtnet" %}}#sektor--und-durchblickdaten) erfahren die Gegenparts die ISIN aller fälligen öffentlichen Fonds. Die Sektoren der enthaltenen Aktien stammen aus Ihrer Installation. Kennt GT einen Anleihensemittenten nur von einem Gegenpart, erscheint er im [Durchblick]({{% relref "/reportportfolio/lookthrough" %}}) mit seinem Schlüssel, zum Beispiel `C:912828`, bis eine eigene Quelle den Namen liefert.

Mit der Servereinstellung `gt.sector.gtnet.max.rows` begrenzen Sie die Anzahl Aktien und Emittenten einer Zusammensetzung. Die Vorgabe ist 10000. Grössere Zusammensetzungen gibt GT nicht weiter und nimmt sie auch nicht an. Eine Änderung gilt nach einem Neustart.

Welche Angaben Ihre Installation weitergibt, bestimmen Sie in den [globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}) mit `gt.sector.gtnet.share.sources`. Die Vorgabe ist `ishares,xtrackers,spdr,invesco,vaneck,amundi,landg,findb`. GT prüft Sektor, Land und Name einzeln: Stammt etwa der Sektor einer Aktie von Yahoo und das Land von FinanceDatabase, gibt GT nur das Land weiter. Bei einem Fonds entscheidet die Quelle seines Profils. Prüfen Sie, ob die Bedingungen des Anbieters die Weitergabe erlauben, und entfernen Sie andernfalls die Quelle. Mit `manual` geben Sie auch die von einem Administrator festgelegten Sektoren weiter, mit `holdings_file` die Angaben aus importierten Bestandsdateien, jedoch keine Namen aus diesen Dateien. Ohne Auswahl gibt GT keine Angaben weiter. Eine Änderung wirkt sofort.

Kennt ein Gegenpart mit einer neueren Version einen Sektor, den Ihre Version nicht führt, erscheint er als nicht zugeordneter Schlüssel der Quelle **GTNet-Peer**.

## Aktualisierung und Fehler
Der Auftrag **Sektorprofile aktualisieren und Aktien aus Direktanlagen und Fonds klassifizieren** läuft standardmässig sonntags um 04:43 UTC. Er berücksichtigt aktive Titel in Watchlists und Transaktionen sowie benötigte Stellvertreter. Bei einer Neuinstallation lädt der erste Lauf, etwa zehn Minuten nach dem ersten Start, zusätzlich alle mitgelieferten Titel, auch wenn sie noch in keiner Watchlist stehen. Titel, die als [Instrument ohne Kursdaten]({{% relref "/basedata/bankruptsecurity" %}}#abfragen-die-entfallen) markiert sind, lässt er aus. Mit `gt.sector.load.cron=-` schalten Sie den Zeitplan ab. Ein manueller Auftrag und **Jetzt aktualisieren** bleiben möglich.

In den globalen Einstellungen geben Sie die Abstände in Kalendertagen vor.

| Einstellung | Standard | Gilt für |
|---|---:|---|
| `gt.sector.refresh.fund.holdings.days` | 7 | Fonds mit Einzelpositionen |
| `gt.sector.refresh.fund.other.days` | 30 | Übrige Fonds und Produkte mit Emittentenrisiko |
| `gt.sector.refresh.equity.days` | 180 | Aktien |

Ein Intervall bestimmt die Fälligkeit beim nächsten Lauf. Pro Lauf fragt GT standardmässig höchstens 500 Aktien über das Netz ab (`gt.sector.classify.max.per.run`). Anfragen an GTNet-Instanzen zählen nicht dazu, sie belasten das [tägliche Abfragelimit]({{% relref "/admindata/gtnet/requestlimits" %}}) des Gegenparts. Schlägt eine Abfrage fehl, bleibt die letzte Antwort der Quelle erhalten. Bei einem abgelehnten hinterlegten Zugangsschlüssel stoppt GT die betreffende Quelle für diesen Lauf. Bei L&G stoppt GT den Abruf auch dann für den restlichen Lauf, wenn das Fondsportal den Zugriff verweigert (HTTP 401 oder 403). Im Aufgabenmonitor erscheint ein Fehler, wenn eine Quelle ihren Schlüssel ablehnt oder alle verwertbaren Anfragen fehlschlagen. Nicht erreichbare GTNet-Instanzen führen zu keinem Fehler. Prüfen Sie beim Wertpapier **Letzter Versuch je Quelle**. «Nicht gefunden» betrifft die Identifikation, «Unzureichende Daten» die Berechenbarkeit der Gewichte. Bei «Datenstruktur geändert» muss der Anschluss geprüft werden. «Überholt» bedeutet, dass sich das Wertpapier oder seine Einstellungen während des Abrufs geändert haben.

## Schwellenwerte und Limiten
Die Servereinstellung `gt.sector.dominant.min` bestimmt den Mindestanteil für den dominanten Sektor (Standard 0,5). Nach 120 Tagen gelten datierte Sektordaten im Bericht als veraltet. Diese Dauer ändern Sie in den globalen Einstellungen mit `gt.sector.max.age.days`.

| Servereinstellung | Standard |
|---|---:|
| `gt.sector.file.max.bytes` | 20 MiB pro Datei |
| `gt.sector.file.max.unzipped.bytes` | 100 MiB pro entpackter Excel-Datei |
| `gt.sector.holdings.file.max.rows` | 5’000 Positionen je Datei |
| `gt.sector.holdings.file.max.new.issues` | 2’000 neue Aktienidentitäten je Import |
| `gt.sector.holdings.tenant.max.rows` | 20’000 Positionen aller privaten Fonds je Mandant |

Für private Wertpapiere gelten zusätzlich die täglichen Benutzerlimiten. Die Vorgaben sind 10’000 importierte Zeilen und 50 gespeicherte Verteilungen. Die aktuell gültigen Werte zeigt die Sektorzuordnung unter **Importlimiten**.

Nach dem Import eines persönlichen Datenexports in eine leere Installation gelten die mitgelieferten Zuordnungen der Anbieterschlüssel und die Standardlimiten für Sektordaten. Prüfen Sie bei Bedarf Ihre eigenen Zuordnungen und abweichenden Tageslimiten und richten Sie diese erneut ein.
