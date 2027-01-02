---
title: "Marktkarte"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 40
archetype: "default"
---
Die Registerkarte **Marktkarte** zeigt die Aktien einer Watchlist als Treemap. Jedes Rechteck steht für eine Aktie. Seine **Fläche** entspricht der **Marktkapitalisierung** des Unternehmens, seine **Farbe** der **prozentualen Kursänderung** über die gewählte Periode: Rot steht für einen Verlust, Grün für einen Gewinn, Grau für eine unveränderte Aktie. So sehen Sie auf einen Blick, welche grossen Titel Ihre Watchlist am letzten Handelstag oder über einen längeren Zeitraum bewegen.

## Aufbau der Karte
Mit **Gruppierung** oberhalb der Karte wählen Sie, wie die Aktien zusammengefasst werden. Die Auswahl gilt für alle Watchlists, wird im Browser gespeichert und beim nächsten Öffnen wiederhergestellt. Beide Ansichten zeigen dieselben Aktien mit denselben Kursen.
- **Anlageklasse** gruppiert nach der **Unterkategorie der Anlageklasse**, bei Aktien also nach Land oder Region, etwa «Aktien USA» oder «Aktien Schweiz». Dies ist die Voreinstellung.
- **Sektor** gruppiert nach dem Wirtschaftssektor des Unternehmens, etwa «Gesundheit». So erkennen Sie, ob eine ganze Branche steigt oder fällt.

Mit **Periode** wählen Sie, über welchen Zeitraum die Kursänderung gilt: **1 Tag**, **5 Tage**, **1 Monat**, **3 Monate**, **6 Monate** oder **1 Jahr**. Voreingestellt ist **1 Tag**. Auch diese Auswahl gilt für alle Watchlists und bleibt im Browser gespeichert. Die Fläche ist bei jeder Periode die heutige Marktkapitalisierung, es ändert sich nur die Farbe.

Die Gruppen sind nach ihrer gesamten Marktkapitalisierung geordnet, innerhalb einer Gruppe die Aktien nach Fläche. Die Farbe einer Gruppe ist die Kursänderung ihrer Aktien, gewichtet mit deren Marktkapitalisierung am Anfang der Periode. So erhält eine stark gestiegene Aktie nicht allein wegen ihres Anstiegs mehr Gewicht. Ein Klick auf eine Gruppe zoomt in diese hinein, die Pfadleiste oberhalb der Karte führt wieder zurück.
Die Farbskala reicht bei einem Tag von −3 % über 0 % bis +3 %. Mit der Periode wird sie breiter: ±5 % bei 5 Tagen, ±10 % bei einem Monat, ±20 % bei 3 Monaten, ±30 % bei 6 Monaten und ±50 % bei einem Jahr. Dieselbe Farbe steht somit je nach Periode für eine andere Kursänderung. Stärkere Änderungen erhalten die Endfarbe, damit ein einzelner Ausreisser die übrigen Rechtecke nicht verblassen lässt. Die Kursänderung steht zusätzlich als Zahl auf jedem Rechteck, die Farbe ist also nie der einzige Träger der Information. Ist für eine Aktie ein Firmenlogo im Katalog vorhanden oder explizit zugewiesen, zeigt die Marktkarte dieses ebenfalls auf dem Rechteck an, siehe [Wertpapier und abgeleitetes Instrument](../../instrument/securityderived/#logo).
Fahren Sie mit der Maus über ein Rechteck, zeigt GT die Marktkapitalisierung in der **Hauptwährung** des Mandanten, die Kursänderung und den Zeitpunkt des Kurses. Mit der rechten Maustaste auf dem Rechteck einer Aktie öffnen Sie das Menü der Kurshistorie, siehe [Tagesendkurse als Liniengrafik](../../eodchart). Die Schaltfläche **Aktualisieren** lädt die aktuellen Kurse der Watchlist und zeichnet die Karte neu.

## Woher die Werte stammen
Die Fläche ist die Anzahl der Aktien multipliziert mit dem aktuellen Kurs, umgerechnet in die Hauptwährung zum neuesten Schlusskurs des Währungspaars. Die Anzahl der Aktien stammt aus den [Fundamentaldaten]({{% relref "/watchlistinstrument/watchlist/indicator#fundamentaldaten" %}}). Fehlt sie, verwendet GT ersatzweise die von Yahoo gelieferte Marktkapitalisierung. Die Kursänderung ist die Änderung in der Währung der Börsenkotierung, Wechselkurseffekte sind darin nicht enthalten.
Bei einer Periode von mehr als einem Tag vergleicht GT den aktuellen Kurs mit dem Schlusskurs am Anfang der Periode. War an diesem Tag kein Handel, gilt der letzte Schlusskurs davor, sofern er höchstens zehn Tage älter ist. **5 Tage** sind fünf Handelstage, also eine Kalenderwoche.
Bei der Periode **1 Tag** zeigt ausserhalb der Handelszeiten die Farbe die Änderung der letzten Handelssitzung der jeweiligen Börse. Eine Kursänderung, die mehr als eine Stunde hinter dem Referenzzeitpunkt zurückliegt, gilt als veraltet, und die Aktie wird nicht gezeichnet. Referenzzeitpunkt ist der neueste Kurs unter den Aktien der Watchlist, höchstens jedoch der Handelsschluss der jeweiligen Börse. Bei den längeren Perioden darf der Kurs bis zu vier Tage zurückliegen. Veraltet ist etwa ein Titel, der kaum gehandelt wird, oder eine Datenquelle, die seit mehreren Sitzungen ausfällt. Fehlen nach Börsenschluss gleich alle Aktien einer Börse mit nachbörslichem Handel, prüfen Sie beim Handelsplatz das Feld **Regulärer Handelsschluss**, siehe [Zwei Schlusszeiten]({{% relref "/basedata/stockexchange#zwei-schlusszeiten" %}}).

## Was nicht dargestellt wird
Berücksichtigt werden nur **Aktien als Direktanlage**. ETFs, Fonds, Anleihen und Währungspaare haben keine Marktkapitalisierung; ihre Anzahl nennt GT unterhalb der Karte. Aktien, die aus einem anderen Grund fehlen, sind dort unter **Nicht dargestellt** nach Grund aufgeführt:
- **keine aktuelle Kursänderung**, etwa weil bereits ein neuerer Schlusskurs als der Innertagkurs vorliegt. Dies betrifft nur die Periode **1 Tag**.
- **kein Kurs am Anfang der Periode**, etwa weil das Unternehmen erst später an die Börse ging oder die Kurshistorie eine Lücke hat.
- **Kursänderung ist veraltet**.
- **Marktkapitalisierung fehlt**.
- **Kurs oder Wechselkurs fehlt**.

## Einschränkungen
- Die Kursänderung enthält keine Dividenden. Über längere Perioden erscheint eine Aktie mit hoher Dividende deshalb schwächer als ihr tatsächlicher Ertrag. Auch eine Abspaltung kann wie ein Kursverlust aussehen.
- Für die Gewichtung der Gruppen nimmt GT an, dass die Anzahl der Aktien während der Periode gleich geblieben ist. Aktienrückkäufe und Kapitalerhöhungen verschieben das Gewicht leicht, die Kursänderung der einzelnen Aktie bleibt davon unberührt.
- Die Marktkapitalisierung von Yahoo wird von keiner zweiten Quelle bestätigt und ist so alt wie der letzte wöchentliche Abruf der Fundamentaldaten.
- Eine neu in die Watchlist aufgenommene Aktie hat erst nach dem nächsten Abruf der Fundamentaldaten eine Fläche und fehlt bis dahin unter **Nicht dargestellt**. Für Administratoren: Der Abruf ist die [Hintergrundaufgabe 56]({{% relref "/admindata/taskdatachangemonitor/taskdescription/pricedata#JOB56" %}}) im [Stapelverarbeitungs Monitor]({{% relref "/admindata/taskdatachangemonitor" %}}).
- Hat ein Unternehmen mehrere Aktiengattungen mit verschiedenen ISIN, erscheint es pro Gattung, und jedes Rechteck kann die Marktkapitalisierung des ganzen Unternehmens tragen. Mehrere Kotierungen derselben ISIN zeigt GT nur einmal, mit dem neuesten Kurs.
- Die Gruppierung nach Anlageklasse hängt von den gepflegten Anlageklassen ab. «Aktien Welt» erscheint beispielsweise als eigene Gruppe.
- Die Gruppierung nach Sektor ordnet jede Aktie genau einer Gruppe zu. Ist ihr Sektor nicht bekannt, steht sie unter **Nicht klassifiziert**; hat keiner ihrer Sektoren ein klares Übergewicht, unter **Diversifiziert**. Den hinterlegten Sektor sehen Sie in der [Sektorzuordnung des Wertpapiers]({{% relref "/watchlistinstrument/sectorpanel" %}}).
- Die Auswahl **Gruppierung** fehlt, wenn die [Sektorfunktion]({{% relref "/admindata/adminonly/lookthrough" %}}) auf dem Server ausgeschaltet ist.
