---
title: "Signalgesteuerte Positionierung"
date: 2026-11-30T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---
Die **Signalgesteuerte Positionierung** schaltet in einer [historischen Wiederholung](../../historicalrun/) zwischen zwei Anteilen der Zielposition um. Beispielsweise kann ein Wertpapier oberhalb seines 200-Tage-Durchschnitts vollständig investiert sein und darunter vollständig verkauft werden. Nicht investiertes Geld bleibt Cash; die übrigen Wertpapiere erhalten dadurch keine höhere Zielgewichtung. Die Strategie wirkt ausschliesslich in der historischen Simulation und erzeugt weder Live-Alarme noch Broker-Aufträge.

## Zuordnung und Signalbindung
Fügen Sie die Strategie an der Portfoliobasierten Strategie, an einer Anlageklasse oder an einem Wertpapier hinzu. Sie steuert die Wertpapierblätter unter diesem Knoten, soweit diese zur Allokation des Laufs gehören. Die Watchlist bestimmt diese Auswahl nicht.
Bei **Eigene Kursreihe** wird jedes gesteuerte Papier anhand seiner eigenen Kurse beurteilt. Bei **Referenzpapier** tragen Sie unter **ID des Referenzpapiers** die Wertpapier-ID einer gemeinsamen Signalquelle ein. Dieses Papier muss sichtbar sein und einen Börsenkalender besitzen; Kryptowährungen werden täglich betrachtet. Ein Währungspaar ist keine zulässige Referenz. Das Referenzpapier muss kein Blatt der Hierarchie sein und wird durch diese Rolle weder gekauft noch zur Bewertung hinzugefügt. Für unterschiedliche Referenzen je Anlageklasse legen Sie je eine Strategie am entsprechenden Anlageklassenknoten an.

## Einstellungen und Vorlagen
**Signalvorlage** übernimmt Signalprüfung, Einstiegsausdruck, Ausstiegsausdruck und die beiden Anteile ins Formular. Die Signalbindung und das Referenzpapier bleiben dabei erhalten. Gespeichert werden die Feldwerte; Sie können diese nach dem Laden einer Vorlage frei anpassen. Mit ausgeschaltetem **Aktiv** darf ein Entwurf noch unvollständig sein.

| Signalvorlage | Einstieg | Ausstieg | Anteile investiert / reduziert |
|---|---|---|---|
| 200-Tage-SMA | `PRICE > SMA(200)` | `PRICE < SMA(200)` | 100 / 0 |
| 10-Monats-SMA | `PRICE > SMA(10, "M")` | `PRICE < SMA(10, "M")` | 100 / 0 |
| 200-Tage-SMA, Prüfung am Monatsende | `PRICE > SMA(200)` | `PRICE < SMA(200)` | 100 / 0 |
| 200-Tage-SMA mit 2%-Band | `PRICE > SMA(200) * 1.02` | `PRICE < SMA(200) * 0.98` | 100 / 0 |
| Kreuzung von 50- und 200-Tage-SMA | `SMA(50) > SMA(200)` | `SMA(50) < SMA(200)` | 100 / 0 |
| 200-Tage-EMA | `PRICE > EMA(200)` | `PRICE < EMA(200)` | 100 / 0 |
| Absolutes Momentum über 12 Monate | `PRICE > CLOSE(12, "M")` | `PRICE < CLOSE(12, "M")` | 100 / 0 |
| 200-Tage-SMA, auf die Hälfte reduzieren | `PRICE > SMA(200)` | `PRICE < SMA(200)` | 100 / 50 |
| 40-Wochen-SMA | `PRICE > SMA(40, "W")` | `PRICE < SMA(40, "W")` | 100 / 0 |
| 100-Tage-Ausbruch mit Volatilitätsfilter | `PRICE >= HIGHEST(100) AND VOLA(20) < 30` | `PRICE <= LOWEST(50)` | 100 / 0 |

Beide Ausdrücke müssen wahr oder falsch ergeben und dürfen jeweils höchstens 500 Zeichen enthalten. Verfügbar sind `PRICE`, `PREVCLOSE`, `OPEN`, `HIGH`, `LOW`, `VOLUME` sowie `SMA`, `EMA`, `RSI`, `HIGHEST`, `LOWEST`, `ZSCORE`, `MAXDD`, `ATR`, `CLOSE` und `VOLA`; ein optionales zweites Argument zählt Wochen oder Monate statt Handelstage (siehe unten). Fundamentaldaten, Benchmark- und Dividendenfunktionen sind ausgeschlossen. Fehlende Werte verhindern die Entscheidung. Der investierte Anteil liegt über null und höchstens bei 100 Prozent; der reduzierte Anteil liegt zwischen null und dem investierten Anteil, ohne diesen zu erreichen.

## Signalprüfung und Zustand
**Signalprüfung** legt fest, an welchen Sitzungstagen GT entscheidet. **Tagesschluss** entscheidet an jedem Sitzungstag. **Letzter Sitzungstag der Woche** und **Letzter Sitzungstag des Monats** verwenden jeweils den letzten Börsentag der abgeschlossenen Periode. Feiertage und Wochenenden werden berücksichtigt. Fehlt dessen Schlusskurs, wird dies protokolliert und die Periode übersprungen. Eine laufende Woche oder ein laufender Monat wird am vorzeitigen Laufende nicht ausgewertet. Vor dem ersten Lauftag abgeschlossene Perioden dienen nur dem Vorlauf und lösen keine nachträglichen Aufträge aus.
Die Signalprüfung ändert nicht, was ein Indikator zählt. Eine Periode zählt Handelstage, ausser ein zweites Argument nennt Wochen oder Monate: `SMA(200)` mittelt 200 Tagesschlusskurse, `SMA(40, "W")` 40 Wochen- und `SMA(10, "M")` zehn Monatsschlusskurse; `'M'` in einfachen Anführungszeichen geht ebenso. Wochen laufen von Montag bis Sonntag, Monate sind Kalendermonate; der Schlusskurs einer Periode ist ihr letzter Schlusskurs. `SMA(10, "M")` mit Prüfung am letzten Sitzungstag des Monats mittelt deshalb zehn Monatsschlüsse einschliesslich des jüngsten. `PRICE > SMA(200)` mit **Letzter Sitzungstag des Monats** vergleicht dagegen den Monatsschluss mit dem 200-Tage-Durchschnitt und entscheidet nur einmal im Monat. Wird ein Wochen- oder Monatsindikator täglich geprüft, zählt die laufende Periode mit ihrem jüngsten Schlusskurs. Der SMA verlangt zusätzlich eine vorherige Beobachtung. Der Vorlauf darf vor der Eröffnung liegen. GT hält pro Instrument 2600 Tagesschlusskurse und rechnet wie bei einem täglich gehandelten Markt mit sieben davon pro Woche und 31 pro Monat. Möglich sind deshalb höchstens 1000 Tages-, 371 Wochen- oder 83 Monatsbeobachtungen: `SMA(82, "M")` ist zulässig, `SMA(83, "M")` nicht. Automatisch aufgefüllte Nicht-Handelstage und vom Datenlieferanten aufgefüllte Kurslücken zählen nicht als Signalbeobachtungen.
Jeder Lauf beginnt ohne bestimmten Zustand. Ist nur der Einstieg wahr, gilt «investiert»; ist nur der Ausstieg wahr, gilt «reduziert». Sind beide falsch, bleibt der Zustand bestehen. Sind beide wahr, bleibt er ebenfalls bestehen, und der Beginn dieser mehrdeutigen Lage wird protokolliert. Ein Einstieg benötigt keine vorherige Kreuzung: Eine eindeutige Bedingung genügt auch bei einer Cash-Eröffnung.

## Zielbeträge, Ausführung und Neugewichtung
Der Zielbetrag ergibt sich aus dem aktuellen Vermögen und den Gewichtungen von Portfoliobasierter Strategie, Anlageklasse und Wertpapier, multipliziert mit dem Anteil des Zustands. Bei einem Wechsel auf investiert wird nur ein Fehlbetrag gekauft; beim Wechsel auf reduziert nur ein Überhang verkauft. Verkäufe berücksichtigen auch kopierte Eröffnungsbestände auf mehreren Depots.
Aufträge werden zum nächsten zulässigen Schlusskurs nach der Entscheidung gebucht. Kosten, Steuern, Wechselkurse und verfügbare Mittel folgen den üblichen Regeln der Simulation. Reicht das freie Cash nicht für alle Käufe, werden deren Beträge proportional gekürzt. Offene Zielbeträge werden an höchstens fünf folgenden Lauftagen erneut versucht. Ein Gegensignal verwirft die Restaufträge seiner Reihe; bereits gebuchte Ausführungen bleiben bestehen. Nicht erreichte Ziele erscheinen im Protokoll, ebenso ein bis zum Laufende unbestimmter Zustand.
Eine zusätzliche [Portfolio-Neugewichtung](../rebalancing/) korrigiert spätere Abweichungen gegen die anteiligen Ziele. Ohne sie handelt die Signalstrategie nur bei Zustandswechseln. Solange ein Zustand unbestimmt ist, gerade wechselt, eine Ausführung noch in der Zukunft liegt oder ein Restauftrag offen ist, bleibt das betreffende Blatt für Erstkauf und Neugewichtung gesperrt. Der Erstkauf wartet bei gesteuerten Blättern auf den Zustand investiert. Andere Blätter derselben Klasse werden normal aufgebaut. Bei unverändertem Zustand bleibt der nicht investierte Anteil Cash.

## Reserve für Gebühren und Kosten
Wie viel Geld die Strategie anlegt, ergibt sich aus drei Werten, die miteinander multipliziert werden: der **Gewichtung** der Portfoliobasierten Strategie auf der obersten Ebene der Baumtabelle, den Gewichtungen von Anlageklasse und Wertpapier und dem **Anteil investiert (%)** des Signals. Die Gewichtungen der Anlageklassen ergeben zusammen immer 100%; sie teilen nur den Betrag auf, den die oberste Ebene freigibt. Was die oberste Ebene nicht freigibt, bleibt Cash. Ein Beispiel mit zwei Anlageklassen, die je von einem eigenen Signal gesteuert werden und beide investiert sind:

| Knoten | Gewichtung | Anteil am Vermögen |
|---|---|---|
| Portfoliobasierte Strategie | 98% | 98% |
| Erste Anlageklasse | 60% | 58.8% |
| Zweite Anlageklasse | 40% | 39.2% |

Steht die oberste Ebene auf 100% und das Signal auf 100%, legt die Strategie beim Einstieg praktisch das ganze Vermögen an, und zwar über alle Geldkonten der Umgebung hinweg: Reicht das Geld in der Währung des Wertpapiers nicht, wandelt die Simulation Guthaben anderer Währungen um. Ein Franken-Polster, das Sie für die [Depotgebühren](../../historicalrun/fees/) vorgesehen haben, wird dabei mitinvestiert. Bei jedem Kauf hält die Simulation zwar die bis zum Entscheid aufgelaufenen Depotgebühren zurück, nicht aber den Rest der laufenden Abrechnungsperiode. Fällt ein Einstieg auf den Abrechnungstag oder kurz davor, fehlt das Geld für die Gebühr. Weil die Simulation ein Geldkonto ohne Sollzins nie überzieht, bricht die Wiederholung dann mit «Berechnung der Depotgebühren fehlgeschlagen» und einem Hinweis auf den negativen Saldo ab. Dividenden fliessen zwar dem Geldkonto zu, genügen bei einer Strategie, die selten handelt, aber nicht in jedem Fall.

{{% callout style="tip" title="Tipp" %}}
Setzen Sie die **Gewichtung** der Portfoliobasierten Strategie auf etwa 98% und lassen Sie **Anteil investiert (%)** bei 100%. So bleiben bei jedem Einstieg rund 2% des Vermögens als Cash liegen, und dieser Puffer wird bei jedem Signal neu bemessen. Reduzieren Sie nicht beide Werte: 98% oben und 98% im Signal ergeben nur 96% investiert. Die Gewichtung der obersten Ebene ändern Sie direkt in der Zelle der Baumtabelle, und zwar in Ihrem eigenen Portfolio; in einer Simulationsumgebung ist die Baumtabelle schreibgeschützt.
{{% /callout %}}

## Fehlsignale und Kosten
Der tägliche 200-Tage-SMA ist die bekannteste, aber auch die unruhigste Vorlage. Bewegt sich der Kurs längere Zeit seitwärts um seinen Durchschnitt, wechselt der Zustand oft mehrmals im Monat. Jeder Wechsel kostet Courtage, bei einem Wertpapier in Fremdwährung zusätzlich den Aufschlag für die Währungsumrechnung, und häufig wird tiefer verkauft und höher zurückgekauft. In einem Beispiellauf mit einem ETF auf den S&P 500 von 2004 bis 2026 und rund 100'000 USD Startkapital löste diese Vorlage 154 Käufe und Verkäufe aus; allein die Transaktionskosten summierten sich auf rund 30'000 USD. Den Verlauf jedes Wechsels mit seiner Begründung zeigt die [Historische Wiederholung](../../historicalrun/).
Die übrigen Vorlagen verringern die Zahl der Wechsel auf unterschiedliche Weise:

| Signalvorlage | Verhalten in der Praxis |
|---|---|
| 10-Monats-SMA | Entscheidet nur am letzten Sitzungstag des Monats und wechselt deshalb typischerweise nur wenige Male im Jahr. Ein guter Ausgangspunkt, wenn Fehlsignale stören. |
| 200-Tage-SMA, Prüfung am Monatsende | Verwendet den bekannten 200-Tage-Durchschnitt, entscheidet aber nur einmal im Monat; ein kurzer Einbruch unter den Durchschnitt mitten im Monat löst nichts aus. |
| 40-Wochen-SMA | Entscheidet am letzten Sitzungstag der Woche und liegt damit zwischen der täglichen und der monatlichen Variante. |
| 200-Tage-SMA mit 2%-Band | Der Abstand zwischen Einstieg und Ausstieg schluckt die kleinen Schwankungen um den Durchschnitt, die beim täglichen SMA die meisten Wechsel auslösen. |
| Absolutes Momentum über 12 Monate | Vergleicht einmal im Monat mit dem Kurs vor einem Jahr und wechselt sehr selten. |
| Kreuzung von 50- und 200-Tage-SMA | Erzeugt wenige Signale, reagiert aber spät auf eine Trendwende. |
| 200-Tage-SMA, auf die Hälfte reduzieren | Ein Fehlsignal bewegt nur den halben Betrag; dafür bleibt die Position auch im Abschwung zur Hälfte investiert. |
| 100-Tage-Ausbruch mit Volatilitätsfilter | Kauft nur bei einem neuen Hoch in einer ruhigen Marktphase und verkauft erst bei einem 50-Tage-Tief. |

Die Ausdrücke lassen sich auch kombinieren, etwa ein monatlich geprüftes Band: Einstieg `PRICE > SMA(10, "M") * 1.02`, Ausstieg `PRICE < SMA(10, "M") * 0.98` mit **Letzter Sitzungstag des Monats**.

{{% callout style="warning" title="Keine Anlageempfehlung" %}}
Diese Hinweise beschreiben, wie sich die Vorlagen verhalten, und sind keine Anlageempfehlung. Welche Vorlage mit Ihren Wertpapieren in der Vergangenheit besser abgeschnitten hätte, zeigt erst der Vergleich in Ihren eigenen Simulationen, und auch dieser sagt nichts über die Zukunft aus.
{{% /callout %}}

## Grenzen und Vergleich
Zwei aktive Positionssignale auf demselben Papier sind ebenso ausgeschlossen wie die Kombination mit einem aktiven Mean-Reversion-Dip auf diesem Papier. Ein gesteuertes Papier darf nicht in zwei Anlageklassen vorkommen. Wertpapier-Daueraufträge der Umgebung dürfen nicht gleichzeitig dieselben Papiere handeln; Geld-Daueraufträge bleiben möglich. Alarme auf denselben Papieren sind zulässig, handeln im Replay aber nicht. Ein Blatt mit Gewicht null kann nur verkauft werden.
Für einen Vergleich gibt es zwei Wege. Am saubersten legen Sie je Szenario eine eigene Portfoliobasierte Strategie mit eigener Simulationsumgebung an. Sie können aber auch eine einzige Strategie verwenden und je Vorlage eine eigene Umgebung erstellen, alle mit demselben Eröffnungsdatum und denselben Beträgen. Dabei ist zu beachten, dass eine Umgebung nur das Ergebnis ihrer letzten Wiederholung behält, die Strategie dagegen für alle ihre Umgebungen gilt. Wählen Sie die Vorlage, starten Sie die Wiederholung der zugehörigen Umgebung und ändern Sie die Vorlage erst, wenn diese Wiederholung sichtbar läuft. Jede Wiederholung hält die bei ihrem Start gültige Strategie fest; der Reiter **Einstellungen der Wiederholung** zeigt, mit welcher Vorlage sie gerechnet hat. Dieselbe Hierarchie ohne Positionssignal dient als Buy-and-hold-Vergleich. Leerverkäufe, Hebelprodukte, Ersatzanlagen für Cash und Parameteroptimierung gehören nicht zu dieser Strategie. Eine Übereinstimmung mit veröffentlichten Studien wird nicht zugesagt.
