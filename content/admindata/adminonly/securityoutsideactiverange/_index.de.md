---
title: "Handel ausserhalb aktivem Zeitraum"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 70
aliases: ["/admindata/securityoutsideactiverange/"]
archetype: "default"
---
Jedes Wertpapier hat einen aktiven Zeitraum von **Handel ab** bis **Aktiv bis Datum**. Nur für diese Tage liefern die Kursanbieter Kurse. Liegt eine Transaktion davor oder danach, oder hält ein Mandant das Wertpapier über das **Aktiv bis Datum** hinaus, so fehlen dem [Periodenertrag]({{% relref "/reportportfolio/periodperformance" %}}) Kurse, die sich nicht laden lassen. Der Mandant sieht diese Tage in der Ansicht [Fehlende Tagesendkurse]({{% relref "/reportportfolio/periodperformance/missingeod" %}}) orange markiert. Die Ansicht **Handel ausserhalb aktivem Zeitraum** listet diese Fälle über alle Mandanten hinweg auf. Sie finden sie unter **Administrative Daten** im Eintrag **Nur Admin** als Reiter **Handel ausserhalb aktivem Zeitraum**. Nur Administratoren sehen sie.

Berücksichtigt werden nur die Transaktionen und Bestände gewöhnlicher Mandanten. Simulationsumgebungen zählen nicht, weil sie die Daten ihres Mandanten nur wiederholen. Ein Wertpapier verschwindet aus der Liste, sobald sein aktiver Zeitraum alle Transaktionen umfasst und kein Bestand mehr nach dem Ende offen ist.

## Wertpapiere
Die obere Tabelle zeigt pro Wertpapier eine Zeile mit **Name**, **ISIN**, **Währung**, **Handel ab** und **Aktiv bis Datum**. **Erstmals ausserhalb** und **Letztmals ausserhalb** nennen das früheste und das späteste Transaktionsdatum ausserhalb des Zeitraums, also die Tage, die der Zeitraum umfassen müsste. **Vor Beginn** und **Nach Ende** zählen die Transaktionen aller Mandanten vor bzw. nach dem Zeitraum, **Offen nach Ende** die Bestände, die nach dem Ende noch offen sind, und **Mandanten** die Anzahl der betroffenen Mandanten.

**Max. Tage ausserhalb** ist die grösste Anzahl Tage, die eine Transaktion vor **Handel ab** oder nach dem **Aktiv bis Datum** liegt. Die Tabelle ist nach dieser Spalte absteigend sortiert. Eine Rückzahlung, die ein oder zwei Tage nach dem letzten Handelstag gebucht wurde, ergibt einen kleinen Wert und ist bei Anleihen als Direktanlage der Normalfall. Ein Wert von mehreren Wochen weist dagegen auf einen falschen aktiven Zeitraum oder ein falsches Transaktionsdatum hin. Hat ein Wertpapier nur offene Bestände nach dem Ende, bleibt die Spalte leer.

Zusätzlich sind die Zellen von **Handel ab** und **Aktiv bis Datum** umso röter eingefärbt, je weiter eine Transaktion vor bzw. nach diesem Datum liegt. So erkennen Sie sofort, an welchem Ende des Zeitraums das Problem liegt. Ein oder zwei Tage ergeben ein blasses Rot, ab etwa zwei Monaten ist die Zelle voll rot.

## Transaktionen und offene Positionen
Wählen Sie ein Wertpapier aus, so zeigt die untere Tabelle seine Transaktionen ausserhalb des Zeitraums und seine nach dem Ende offenen Bestände. Die Spalte **Art** unterscheidet **Transaktion vor Beginn**, **Transaktion nach Ende** und **Offen nach Ende**. Dazu kommen **Klientenname**, **Spitzname** mit den Spitznamen der Benutzer mit Schreibrecht, die eine Nachricht erreichen würde, **Transaktionsdatum**, **Transaktionstyp**, **Anzahl**, **Kurs**, **Name Portfolio bzw. Bank** und **Name Depot**. Bei einem offenen Bestand steht unter **Anzahl** der noch gehaltene Bestand.

## Kontextmenü
Das Kontextmenü beider Tabellen bezieht sich auf das ausgewählte Wertpapier:
- **Bearbeiten Wertpapier…** öffnet den gewohnten Dialog des Wertpapiers, etwa um nach dem Laden der fehlenden Kurse von einem anderen Datenanbieter den aktiven Zeitraum zu erweitern. Nach dem Speichern wird die Liste neu geladen.
- **Aktiv bis Datum verlängern…** erscheint nur, wenn das Wertpapier Transaktionen nach dem Ende hat. Siehe unten.
- **Hinweis an alle Mandanten senden…** schreibt allen betroffenen Mandanten. **Hinweis an diesen Mandanten senden…** erscheint, wenn in der unteren Tabelle eine Zeile ausgewählt ist, und schreibt nur deren Mandanten.
- Darauf folgen die Kursansichten des Wertpapiers, die im unteren Anzeigebereich geöffnet werden, sowie **Hyperlink Handelsplatz** und **Produkt Hyperlink**. Auf diesen Seiten lassen sich etwa der letzte Handelstag oder die Rückzahlung nachschlagen. Ein Link ohne hinterlegte Adresse ist ausgegraut.

Welche Massnahme passt, hängt von der Art der Abweichung ab:
```mermaid
graph TD
    A[Wertpapier in der Liste] --> B{Art der Abweichung}
    B -->|Transaktion wenige Tage nach Ende, z.B. Rückzahlung| C[Aktiv bis Datum verlängern]
    B -->|Kurse bei anderem Datenanbieter verfügbar| D[Wertpapier bearbeiten: Datenanbieter wechseln und Zeitraum erweitern]
    B -->|Transaktionsdatum vermutlich falsch| E[Hinweis an den Mandanten senden]
    B -->|Bestand nach Ende noch offen| F[Hinweis an den Mandanten senden: Rückzahlung oder Verkauf buchen]
```

### Aktiv bis Datum verlängern
Bei einer Anleihe als Direktanlage enden die Kursdaten oft am letzten Handelstag, während die Rückzahlung und der letzte Zins ein bis zwei Tage später gebucht werden. Für diese Tage fehlen dann die Kurse. Der Dialog **Aktiv bis Datum verlängern** behebt diesen Fall in einem Schritt: Er verschiebt das **Aktiv bis Datum** des Wertpapiers und ergänzt die fehlenden Kurse bis zum neuen Datum. Beide Werte sind vorgegeben und lassen sich überschreiben:
- **Neues Aktiv bis Datum** ist das Datum der letzten Transaktion nach dem bisherigen Ende. Es darf weder vor dem bisherigen Ende noch nach heute liegen.
- **Schlusskurs der ergänzten Kurse** ist der Kurs des letzten Verkaufs nach dem Ende, bei einer Anleihe also die Rückzahlung. Gibt es keinen solchen Verkauf, wird bei einer Anleihe 100 vorgeschlagen, sonst der letzte Schlusskurs.

Nach **Absenden** erhält jeder Handelstag der Börse nach dem letzten vorhandenen Kurs und nach dem bisherigen Ende bis zum neuen Datum einen Kurs mit diesem Schlusskurs. Eine Meldung nennt die Anzahl der ergänzten Kurse. Der Periodenertrag der betroffenen Mandanten berücksichtigt die neuen Kurse bei seiner nächsten Aktualisierung von selbst.

{{% callout info %}}
Eine Lücke vor dem bisherigen **Aktiv bis Datum** füllt der Dialog nicht. Sie ist ein gewöhnlicher fehlender Kurs und bleibt in der Ansicht [Fehlende Tagesendkurse]({{% relref "/reportportfolio/periodperformance/missingeod" %}}) sichtbar, wo sie etwa durch lineares Befüllen behoben werden kann. Für Wertpapiere ohne Marktwert, etwa ein Festgeld, und für abgeleitete Instrumente steht der Dialog nicht zur Verfügung, weil ihre Kurse nicht mit einem festen Schlusskurs ergänzt werden können.
{{% /callout %}}

### Hinweis an Mandanten
Manche Fälle kann nur der Mandant selbst beheben, etwa ein falsch erfasstes Transaktionsdatum oder eine nicht gebuchte Rückzahlung. Der Dialog **Hinweis zu fehlenden Kursdaten** nennt unter **Empfänger** die Mandanten mit den Spitznamen ihrer Benutzer und zeigt den Text, den der erste von ihnen erhalten wird. Der Text ist fest vorgegeben: Er nennt das Wertpapier mit seinem aktiven Zeitraum, listet die betroffenen Transaktionen und offenen Bestände des Mandanten auf und beschreibt, was zu tun ist. Unter **Kommentar** können Sie eine eigene Bemerkung von höchstens 1000 Zeichen anfügen, die unter einer eigenen Überschrift erscheint.

Jeder Benutzer mit Schreibrecht erhält die Nachricht in seiner eigenen Sprache, entsprechend seiner Einstellung zur Weiterleitung persönlicher Nachrichten der Administration. Eine Meldung nennt die Anzahl der gesendeten Nachrichten und gegebenenfalls die Mandanten, an die nicht zugestellt werden konnte. Hat ein Mandant das Problem inzwischen selbst behoben, wird der ganze Versand abgelehnt, bevor eine Nachricht hinausgeht.
