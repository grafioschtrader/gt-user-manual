---
title: "Aus Portfolio Performance importieren"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 45
archetype: "default"
---
{{% callout style="warning" icon="fa fa-wrench" title="Experimentell – nicht mit realen Portfolios getestet" %}}
Der Import aus Portfolio Performance, Ghostfolio und Parqet wurde vollständig von KI-Agenten erstellt und bisher nicht mit realen Portfolios getestet. Die Entwickler von Grafioschtrader besitzen selbst keine realen Portfolios in diesen Portfolio-Trackern und möchten den Arbeitsaufwand für den Datenimport aus anderen Portfolio-Trackern möglichst gering halten. Eine abschliessende Umsetzung und Korrektur realer Sonderfälle ist daher nur mit Unterstützung über einen GitHub Pull Request oder ein GitHub Issue mit der Zurverfügungstellung anonymisierter Exportdaten möglich.
{{% /callout %}}
Mit diesem Import übertragen Sie Konten, Depots, Buchungen und Watchlisten aus Portfolio Performance (PP) nach Grafioschtrader. Derselbe Ablauf liest auch die Exporte von [Ghostfolio](#ghostfolio-importieren) und [Parqet](#parqet-importieren). **Jeder Import legt neue Portfolios an.** Wenn Sie dieselbe Datei zweimal importieren, erhalten Sie die Portfolios und Buchungen doppelt.

Der Import richtet sich an Benutzer, die ihre Anlagen bisher in PP führen und mit der ganzen Buchungsgeschichte zu GT wechseln oder ihre Daten zusätzlich in GT auswerten möchten. Statt jedes Konto, jedes Depot und jede Buchung von Hand zu erfassen, übernimmt GT alles in einem Durchgang. Jede Buchung durchläuft dabei dieselben Prüfungen wie eine von Hand erfasste [Transaktion](../../transaction/). Nach dem Import unterscheiden sich die Buchungen nicht von anderen Transaktionen und lassen sich wie diese bearbeiten oder löschen.

## Wo Sie den Import finden
Der Import befindet sich im Kontextmenü des obersten Elements **Portfolios** im Navigationsbaum. Dieses Element zeigt zusätzlich den Namen und die Währung Ihres Klienten. Der Eintrag **Aus Portfolio Performance, Ghostfolio oder Parqet importieren** steht dort direkt nach **Erstellen Portfolio**, denn der Import legt wie dieser Befehl neue [Portfolios](../portfolio/) an und schreibt nie in ein bestehendes Portfolio. Hat Ihr Klient die höchste Anzahl Portfolios bereits erreicht, zeigt GT eine Meldung und öffnet den Dialog nicht.

Nach der Dateiauswahl öffnet GT die Importansicht im Hauptbereich. Dort durchlaufen Sie die folgenden Schritte. Erst der letzte Schritt speichert Portfolios und Buchungen. Nach dem Import erscheinen die neuen Portfolios im Navigationsbaum unter **Portfolios**.

{{< mermaid >}}
graph LR
    F[Datei wählen] --> A[Datei analysieren]
    A --> Z[Zuordnung kontrollieren]
    Z -->|Portfolios zusammenführen,<br/>Wertpapier zuordnen| A
    Z --> P[Probelauf starten]
    P -->|Fehler| Z
    P -->|erfolgreich| I[In neue Portfolios importieren]
{{< /mermaid >}}

## Ghostfolio importieren
{{% callout style="warning" icon="fa fa-wrench" title="Nicht mit realen Portfolios getestet" %}}
Auch der Ghostfolio-Import wurde vollständig von KI-Agenten erstellt und nicht mit realen Portfolios getestet. Eine abschliessende Umsetzung erfordert einen GitHub Pull Request oder ein GitHub Issue mit anonymisierten Exportdaten.
{{% /callout %}}
Wählen Sie in Ghostfolio **My Ghostfolio → Export Data**. Laden Sie die JSON-Datei über **Aus Portfolio Performance, Ghostfolio oder Parqet importieren** hoch und klicken Sie auf **Datei analysieren**. Das Passwortfeld bleibt leer. GT kann die CSV-Datei von Ghostfolio nicht lesen. Für Analysen und Probeläufe aller Formate gilt ein gemeinsames Tageslimit.

### Datum und Zuordnung prüfen
Kontrollieren Sie die angezeigte **Zeitzone**. Für Daten aus dem Ghostfolio-Browserdialog verwendet GT die Zeitzone des Browsers beim Hochladen. Bei genau Mitternacht UTC bleibt das UTC-Datum erhalten. Wechseln Sie die Zeitzone, müssen Sie den Probelauf wiederholen. Käufe, Verkäufe und Dividenden am 1. Januar, am 25. Dezember oder vor dem 3. Januar 2000 blockieren den Import. Korrigieren Sie die gemeldeten Daten in Ghostfolio und exportieren Sie erneut.

GT schlägt für jedes Konto ein Portfolio vor. Anhand der Plattform können Sie passende Portfolios zusammenführen. Wählen Sie für jedes Depot einen Handelsplattformplan. Aktivitäten ohne Konto erscheinen unter **Nicht zugeordnet** in der Basiswährung. Kontrollieren Sie bei Wertpapieren ohne ISIN die Datenquelle und das Symbol. Kryptowährungen lassen sich in GT nicht direkt im Depot halten. Sie können ihnen beispielsweise ein börsengehandeltes Produkt zuordnen oder im Kontextmenü **Wertpapier ausschliessen** wählen. Damit entfallen alle Aktivitäten dieses Wertpapiers. Mit **Wertpapier einbeziehen** machen Sie die Auswahl rückgängig. Bei PP müssen Sie jedes gebuchte Wertpapier zuordnen.

### Kontostände nachvollziehen
Ghostfolio liefert Kontostände zu einzelnen Stichtagen. Einzahlungen, Auszahlungen und Überträge fehlen. Reicht das Guthaben für einen Kauf nicht, zahlt GT den Fehlbetrag ein. Am Ende jedes Stichtags gleicht GT die Differenz zum gemeldeten Saldo mit einer Ein- oder Auszahlung aus. Hat das Konto beispielsweise 20 EUR und kostet der Kauf 101 EUR, zahlt GT zuerst 81 EUR ein. Meldet Ghostfolio am Abend 15 EUR, kommen 15 EUR als Korrektur hinzu.

Prüfen Sie nach **Probelauf starten** den Endsaldo und die Beträge je Konto, besonders nach einem Ausschluss. Die ergänzten Buchungen zählen in den Auswertungen als Ein- und Auszahlungen. Zwischen den Stichtagen kann der Saldo von Ghostfolio abweichen. Bei einem negativen gemeldeten Saldo erlaubt GT eine Überziehung zu 0 % Zins. Fremdwährungsbeträge rechnet GT mit dem eigenen Schlusskurs des Buchungstags um. Dieser kann vom Ghostfolio-Kurs abweichen.

GT übernimmt Dividendengebühren als Gebühren. Darin enthaltene Quellensteuern fehlen deshalb in den Steuerberichten. Verbindlichkeiten, Entwürfe, künftige Aktivitäten, Schlagwörter sowie Länder, Sektoren und Positionen eigener Anlageprofile entfallen. Mit «Exclude from Analysis» markierte Konten und Aktivitäten bezieht GT dagegen in die Auswertungen ein.

**In neue Portfolios importieren** legt bei jeder Ausführung neue Portfolios an. Importieren Sie dieselbe Datei nur einmal.

## Parqet importieren
{{% callout style="warning" icon="fa fa-wrench" title="Nicht mit realen Portfolios getestet" %}}
Auch der Parqet-Import wurde vollständig von KI-Agenten erstellt und ohne realen Parqet-Export umgesetzt. Eine abschliessende Umsetzung erfordert einen GitHub Pull Request oder ein GitHub Issue mit anonymisierten Exportdaten.
{{% /callout %}}
Exportieren Sie in Parqet die Aktivitäten eines Portfolios als CSV-Datei (**Activities → Export as CSV**). Parqet bietet diesen Export nur in kostenpflichtigen Plänen an. Eine Datei enthält die Aktivitäten eines einzigen Parqet-Portfolios und ergibt in GT ein neues Portfolio. Laden Sie die Datei über **Aus Portfolio Performance, Ghostfolio oder Parqet importieren** hoch und klicken Sie auf **Datei analysieren**. Das Passwortfeld bleibt leer. Nur dieser Export wird gelesen, keine Bestandsübersicht und keine anderen CSV-Formate von Parqet.

### Konten und Wertpapiere zuordnen
Jeder Broker der Datei wird ein Depot, jede Cash-Position ein Konto mit ihrem Spitznamen oder Namen. Wählen Sie für jedes Depot einen **Handelsplattform Plan**. Parqet hält nicht fest, welches Konto einen Kauf bezahlt. GT bucht eine Wertpapierbuchung deshalb auf der Cash-Position desselben Brokers und derselben Währung, sonst auf der einzigen Cash-Position dieser Währung. Fehlt beides, legt GT ein Konto mit dem Namen des Depots und der Währung an, beispielsweise «DKB EUR». Ein anderes Verrechnungskonto lässt sich nicht wählen.

Parqet nennt die Handelswährung eines Wertpapiers oft nicht, etwa wenn es die Dividenden einer amerikanischen Aktie in Euro meldet. GT bietet dann alle Wertpapiere mit derselben ISIN an, unabhängig von ihrer Währung. Die Beträge bucht GT in der Währung des Exports. Den Kurs in der Währung des Wertpapiers leitet GT aus dem Wechselkurs von Parqet ab oder, wenn dieser fehlt, aus dem eigenen Schlusskurs des Buchungstags. Kryptowährungen, Rohstoffe und eigene Anlagen kann GT nicht direkt im Depot halten. Ordnen Sie ihnen ein GT-Wertpapier zu, etwa ein börsengehandeltes Produkt, oder wählen Sie **Wertpapier ausschliessen**. Meldet die Analyse Kurse in Prozent des Nennwerts, wählen Sie bei einer Anleihe **Nennwert ÷ 100**.

### Unterschiede zu Parqet
Parqet exportiert keine Kontostände. Würde ein Konto durch eine Buchung negativ, zahlt GT den Fehlbetrag vorher ein. Diese Einzahlungen zählen in den Auswertungen als Einzahlungen. Der Probelauf zeigt ihre Summe je Konto. Steuergutschriften bucht GT als Gebührengutschriften, sie fehlen deshalb in den Steuerberichten. Eine Gebühr auf Zinsen verrechnet GT mit dem Zinsbetrag. Zinsen auf einer Anleihe bucht GT als Dividende des Wertpapiers.

Einlieferungen und Auslieferungen erhöhen die ausgewiesenen Ein- und Auszahlungen um ihren Wert. Eine Lieferung, die in Parqet keinen Wert hat, bewertet GT mit seinem Schlusskurs des Tages oder dem letzten Schlusskurs der zehn Tage davor. Realisierte Gewinne berechnet GT mit der Kostenmethode des Klienten. Sie können deshalb von Parqet abweichen.

Unbekannte Aktivitätsarten und Aktivitäten nach dem heutigen Tag übernimmt GT nicht, die Analyse zählt sie. Käufe, Verkäufe, Dividenden und Lieferungen an einem Tag ausserhalb des GT-Handelskalenders, beispielsweise am 1. Januar oder am 25. Dezember, oder vor dem 3. Januar 2000 blockieren den Import. Korrigieren Sie die gemeldeten Daten in Parqet und exportieren Sie erneut.

Die folgenden Abschnitte beschreiben die Besonderheiten der PP-Dateien.

## Voraussetzungen
Prüfen Sie vor dem Import die folgenden Punkte. Die Analyse meldet jeden fehlenden Punkt, ohne etwas zu speichern.
- Sie haben eine binäre PP-Datei, unverschlüsselt, als ZIP oder mit Passwort geschützt. Die Datei enthält Buchungen.
- In GT gibt es mindestens einen [Handelsplattform Plan](../../basedata/tradingplatformplan/). Jedes neue Depot benötigt einen. Fehlt jeder Plan, kann die Analyse keine Depots vorschlagen und meldet einen Fehler.
- Jedes Wertpapier, das in einer Buchung vorkommt, ist in GT mit derselben ISIN und Währung vorhanden oder wird während der Zuordnung erfasst. Für das Erfassen benötigen Sie den Handelsplatz und die Anlageklasse des Wertpapiers. Ein Index, in den man nicht direkt investieren kann, und ein Margin-Instrument wie ein CFD lassen sich nicht zuordnen.
- Ihr Klient hat genügend Spielraum bei der Anzahl Portfolios, Konten, Depots und Transaktionen. Ein Klient darf standardmässig 5000 Transaktionen enthalten. Eine Kontoübertragung, eine Lieferung oder ein Depotübertrag ergibt in GT mehr als eine Transaktion.
- Keine Buchung liegt im Zeitraum, den Ihr Klient unter [Geschlossen bis](../client/#eigenschaften) gesperrt hat.
- Sie haben das Tageslimit für Analysen und Probeläufe noch nicht ausgeschöpft (siehe nächster Abschnitt).

## Datei prüfen
Speichern Sie in PP eine binäre Datei mit der Endung `.portfolio`. Eine XML-Datei müssen Sie zuerst in PP öffnen und im Binärformat speichern. Wählen Sie im Kontextmenü von **Portfolios** den Eintrag **Aus Portfolio Performance, Ghostfolio oder Parqet importieren**. Wählen Sie die Datei, geben Sie bei einer verschlüsselten Datei das Passwort ein und klicken Sie auf **Datei analysieren**. Die Analyse legt keine Portfolios oder Buchungen an. Eine Datei ohne Buchungen lässt sich nicht importieren.

Für Analysen und Probeläufe stehen Ihnen zusammen standardmässig **fünf Aufrufe pro Tag** zur Verfügung. Auch eine fehlgeschlagene Prüfung zählt. Wenn Sie Portfolios zusammenführen oder eine Wertpapierzuordnung ändern, analysiert GT die Datei erneut. Die erste Analyse, eine geänderte Zuordnung und ein Probelauf verbrauchen somit drei Aufrufe. Der anschliessende Import verbraucht keinen weiteren Aufruf. Das Tageslimit beginnt um Mitternacht UTC von Neuem. Die Administration kann es anpassen.

## Zuordnung kontrollieren
GT gruppiert Depots mit ihren Referenzkonten und den für Käufe und Verkäufe verwendeten Konten. Sie können die vorgeschlagenen Portfolios umbenennen, die Währung ändern und Gruppen über **Zusammenführen mit** verbinden. Lassen Sie die Kostenmethode leer, wenn die Einstellung des Klienten gelten soll. Prüfen Sie nach dem Import die Quellensteuereinstellungen, da neue Portfolios keine Zuordnung haben.

Wählen Sie für jedes Depot einen **Handelsplattform Plan** und für Lieferungen und Überträge ein **Verrechnungskonto**, falls PP keines vorgibt. Bei mehreren Konten derselben Währung legen Sie unter **Geldkonten je Währung zuordnen** fest, welches Konto das Wertpapierergebnis ausweist. Ohne Zuordnung kann das Ergebnis beim ersten Konto erscheinen.

Kontrollieren Sie ISIN und Währung jedes Wertpapiers. Über das Kontextmenü der Zeile können Sie nach einem Wertpapier suchen oder es erfassen. Ein neu erfasstes Wertpapier wird sofort gespeichert. Die WKN dient nur als Suchhilfe. Bei einem Split prüfen Sie, ob die Stückzahlen in PP bereits angepasst sind. GT vergleicht dazu Kauf-, Verkaufs- und Lieferkurse mit historischen Kursen. Dividenden und Depotüberträge bleiben bei diesem Vergleich unberücksichtigt. Bei einem Split im Verhältnis 1 zu 20 entspricht eine ursprünglich gekaufte Aktie 20 bereinigten Aktien. Fehlende Splits müssen in GT separat erfasst werden. Bei Anleihen wählen Sie, ob GT die Stückzahl übernehmen oder den Nominalwert durch 100 teilen soll. Stückzinsen bleiben im Kurs enthalten.

## Probelauf und Import
Wählen Sie **Probelauf starten**. Prüfen Sie die Meldungen und korrigieren Sie Fehler. Nach einer Änderung der Zuordnung ist ein neuer Probelauf nötig. Der Probelauf nimmt die Buchungen, Portfolios, Konten, Watchlisten und Kurse zurück. Neu angelegte gemeinsame Währungspaare bleiben erhalten. Erst nach einem erfolgreichen Probelauf erscheint **In neue Portfolios importieren**.

Probelauf und Import laufen auf dem Server im Hintergrund weiter, auch wenn sie mehrere Minuten dauern. Die Seite zeigt **Verarbeitete Buchungen** mit einem Fortschrittsbalken und anschliessend das Ergebnis. Lassen Sie die Seite bis dahin offen. Pro Klient läuft jeweils nur ein Probelauf oder Import. Meldet GT, dass der Server mit anderen Importen ausgelastet ist, versuchen Sie es nach einigen Minuten erneut. Bricht die Verbindung ab, fragt die Seite den Stand selbständig weiter ab. Einen Import sendet GT dabei nie ein zweites Mal. Kennt der Server das Ergebnis nicht mehr, etwa nach einem Neustart, prüfen Sie unter Portfolios, ob der Import gespeichert wurde, bevor Sie ihn erneut starten.

GT legt pro PP-Watchliste eine Watchliste an. Ein mehrfach zugeordnetes Wertpapier erscheint darin einmal. Nicht zugeordnete Einträge werden ausgelassen. Für Buchungen ist die Zuordnung zwingend.

GT ergänzt fehlende historische Kurse für Wertpapiere, deren Kurse Sie bearbeiten dürfen. Das betrifft nur Wertpapiere ohne historischen Kurslieferanten, die weder abgeleitet sind noch an einem Handelsplatz ohne Marktwert geführt werden. GT berücksichtigt positive Kurse für vergangene Wochentage innerhalb der aktiven Zeit, rechnet Splits ein und überschreibt keine vorhandenen Kurse. Für jedes Wertpapier mit mindestens einem neu ergänzten Kurs zählt GT eine Änderung zum Tageslimit für Wertpapiere. Diese Ergänzungen können auch für andere Nutzer sichtbar sein.

## Unterschiede zu Portfolio Performance
Einzelne Steuerbuchungen erscheinen als Gebühren und fehlen in der Steuerauswertung. Bei Lieferungen und Depotüberträgen gleichen Ein- oder Auszahlungen den Geldfluss aus. Damit ändern sich die ausgewiesenen Ein- und Auszahlungen. Beim Depotübertrag übernimmt GT die Anschaffungskosten. Die Haltedauer beginnt im Zieldepot am Übertragstag. Sie können die einzelnen Buchungen nicht als einen gemeinsamen Übertrag rückgängig machen.

GT lehnt Buchungen vor dem 3. Januar 2000 und in abgeschlossenen Perioden ab. Käufe, Verkäufe, Dividenden, Lieferungen und Depotüberträge benötigen einen Handelstag im GT-Kalender. Das gilt auch für Kryptowährungen. Eine Bitcoin-Lieferung an einem Samstag kann deshalb den Import verhindern. GT verschiebt die Buchung nicht auf den nächsten Handelstag. Eine Kursabweichung von mindestens 8 % gegenüber dem vorhandenen GT-Devisenkurs verhindert den Import. GT rechnet GBX, GBp, ZAX und ZAc in die jeweilige Hauptwährung um.

Sparpläne, Klassifikationen, Dashboards, Einstellungen, Lesezeichen, zusätzliche Attribute, Kurslieferanten und Wechselkursreihen aus PP werden nicht übernommen.
