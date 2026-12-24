---
title: "Wertpapieraktion"
date: 2026-12-21T12:00:00+01:00
draft: false
weight: 65
archetype: "default"
---
Die Wertpapieraktion umfasst vier Anwendungsfälle. Bei **ISIN-Änderungen**, **Abspaltungen**, **Fusionen mit Barkomponente** und **Wertpapiertransfers** hilft GT Ihnen, die Bestände der betroffenen Wertpapiere und die dazugehörigen Geldbewegungen gemeinsam zu buchen.

{{% callout style="info" title="Künstliche Transaktionen" %}}
GT kann Verkaufs- und Kauftransaktionen für den Mandanten erzeugen. Bei einer Fusion können Sie auch eigene Buchungen verbinden. Dies ist eine Ausnahme vom Grundsatz, dass nur der Benutzer selbst Transaktionen erstellt. Die Auswertungen erkennen diese Systembuchungen: Die [Steuerhilfe Deutschland]({{% ref "/reportportfolio/germantax" %}}) führt bei einer ISIN-Änderung und einem Wertpapiertransfer die Käufe mit ihrem Kaufdatum und Einstand weiter, ohne einen Gewinn auszuweisen, und eine Abspaltung teilt den Einstand auf, statt einen Verkauf zu rechnen. In der Schweiz haben diese Transaktionen keinen Einfluss auf die Steuerberechnung.
{{% /callout %}}

{{% callout style="info" title="Transaktionslimit" %}}
Da ISIN-Änderung, Abspaltung, Fusion und Wertpapiertransfer Transaktionen erzeugen, werden sie abgelehnt, wenn der Klient das [Transaktionslimit pro Klient](../../transaction/) bereits erreicht hat. Liegt der Bestand noch darunter, wird die Aktion vollständig ausgeführt, auch wenn die Grenze dadurch geringfügig überschritten wird.
{{% /callout %}}

## Übersicht
Die Wertpapieraktionen werden als **TreeTable** unter **Basisdaten** im Navigationsbaum angezeigt. Der Baum hat zwei Wurzelknoten:
+ **Systemaktionen**: Vom Administrator erstellte, systemweite Aktionen. Eine **ISIN-Änderung** erfasst er, wenn ein Wertpapier eine neue ISIN erhält, eine **Abspaltung**, wenn die Aktionäre eines Unternehmens Anteile an einem oder mehreren neuen Unternehmen erhalten. Eine Abspaltung lässt sich aufklappen und zeigt darunter eine Zeile pro Zielwertpapier. Eine **Fusion mit Barkomponente** erfasst der Administrator, wenn eine Übernahme mit Bargeld, Aktien oder beidem abgegolten wird. Alle betroffenen Mandanten können die Aktion auf ihre Bestände anwenden.
+ **Eigene Transfers**: Vom Benutzer initiierte Transfers eines Wertpapiers von einem Depot in ein anderes innerhalb desselben Mandanten.

Unter **Systemaktionen** sehen Sie nur die Aktionen, die Ihren Mandanten betreffen. Das ist der Fall, wenn ein Depot am Aktionsdatum Stücke des alten Wertpapiers bzw. des Mutterwertpapiers hält, bei einer ISIN-Änderung auch, wenn Sie das alte Wertpapier nach dem Aktionsdatum noch gehandelt haben, sowie bei jeder Aktion, die Sie bereits angewendet haben. Bei einer Fusion zählt der Bestand am Ende des Vortags. Ein Administrator sieht alle Systemaktionen, weil er sie erfasst und pflegt. Er kann die Anzeige im Menü **Ansicht** mit **Nur Aktionen, die den eigenen Mandanten betreffen** auf die Aktionen seines eigenen Mandanten einschränken.

Ein Administrator sieht über der TreeTable zudem die Schaltfläche **Offene Hinweise**. Sie führt zu den Wertpapieren, für die ein Datenanbieter oder eine andere GTNet-Instanz eine noch nicht erfasste Wertpapieraktion meldet, siehe [Offene Hinweise]({{% ref "/basedata/securityaction/hints" %}}).

## Spalten der TreeTable
| Spalte | Beschreibung |
|--------|--------------|
| **Name** | Bezeichnung der Aktion bzw. des betroffenen Wertpapiers. |
| **Aktionstyp** | **ISIN-Änderung**, **Abspaltung** oder **Fusion mit Barkomponente** (bei Systemaktionen). |
| **Einstandsaufteilung** | Anteil des Einstands, der auf das Zielwertpapier übergeht (bei Abspaltungen). Die Zeile der Abspaltung zeigt die Summe über alle Zielwertpapiere. |
| **Deutsche steuerliche Einordnung** | Wie die Steuerhilfe Deutschland die Fusion oder das Zielwertpapier einer Abspaltung behandelt. |
| **Barbetrag je alte Aktie** | Barteil einer Fusion in der Währung der alten Aktie, ohne den Erlös für Bruchteile. |
| **Kursbasis** | Nur für Administratoren: ob die Kursquelle die Kurse des Mutterwertpapiers vor dem Ex-Tag für die Abspaltung bereinigt hat. **Ungeklärt** verlangt eine Prüfung, siehe [Kursbasis]({{% ref "/basedata/securityaction/spinoff" %}}#HISTORYBASIS). |
| **Alte ISIN** | Die bisherige ISIN des Wertpapiers, bei einer Abspaltung die ISIN des Mutterwertpapiers. |
| **Neue ISIN** | Die neue ISIN des Wertpapiers, bei einer Abspaltung die ISIN des Zielwertpapiers. Die Zeile der Abspaltung zeigt die ISINs aller Zielwertpapiere gekürzt. |
| **Aktionsdatum** | Datum, an dem die Aktion wirksam wird, bei einer Abspaltung der Ex-Tag. Für eine Fusion zählt der erste Schlusskurs des Nachfolgers ab diesem Datum bis zehn Tage danach. Fehlt bei einer ISIN-Änderung der Schlusskurs des Aktionsdatums, siehe [Kurs für das Paar]({{% ref "/basedata/securityaction/securityisinrename" %}}#kurs-für-das-paar). |
| **Aus Anzahl** | Splitfaktor-Zähler — gibt an, wie viele alte Anteile umgewandelt werden (z.B. 1 bei einer reinen ISIN-Änderung). Bei einer Abspaltung die Anzahl Anteile des Mutterwertpapiers, pro Zielwertpapier. |
| **Wird Anzahl** | Splitfaktor-Nenner — gibt an, wie viele neue Anteile daraus entstehen (z.B. 1 bei einer reinen ISIN-Änderung, 10 bei einem 1:10-Split). Bei einer Abspaltung die Anzahl Anteile des Zielwertpapiers, die dafür zugeteilt werden. |
| **Betroffene Mandanten (beim Erfassen)** | Anzahl der Mandanten, die beim Erfassen der Aktion betroffen waren (bei Systemaktionen). Der Wert wird danach nicht nachgeführt. |
| **Angewendet** | Anzahl der Mandanten, die die Aktion bereits angewendet haben. |
| **Status** | Aktueller Status der Aktion für den eingeloggten Benutzer. |
| **Einheiten** | Anzahl der transferierten Einheiten (bei Transfers). |
| **Kurs** | Verwendeter Kurs für die erzeugten Transaktionen. |

## Statuswerte
+ **Offen**: Die Aktion betrifft Ihren Mandanten und wurde noch nicht auf seine Bestände angewendet.
+ **Nicht betroffen**: Die Aktion betrifft Ihren Mandanten nicht, es gibt nichts anzuwenden. Diesen Status sieht nur ein Administrator, der alle Systemaktionen anzeigt.
+ **Angewendet**: Die Aktion wurde angewendet. Bei Fusionen können Depots auch übersprungen oder eigene Buchungen verbunden worden sein.
+ **Rückgängig gemacht**: Die Aktion wurde nach der Anwendung wieder rückgängig gemacht, die erzeugten Transaktionen wurden gelöscht.

## Detailseiten
+ [ISIN-Änderung]({{% ref "/basedata/securityaction/securityisinrename" %}}): Beschreibt den Ablauf bei einer Umbenennung der ISIN eines Wertpapiers.
+ [Abspaltung]({{% ref "/basedata/securityaction/spinoff" %}}): Beschreibt das Erfassen, Anwenden und Rückgängigmachen einer Abspaltung und die Aufteilung des Einstands.
+ [Fusion mit Barkomponente]({{% ref "/basedata/securityaction/merger" %}}) erklärt die Gegenleistung und die Entscheidung pro Depot.
+ [Wertpapiertransfer]({{% ref "/basedata/securityaction/securitytransfer" %}}): Beschreibt den Transfer eines Wertpapiers zwischen Depots.
+ [Offene Hinweise]({{% ref "/basedata/securityaction/hints" %}}): Beschreibt für Administratoren die Arbeitsliste der fehlenden Wertpapieraktionen.
