---
title: "Widgets"
date: 2026-12-06T18:00:00+01:00
draft: false
weight: 10
aliases: ["/intro/dashboard/widgets/"]
archetype: "default"
---
Diese Seite beschreibt die Widgets, die jeder angemeldete Benutzer auf dem [Dashboard]({{% relref "/dashboard" %}}) sehen kann. Die zusätzlichen Karten der Rolle **Administrator** stehen unter [Widgets für Administratoren]({{% relref "/dashboard/adminwidgets" %}}). Die Anlagekarten **Grösste Gewinner**, **Grösste Verlierer**, **Letzte Handelstage** und **Entwicklung des Gesamtwerts** erscheinen erst, wenn ein Klient eingerichtet ist.

Jede Karte hat gespeicherte Einstellungen, die Sie im Entwurfsmodus über **Konfigurieren** ändern. Manche Karten haben zusätzlich eine Einstellung, die nur für das aktuelle Lesen gilt und nicht gespeichert wird.

{{< include "/fragments/dashboard-messages" >}}

## Grösste Gewinner und Grösste Verlierer
Die beiden Karten teilen sich dieselbe Rangliste gehaltener Positionen und zeigen entgegengesetzte Enden. **Grösste Gewinner** listet die Positionen mit der stärksten positiven Bewegung, **Grösste Verlierer** jene mit der stärksten negativen. Eine Bewegung von genau null erscheint in keiner der beiden Karten. Die Beträge stehen in der Währung des Mandanten. Neben Aktien, Anleihen und Fonds sind auch CFD- und Forex-Positionen enthalten.

Jede Karte hat drei Perioden: **Intraday** für den laufenden Handel, **Letzter Handelstag** und **Gewählter Tag**. Jede Periode ist zweimal gereiht, einmal **Nach Veränderung** als prozentuale Kursbewegung und einmal **Nach Wert der Veränderung** als Wirkung auf den Mandanten. Die Periodenknoten selbst haben keine Summe; addierte Ranglistenzeilen wären keine Periodenkennzahl.

Die gespeicherte Einstellung **Instrumente pro Periode** begrenzt, wie viele Zeilen je Reihung und Periode erscheinen, voreingestellt drei und zulässig von 1 bis 5. Den **gewählten Handelstag** stellen Sie auf der Karte selbst ein. Dieser Tag wird nicht gespeichert; **Aktualisieren** kehrt zur Vorgabe zurück, dem Handelstag vor dem letzten abgeschlossenen. Ein Datum, das kein Handelstag ist oder nach dem letzten abgeschlossenen Handelstag liegt, wird auf den nächstliegenden gültigen Handelstag zurückgesetzt. Welche Perioden Sie aufgeklappt lassen, merkt sich dieser Webbrowser je Karte.

{{% callout note %}}
Diese Karten beantworten die Frage, welche gehaltenen Instrumente sich am stärksten bewegt haben. Sie sind kein Periodenertrag und keine Alternative zur Karte **Letzte Handelstage**.
{{% /callout %}}

### Nettoposition und Portfolios
Die Bewegung gilt aus Sicht Ihrer Nettoposition. Eine Short-Position gewinnt also bei fallendem Kurs: Ein leerverkauftes Instrument, dessen Kurs von 100 auf 99 sinkt, steht mit +1,00 % unter den Gewinnern. Bei CFD und Forex steht hinter dem Namen immer die Richtung, **Long** oder **Short**, bei den übrigen Instrumenten nur bei einer Short-Position.

Ohne weitere Einstellung werden die Long- und Short-Bestände eines Instruments über alle Portfolios des Klienten verrechnet. Hält ein Portfolio 10 000 USD/CHF long und ein anderes 6 000 short, erscheint eine Long-Zeile über 4 000. Gleichen sich die Bestände vollständig aus, erscheint das Instrument nicht. Mit der gespeicherten Einstellung **Je Portfolio auswerten** erhält jedes Portfolio eine eigene Zeile, und die Spalte **Portfolio** kommt hinzu. Dasselbe Instrument kann dann mehrmals erscheinen, in einem Portfolio unter den Gewinnern und in einem anderen unter den Verlierern. **Instrumente pro Periode** gilt auch hier über alle Portfolios zusammen und nicht je Portfolio. Die Einstellung lässt sich für **Grösste Gewinner** und **Grösste Verlierer** getrennt wählen.

### Offener Gewinn oder Verlust
Die Tabelle hat zwei Spaltengruppen mit je einer Spalte **%** und **Betrag**. Unter **Veränderung** steht die Bewegung der Periode, nach der gereiht wird. Unter **Offen G/V** steht, was die Position seit dem Einstieg gewonnen oder verloren hat, bewertet zum Kurs der Zeile. Massgebend ist der Bestand am Tag der Zeile, beim gewählten Handelstag also auch dann, wenn Sie seither verkauft haben. Eine Zeile kann deshalb einen Tagesgewinn und gleichzeitig einen offenen Verlust zeigen.

Bei einer Direktanlage entspricht der offene Betrag dem nicht realisierten Gewinn oder Verlust im Bericht [Depots]({{% relref "/reportportfolio/securityaccountreport" %}}): Grundlage ist der Einstand der noch gehaltenen Stücke einschliesslich der Kaufkosten, ohne Kosten eines Verkaufs. Liegt dasselbe Instrument in mehreren Depots eines Portfolios, gilt ein gemeinsamer Einstand. Bei einer Anlage in Fremdwährung enthält der Betrag die Währungswirkung auf das noch gebundene Kapital; seine Änderung zwischen zwei Tagen ist deshalb nicht die Tagesveränderung. Die Prozentzahl bezieht sich auf den Einstand der offenen Stücke. Bei CFD und Forex bewertet die Karte die offenen Kontrakte gegenüber ihren Einstiegskursen, ohne Eröffnungskosten und Finanzierungskosten; die Prozentzahl bezieht sich auf den Einstiegswert der offenen Kontrakte. Ein Strich **–** bedeutet, dass der offene Wert nicht bestimmt werden kann, etwa weil für einen Kauf in Fremdwährung der Wechselkurs des Buchungstags fehlt. Die Zeile bleibt mit ihrer Veränderung in der Rangliste.

In der mobilen Ansicht stehen Richtung und Portfolio unter dem Namen, die Zahlen des offenen Gewinns oder Verlusts unter der Angabe **Offene Position**.

### Fehlende Kurse
Instrumente ohne brauchbares Kurspaar fehlen in der Rangliste; die Karte nennt, wie viele gehaltene Instrumente das betrifft. Fehlt für die Daten einer Periode der Kurs zum Periodenrand, bleibt das Instrument in der Liste, die Zeile trägt ein Sternchen und im Kurzhinweis die tatsächlich verwendeten Daten, etwa **Bewertet von … bis …, weil für die Daten dieser Periode kein Kurs vorlag.** Beim Intraday kann der letzte Kurs älter als heute sein; der Kurzhinweis lautet dann **Letzter Kurs vom …**.

Eine leere Periode bleibt nicht stumm. Fand heute an keiner Börse ein Handel statt, sagt die Intraday-Periode das. Reicht der Handelskalender nicht weit genug zurück, um die beiden Handelstage einer Schlusskurs-Periode zu bestimmen, erscheint der entsprechende Hinweis statt einer leeren Rangliste.

## Letzte Handelstage
Die Karte zeigt, was der Mandant oder ein einzelnes Depot an den letzten abgeschlossenen Handelstagen gewonnen oder verloren hat, neben der Veränderung des Gesamtwerts und den Ein- und Auszahlungen, welche die Differenz erklären. Die Berechnung ist dieselbe wie im Bericht [Periodenertrag]({{% relref "/reportportfolio/periodperformance" %}}).

Die gespeicherte Einstellung **Angezeigte Handelstage** legt fest, wie viele abgeschlossene Handelstage die Tabelle enthält, voreingestellt fünf und zulässig von 2 bis 10. Reicht die Historie nicht so weit, zeigt die Karte die vorhandenen Tage, ohne stillschweigend einen anderen Zeitraum zu wählen. Über **Depot** beschränken Sie die Karte auf eines der Portfolios des Klienten; die leere Auswahl gilt für den ganzen Mandanten. Diese Auswahl wird nicht gespeichert. **Aktualisieren** kehrt zum ganzen Mandanten zurück.

Über der Tabelle stehen die Summen **Total Gewinn**, **Veränderung Gesamtwert** und **Externe Bargeld Ein-/Auszahlung**. Die Tabelle selbst, neueste Sitzung oben, enthält zusätzlich **Konto- und Deposten real**, **Kontozins real** und **Wertpapiere + Saldo**. Die Tage laufen über dieselben Feiertage und Tage mit fehlenden Kursen, die der Periodenertrag in der Datumsauswahl sperrt. Dabei sucht die Karte höchstens 20 Handelstage über die gewünschte Anzahl hinaus zurück. Lassen sich drei oder mehr Handelstage in Folge bis zum letzten abgeschlossenen Handelstag nicht bewerten, nennt die Karte den ersten davon: **Seit dem … ist kein Handelstag bewertbar. Die Ansicht "Fehlende Tagesendkurse" zeigt den Grund.** Die Tabelle zeigt dann die letzten bewertbaren Tage, soweit die Suche sie findet. Die Ursache finden Sie unter [Fehlende Tagesendkurse]({{% relref "/reportportfolio/periodperformance/missingeod" %}}).

Die Spalte **Zeitgewichtete Rendite** zeigt die Rendite jedes Handelstags, bereinigt um Ein- und Auszahlungen; über der Tabelle steht dieselbe Rendite über alle angezeigten Tage verkettet, nicht aufsummiert. Ist für den Mandanten oder das Depot eine [Benchmark]({{% relref "/reportportfolio/periodperformance" %}}#vergleich-mit-einer-benchmark) gespeichert, kommt die Spalte **Benchmark** mit der Tagesrendite der Benchmark in der Hauptwährung hinzu, und über der Tabelle steht ihre Rendite über alle angezeigten Tage. Eine leere Zelle bedeutet, dass weder ein neuer Kurs noch ein neuer Wechselkurs der Benchmark vorlag; ein weitergeführter Kurs ist keine Rendite dieses Tages.

{{% callout note %}}
Gebühren und Kontozinsen sind im Ergebnis des Tages bereits enthalten und werden gezeigt, um eine Bewegung zu erklären, die kein Markt verursacht hat. Sie dürfen nicht zum **Total Gewinn** dazugezählt werden.
{{% /callout %}}

Wurde mindestens ein gehaltenes Instrument an diesem Tag mit einem gefüllten Kurs bewertet, weil kein eigener Kurs vorlag, erklärt das ein Kurzhinweis auf der Zeile. Lassen sich keine zwei Handelstage mit vollständigen Kursen bestimmen, erscheint **Es gibt keine zwei Handelstage mit vollständigen Kursen, daher lässt sich keine Veränderung berechnen.** Wurde an diesen Handelstagen nichts gehalten, erscheint der entsprechende Hinweis.

## Entwicklung des Gesamtwerts
Die Karte zeichnet den Gesamtwert des Mandanten oder eines einzelnen Depots als Linie über die Zeit und daneben das investierte Kapital. Der Gesamtwert entspricht **Wertpapiere + Saldo** im Bericht [Periodenertrag]({{% relref "/reportportfolio/periodperformance" %}}); an jedem Tag, den beide zeigen, stimmen die Werte überein. Das **Investierte Kapital** umfasst die bis zu diesem Tag aufgelaufenen Einzahlungen abzüglich der Auszahlungen. Der Abstand zwischen den beiden Linien ist damit der Gewinn oder Verlust der Anlagen. Alle Beträge stehen in der Währung des Mandanten oder, wenn ein Depot gewählt ist, in der Währung dieses Depots.

Die gespeicherte Einstellung **Zeitraum** legt fest, mit welchem Zeitraum die Karte öffnet: **1 Monat**, **3 Monate**, **Seit Jahresbeginn**, **1 Jahr**, **3 Jahre**, **5 Jahre** oder **Seit Beginn**, voreingestellt ist **1 Jahr**. Auf der Karte selbst beschränken Sie die Anzeige über **Depot** auf eines der Portfolios des Klienten, die leere Auswahl gilt für den ganzen Mandanten. Dort lässt sich auch der **Zeitraum** wechseln. Beide Auswahlen auf der Karte werden nicht gespeichert, **Aktualisieren** kehrt zum ganzen Mandanten und zum gespeicherten Zeitraum zurück.

Fahren Sie mit der Maus über das Diagramm, zeigt der Kurzhinweis das Datum, **Wertpapiere + Saldo**, **Investiertes Kapital** und deren **Differenz**. Ist für den Mandanten oder das gewählte Depot eine [Benchmark]({{% relref "/reportportfolio/periodperformance" %}}#vergleich-mit-einer-benchmark) gespeichert, zeichnet die Karte zusätzlich gepunktet das [Schattendepot]({{% relref "/reportportfolio/periodperformance" %}}#schattendepot): den Wert, den dieselben Ein- und Auszahlungen in der Benchmark erreicht hätten. Die Linie beginnt am ersten Tag, für den die Benchmark Kurse hat, mit dem Gesamtwert dieses Tages, und ihr Wert steht ebenfalls im Kurzhinweis. Auch bei wöchentlichen oder monatlichen Werten ist jeder Punkt aus den täglichen Werten berechnet. Unter dem Diagramm steht der **Neueste Tag**, für den ein Wert vorliegt. Bei langen Zeiträumen wäre ein Punkt pro Handelstag mehr, als ein Diagramm dieser Grösse darstellen kann. Umfasst der Zeitraum mehr als rund 500 Handelstage, zeigt die Karte deshalb den letzten Wert jeder Woche und vermerkt **Es wird ein Wert pro Woche angezeigt.** Reicht auch das nicht, zeigt sie den letzten Wert jedes Monats. Der neueste Tag ist immer enthalten.

{{% callout info %}}
Die Karte rechnet nicht selbst. Die Tageswerte berechnet die [Aufgabe 55]({{% relref "/admindata/taskdatachangemonitor/taskdescription" %}}#JOB55) im Hintergrund und speichert sie. Nach einer neuen Transaktion oder nachträglich geladenen Kursen werden die betroffenen Tage neu berechnet; bis dahin steht unter dem Diagramm **Die neuesten Tage werden noch berechnet.** Ein Tag, an dem ein Kurs oder Wechselkurs eines gehaltenen Instruments fehlt, hat keinen Wert, und das Diagramm verbindet die benachbarten Tage.
{{% /callout %}}

Ohne Werte bleibt die Karte nicht stumm, sondern nennt den Grund. Hat die Hintergrundaufgabe den Mandanten noch nie berechnet, etwa kurz nach dem Einrichten oder nach einem Import, erscheint **Die Tageswerte wurden noch nicht berechnet. Eine Hintergrundaufgabe berechnet sie, versuchen Sie es später erneut.** Waren im gewählten Zeitraum keine Bestände vorhanden, erscheint **In diesem Zeitraum wurde nichts gehalten.** Für eine Simulationsumgebung werden keine Tageswerte berechnet, was die Karte ebenfalls meldet.

### Maximieren
Diese Karte lässt sich als einzige maximieren. Das Symbol **Maximieren** im Kopf der Karte vergrössert sie auf den ganzen Bereich des Dashboards, ähnlich wie ein maximiertes Fenster; der Navigationsbaum links bleibt sichtbar. Die übrigen Karten werden dabei nur ausgeblendet und behalten ihre Daten. Mit dem Symbol **Wiederherstellen** oder der Taste Esc kehren Sie zur gewohnten Anordnung zurück. Die Maximierung wird nicht gespeichert und endet auch, wenn Sie **Dashboard bearbeiten** wählen oder den Mandanten wechseln. Das Diagramm passt sich der Grösse an, ebenso wenn Sie danach den Trennbalken verschieben oder das Fenster verändern.

## Rebalancing-Überwachung
Die Karte zeigt, ob die Strategie, die Sie der [Portfolioüberwachung]({{% relref "/algoalert/algo" %}}#portfolioüberwachung) zugewiesen haben, Aufmerksamkeit braucht. Sie steht nur zur Verfügung, wenn der regelbasierte Handel auf dieser Instanz eingeschaltet ist, und hat keine Einstellungen. Die Karte rechnet nicht selbst, sondern fasst die letzte tägliche Auswertung zusammen; das Öffnen des Dashboards bewertet also keine Positionen neu. Auch wenn Sie gerade in einer Simulationsumgebung arbeiten, zeigt die Karte die Überwachung Ihres eigenen Portfolios.

Ist keine Strategie zugewiesen, erscheint **Der Überwachung ist keine Strategie-Hierarchie zugewiesen.**, und wurde die zugewiesene Strategie noch nicht ausgewertet, **Die überwachte Strategie-Hierarchie wurde noch nicht ausgewertet.** Andernfalls nennt die Karte den Namen der Strategie und einen von drei Zuständen:

- **Nichts zu tun** bedeutet, dass die letzte Auswertung kein Geschäft vorschlägt.
- **Stichtag fällig** nennt die Anzahl vorgeschlagener Käufe, Verkäufe und blockierter Geschäfte. An einem Stichtag der [Portfolio-Neugewichtung]({{% relref "/algoalert/strategy/rebalancing" %}}) sollten Sie handeln.
- **Abweichung über der Toleranz, gehandelt wird am nächsten Stichtag** bedeutet, dass die Aufteilung zwar von den Zielen abweicht, der nächste Stichtag aber noch nicht erreicht ist. GT meldet die Abweichung, schlägt die Geschäfte aber erst am Stichtag vor.

Darunter folgen die Angaben **Bewertungsdatum**, **Nächster Stichtag** und **Grösste Abweichung einer Klasse (Pp.)** mit dem Namen der betroffenen Gruppe der Strategie, die Summen der vorgeschlagenen **Verkäufe** und **Käufe** in der Währung des Mandanten die Anzahl der **Mean-Reversion-Signale**, die ein Geschäft verlangen, sowie unter **Ausserhalb der Toleranz** die Anzahl der Anlageklassen, Wertpapiere und der Investitionsgrenze, die ihre Toleranz gerade überschreiten, siehe [Allokation ausserhalb der Toleranz]({{% relref "/algoalert/strategy/rebalancing" %}}#allokation-ausserhalb-der-toleranz). Eine Angabe ohne Wert wird weggelassen statt als null angezeigt. Es folgen höchstens drei der grössten vorgeschlagenen Geschäfte, Verkäufe vor Käufen, weil ein Kauf vor dem Verkauf, der ihn finanziert, die Investitionsgrenze überschreiten kann.

**Rebalancing-Bericht öffnen** führt zum Bericht [Anlageklassen mit Cash]({{% relref "/reportportfolio/securitycashaccountreport" %}}) mit der überwachten Strategie im Vergleich. Dort wird der Vergleich mit den aktuellen Beständen neu berechnet und zeigt alle Zeilen.
