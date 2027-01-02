---
title: "DEGIRO-Kontoauszug"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 27
archetype: "default"
---
GT liest den **Kontoauszug** von DEGIRO (`Account.csv`) so ein, wie DEGIRO ihn liefert. Daraus entstehen Käufe, Verkäufe, Dividenden mit Steuern, Gebühren, Zinsen, Ein- und Auszahlungen sowie Währungswechsel. Der Kontoauszug enthält alle Buchungen, eine zweite Datei ist nicht nötig. Die Datei darf vor dem Hochladen nicht bearbeitet, umsortiert oder in einer Tabellenkalkulation neu gespeichert werden, denn GT prüft sie anhand der laufenden Salden.
## Voraussetzungen
- **Vorlage**: In der [Import Vorlagengruppe]({{% relref "/basedata/imptranstemplate" %}}) «DEGIRO» muss die Importvorlage «Kontoauszug (Account.csv)» vorhanden sein. Eine Neuinstallation enthält sie nicht. Sie liegt im Projekt [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) und gilt für deutschsprachige Kontoauszüge.
- **Handelsplattform Plan**: Das Depot muss mit einem Handelsplattform Plan verknüpft sein, der die Vorlagengruppe «DEGIRO» verwendet.
- **Konten**: Das Portfolio braucht für **jede Währung** im Kontoauszug ein Bankkonto, bei einem Kunden aus der Schweiz meist neben CHF auch USD und EUR.
- **Beginn bei der Kontoeröffnung**: Der erste Export beginnt mit der Eröffnung des Kontos. Sonst fehlen der Anfangssaldo und der Bestand, und Verkäufe lassen sich nicht buchen.
- **Überziehung**: DEGIRO belastet Gebühren in EUR, bevor der Wechsel nach EUR gebucht ist, und wechselt Dividenden, die in GT erst im zweiten Durchgang entstehen. Erlauben Sie deshalb für die Dauer des Imports auf den Fremdwährungskonten die Überziehung, indem Sie einen **Sollzins** von 0 eintragen. Leeren Sie das Feld danach wieder.
## Ablauf
Der erste Import läuft in **zwei Durchgängen**. DEGIRO nennt bei einer Dividende weder die Anzahl noch den Ex-Tag. GT bestimmt die Anzahl aus dem Bestand des Depots, und dieser stimmt erst, wenn die früheren Käufe und Verkäufe gebucht sind.
{{< mermaid >}}
graph TD
    A[Kontoauszug hochladen] --> B[Fehlende Wertpapiere erfassen und zuordnen]
    B --> C[Erster Durchgang: Handel und Kontobuchungen]
    C --> D[Kapitalmassnahmen selbst erfassen und Position löschen]
    D --> E[Zweiter Durchgang: Dividenden sind jetzt transaktionsfähig]
    E --> F[Salden mit dem Kontoauszug vergleichen]
{{< /mermaid >}}
Wählen Sie in beiden Durchgängen die Positionen aus, die **Transaktionsfähig** sind, und führen Sie **Erstelle Transaktionen** aus. Nach dem ersten Durchgang bestimmt GT die offenen Dividenden neu. Eine Dividende bleibt offen, solange ein früherer Kauf oder Verkauf oder eine Kapitalmassnahme desselben Wertpapiers in der Importgruppe offen ist.
### Dividenden, die offen bleiben
GT kennt den Ex-Tag, wenn die Dividende mit ihrem Zahltag beim Wertpapier erfasst ist. Andernfalls verwendet GT den Bestand nur, wenn er sich in den 45 Tagen vor der Valuta nicht verändert hat. Haben Sie in dieser Zeit gehandelt, bleibt die Dividende offen, und Sie erfassen die Transaktion selbst. Der gutgeschriebene Betrag wird auch dann übernommen, wenn die Dividende in einer anderen Währung als jener des Wertpapiers bezahlt wurde.
### Kapitalmassnahmen
Splits, Abspaltungen, Übernahmen und Barausgleiche bucht der Import nicht, sondern meldet sie als Importposition mit Grund. Erfassen Sie die Massnahme in GT, samt dem Betrag auf der Position, und **löschen** Sie danach die Position. Vorher bleiben spätere Dividenden dieses Wertpapiers offen. Ein Verkauf nach einem Split lässt sich erst buchen, wenn der Split erfasst ist.
### Was GT zusammenfasst
Gebühren und Zinsen werden pro Tag und Währung zu einer Buchung summiert. Teilausführungen eines Auftrags ergeben eine Transaktion. Stornierte und neu gebuchte Dividenden werden verrechnet. Die Überträge zum Geldkonto bei der flatex Bank entfallen, weil der Saldo des Kontoauszugs dieses Geld bereits enthält. Die täglichen Preisänderungen des früheren Geldmarktfonds bucht GT als Zinsen.
## Positionen mit Fehler
Was GT nicht sicher zuordnen kann, wird gemeldet und nicht geraten. Der Betrag einer solchen Position fehlt im Konto, bis Sie ihn selbst erfassen.
- **Unbekannter Buchungstext**: Die Importvorlage kennt den Text nicht. Eine zusätzliche Zeile **bookingText** in der [Importvorlage für CSV]({{% relref "/basedata/imptranstemplate/createimptranstemplate/csv" %}}) genügt, danach laden Sie die Datei erneut hoch.
- **Auftrag nicht auswertbar**: Anzahl mal Kurs ergibt nicht den gebuchten Betrag. Das betrifft Optionen, Termingeschäfte und Anleihen mit Prozentkurs. Sie werden vom Import nicht unterstützt.
- **Dividende oder Steuer nicht zuordenbar**: Meist handelt es sich um die Korrektur einer Quellensteuer, deren Dividende in einem früheren Export steht. Passen Sie die Steuer der gebuchten Dividende an.
- **Der Saldo ändert sich um einen Betrag, den keine Buchung erklärt**: In Kontoauszügen bis 2020 kommen vereinzelt solche Sprünge von wenigen Rappen vor.
- **Gegenbuchung fehlt**: Zu einem Währungswechsel oder einem Übertrag zur flatex Bank fehlt die zweite Zeile, oder mehrere Wechsel derselben Minute lassen sich nicht eindeutig trennen.

Passen die Salden der Datei mehrheitlich nicht zu den Buchungen, wird die ganze Datei abgelehnt. Eine Datei wird immer vollständig oder gar nicht übernommen.
## Weitere Exporte einlesen
Zeiträume dürfen sich überlappen, wenn **ganze Tage** exportiert werden. Bereits gebuchte Positionen erscheinen mit **Hat vielleicht Transaktion** und werden nicht nochmals gebucht. Zwei gleich hohe Einzahlungen oder Überträge am selben Tag hält GT ebenfalls für dieselbe Buchung. Geben Sie die zweite mit **Übergehe die vielleicht Transaktion** frei. Hat DEGIRO die Steuer einer bereits gebuchten Dividende nachträglich korrigiert, kann auch die neu berechnete Dividende so gekennzeichnet sein. Passen Sie dann die Steuer der gebuchten Dividende an. Buchen Sie für denselben Zeitraum nicht zusätzlich den Transaktionsexport von DEGIRO (`Transactions.csv`).

Ein langer Kontoauszug kann die Grenze für Importpositionen überschreiten, standardmässig 2000 pro Importgruppe, oder die Grenze für die Zeilen einer CSV-Datei. Exportieren Sie dann kürzere Zeiträume, und importieren Sie den ältesten zuerst.
## Abweichungen vom Saldo des Kontoauszugs
DEGIRO rechnet genauer, als der Kontoauszug zeigt. GT bucht die gedruckten Beträge, und das Konto weicht über Jahre um einige Rappen ab. Eine Korrektur der Quellensteuer, die DEGIRO oft erst ein Jahr später bucht, rechnet GT der Dividende zu, sofern beide in derselben Datei stehen. Bis zum Tag der Korrektur weicht der Saldo dann um diesen Betrag ab.
{{% callout note %}}
Der Aufbau der Kontoauszüge ab 2021 mit Geldkonto bei der flatex Bank ist bisher nur aus PDF-Dokumenten bekannt. Prüfen Sie bei solchen Auszügen die Positionen mit Fehler und den Endsaldo besonders sorgfältig.
{{% /callout %}}
