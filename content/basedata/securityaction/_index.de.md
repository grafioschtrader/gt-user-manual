---
title: "Wertpapieraktion"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 65
archetype: "default"
---
Die Wertpapieraktion umfasst vier Anwendungsfälle. Bei **ISIN-Änderungen**, **Abspaltungen**, **Fusionen mit Barkomponente** und **Wertpapiertransfers** hilft GT Ihnen, die Bestände der betroffenen Wertpapiere und die dazugehörigen Geldbewegungen gemeinsam zu buchen.

{{% callout style="info" title="Künstliche Transaktionen" %}}
GT kann Verkaufs- und Kauftransaktionen für den Mandanten erzeugen. Haben Sie einen Vorgang bereits selbst gebucht, verbindet GT Ihre Buchungen mit der Aktion, statt eigene zu erzeugen. Dies ist eine Ausnahme vom Grundsatz, dass nur der Benutzer selbst Transaktionen erstellt. Die Auswertungen erkennen diese Systembuchungen: Die [Steuerhilfe Deutschland]({{% ref "/reportportfolio/germantax" %}}) führt bei einer ISIN-Änderung und einem Wertpapiertransfer die Käufe mit ihrem Kaufdatum und Einstand weiter, ohne einen Gewinn auszuweisen, und eine Abspaltung teilt den Einstand auf, statt einen Verkauf zu rechnen. In der Schweiz haben diese Transaktionen keinen Einfluss auf die Steuerberechnung.
{{% /callout %}}

{{% callout style="info" title="Transaktionslimit" %}}
Da ISIN-Änderung, Abspaltung, Fusion und Wertpapiertransfer Transaktionen erzeugen, werden sie abgelehnt, wenn der Klient das [Transaktionslimit pro Klient](../../transaction/) bereits erreicht hat. Liegt der Bestand noch darunter, wird die Aktion vollständig ausgeführt, auch wenn die Grenze dadurch geringfügig überschritten wird.
{{% /callout %}}

## Übersicht
Die Wertpapieraktionen finden Sie unter **Basisdaten** im Navigationsbaum. Die Ansicht besteht aus zwei Tabellen:
+ **Wertpapieraktion**: Vom Administrator erstellte, systemweite Aktionen. Eine **ISIN-Änderung** erfasst er, wenn ein Wertpapier eine neue ISIN erhält, eine **Abspaltung**, wenn die Aktionäre eines Unternehmens Anteile an einem oder mehreren neuen Unternehmen erhalten. Eine Abspaltung lässt sich aufklappen und zeigt darunter eine Zeile pro Zielwertpapier. Eine **Fusion mit Barkomponente** erfasst der Administrator, wenn eine Übernahme mit Bargeld, Aktien oder beidem abgegolten wird. Alle betroffenen Mandanten können die Aktion auf ihre Bestände anwenden.
+ **Eigene Transfers**: Vom Benutzer initiierte Transfers eines Wertpapiers von einem Depot in ein anderes innerhalb desselben Mandanten.

In der Tabelle **Wertpapieraktion** sehen Sie nur die Aktionen, die Ihren Mandanten betreffen. Das ist der Fall, wenn ein Depot am Aktionsdatum Stücke des alten Wertpapiers bzw. des Mutterwertpapiers hält, bei einer ISIN-Änderung auch, wenn Sie das alte Wertpapier nach dem Aktionsdatum noch gehandelt haben, sowie bei jeder Aktion, die Sie bereits angewendet haben. Bei einer Fusion zählt der Bestand am Ende des Vortags. Ein Administrator sieht alle Aktionen, weil er sie erfasst und pflegt. Er kann die Anzeige im Menü **Ansicht** mit **Nur Aktionen, die den eigenen Mandanten betreffen** auf die Aktionen seines eigenen Mandanten einschränken. GT merkt sich diese Einstellung im Browser, sie gilt also auch beim nächsten Öffnen der Ansicht.

Ein Administrator erfasst eine neue Aktion über das Kontextmenü der Tabelle oder über das Menü **Bearbeiten**. Er muss dafür keine Zeile auswählen. Ist eine Zeile ausgewählt, öffnet sich der Dialog bereits mit deren Wertpapier: nach einer ISIN-Änderung oder Fusion mit dem neuen Wertpapier, bei einer Abspaltung mit dem Mutterwertpapier und bei einer Gruppe mit dem heutigen Wertpapier. Er kann im Dialog ein anderes Wertpapier wählen.

Ein Administrator sieht über der Tabelle zudem die Schaltfläche **Offene Hinweise**. Sie führt zu den Wertpapieren, für die ein Datenanbieter oder eine andere GTNet-Instanz eine noch nicht erfasste Wertpapieraktion meldet, siehe [Offene Hinweise]({{% ref "/basedata/securityaction/hints" %}}).

### Mehrere Aktionen eines Wertpapiers
Die Aktionen stehen in einer **TreeTable**, die neuesten zuerst. Bei mehr als 20 Einträgen verteilt GT sie auf Seiten. Unter der Tabelle wählen Sie, ob eine Seite 20, 30, 50 oder 100 Einträge zeigt; eine Gruppe zählt dabei als ein Eintrag. GT merkt sich auch diese Wahl im Browser. Ein Wertpapier kann im Lauf der Jahre mehrere Aktionen haben, zum Beispiel bei jedem Reverse Split eine neue ISIN. Ab zwei Aktionen fasst GT sie unter dem ursprünglichen Wertpapier zu einer Gruppe zusammen, die Sie aufklappen können. Eine einzelne Aktion steht ohne Gruppe in der Tabelle.

+ Die Zeile der Gruppe zeigt den heutigen Namen mit der Anzahl Aktionen in Klammern, die ursprüngliche und die heutige ISIN sowie das Datum der neuesten Aktion.
+ Ihr Status ist **Offen**, sobald Ihr Mandant eine der Aktionen noch anwenden muss. Anwenden können Sie nur die einzelnen Aktionen in der Gruppe.
+ Zu einer Gruppe verbinden nur ISIN-Änderungen. Abspaltungen und Fusionen stehen beim Wertpapier, von dem sie ausgehen. Spätere Aktionen des Zielwertpapiers bilden einen eigenen Eintrag.

## Offene Aktionen der Reihe nach ausführen {#PENDINGACTIONS}
Betreffen Sie offene Aktionen, steht über der Tabelle die Schaltfläche **Wertpapieraktionen ausführen** mit ihrer Anzahl. Sie öffnet einen Dialog, der Sie durch zusammengehörende Aktionen führt, etwa eine ISIN-Änderung und zwei spätere Abspaltungen desselben Unternehmens. Das erspart Ihnen, die richtige Reihenfolge selbst herauszufinden. Betreffen die Aktionen mehrere Wertpapiere, wählen Sie oben das Wertpapier.

```mermaid
graph TD
    A["Wertpapieraktionen ausführen"] --> B["Vorschau des nächsten Schrittes"]
    B --> C{"Stimmt sie?"}
    C -- ja --> D["Anwenden"]
    C -- "noch nicht entscheiden" --> E["Später: Schritt bleibt offen"]
    D --> F{"Weiterer Schritt?"}
    F -- ja --> B
    F -- nein --> G["Alles ausgeführt"]
```

Der Dialog listet alle Schritte nach Datum auf und zeigt für den ersten offenen die Vorschau. Sie ist dieselbe wie im Kontextmenü der einzelnen Aktion: für die [ISIN-Änderung]({{% ref "/basedata/securityaction/securityisinrename" %}}#isin-änderung-anwenden), die [Abspaltung]({{% ref "/basedata/securityaction/spinoff" %}}#vorschau-prüfen-und-anwenden) und die [Fusion]({{% ref "/basedata/securityaction/merger" %}}#fusion-anwenden). Eine Vorschau für spätere Schritte gibt es nicht, weil deren Stückzahl aus dem vorigen Schritt folgt. Nach jedem Schritt können Sie aufhören. Die ausgeführten Schritte bleiben gebucht, und der Dialog fährt beim nächsten Öffnen beim ersten offenen Schritt fort.

{{% callout style="warning" title="Später ist nicht Überspringen" %}}
Mit **Später** schliessen Sie den Dialog, und der Schritt bleibt offen. **Überspringen** in der Vorschau einer Abspaltung oder Fusion ist dagegen ein Entscheid: GT bucht für dieses Depot nichts, und die Aktion gilt danach als angewendet. Zurücknehmen lässt sich das nur, indem Sie die Aktion rückgängig machen.
{{% /callout %}}

Zuweilen lässt sich ein Schritt noch nicht ausführen, und der Dialog nennt den Grund. Lädt GT die Kurse des Mutterwertpapiers gerade neu, warten Sie einige Minuten und wählen **Nochmals versuchen**. Fehlt die [Kursbasis]({{% ref "/basedata/securityaction/spinoff" %}}#HISTORYBASIS) einer späteren Abspaltung, muss ein Administrator sie zuerst festlegen.

## Spalten der Wertpapieraktionen
| Spalte | Beschreibung |
|--------|--------------|
| **Name** | Bezeichnung der Aktion bzw. des betroffenen Wertpapiers. |
| **Aktionstyp** | **ISIN-Änderung**, **Abspaltung** oder **Fusion mit Barkomponente**. |
| **Einstandsaufteilung** | Anteil des Einstands, der auf das Zielwertpapier übergeht (bei Abspaltungen). Die Zeile der Abspaltung zeigt die Summe über alle Zielwertpapiere. |
| **Deutsche steuerliche Einordnung** | Wie die Steuerhilfe Deutschland die Fusion oder das Zielwertpapier einer Abspaltung behandelt. |
| **Barbetrag je alte Aktie** | Barteil einer Fusion in der Währung der alten Aktie, ohne den Erlös für Bruchteile. |
| **Kursbasis** | Nur für Administratoren: ob die Kursquelle die Kurse des Mutterwertpapiers vor dem Ex-Tag für die Abspaltung bereinigt hat. **Ungeklärt** verlangt eine Prüfung, siehe [Kursbasis]({{% ref "/basedata/securityaction/spinoff" %}}#HISTORYBASIS). |
| **Alte ISIN** | Die bisherige ISIN des Wertpapiers, bei einer Abspaltung die ISIN des Mutterwertpapiers. |
| **Neue ISIN** | Die neue ISIN des Wertpapiers, bei einer Abspaltung die ISIN des Zielwertpapiers. Die Zeile der Abspaltung zeigt die ISINs aller Zielwertpapiere gekürzt. |
| **Aktionsdatum** | Datum, an dem die Aktion wirksam wird, bei einer Abspaltung der Ex-Tag. Für eine Fusion zählt der erste Schlusskurs des Nachfolgers ab diesem Datum bis zehn Tage danach. Fehlt bei einer ISIN-Änderung der Schlusskurs des Aktionsdatums, siehe [Kurs für das Paar]({{% ref "/basedata/securityaction/securityisinrename" %}}#kurs-für-das-paar). |
| **Aus Anzahl** | Splitfaktor-Zähler — gibt an, wie viele alte Anteile umgewandelt werden (z.B. 1 bei einer reinen ISIN-Änderung). Bei einer Abspaltung die Anzahl Anteile des Mutterwertpapiers, pro Zielwertpapier. |
| **Wird Anzahl** | Splitfaktor-Nenner — gibt an, wie viele neue Anteile daraus entstehen (z.B. 1 bei einer reinen ISIN-Änderung, 10 bei einem 1:10-Split). Bei einer Abspaltung die Anzahl Anteile des Zielwertpapiers, die dafür zugeteilt werden. |
| **Betroffene Mandanten (beim Erfassen)** | Anzahl der Mandanten, die beim Erfassen der Aktion betroffen waren. Der Wert wird danach nicht nachgeführt. |
| **Angewendet** | Anzahl der Mandanten, die die Aktion bereits angewendet haben. |
| **Status** | Aktueller Status der Aktion für den eingeloggten Benutzer. |

Die Tabelle **Eigene Transfers** zeigt **Name**, **Transferdatum**, **Anzahl** und den **Kurs**, der für die erzeugten Transaktionen verwendet wurde.

## Statuswerte
+ **Offen**: Die Aktion betrifft Ihren Mandanten und wurde noch nicht auf seine Bestände angewendet.
+ **Nicht betroffen**: Die Aktion betrifft Ihren Mandanten nicht, es gibt nichts anzuwenden. Diesen Status sieht nur ein Administrator, der alle Aktionen anzeigt.
+ **Angewendet**: Die Aktion wurde angewendet. Dabei können bei Abspaltungen und Fusionen Depots auch übersprungen und bei allen drei Arten eigene Buchungen verbunden worden sein.
+ **Rückgängig gemacht**: Die Aktion wurde nach der Anwendung wieder rückgängig gemacht, die erzeugten Transaktionen wurden gelöscht. Verbundene eigene Buchungen bleiben bestehen.

## Detailseiten
+ [ISIN-Änderung]({{% ref "/basedata/securityaction/securityisinrename" %}}): Beschreibt den Ablauf bei einer Umbenennung der ISIN eines Wertpapiers.
+ [Abspaltung]({{% ref "/basedata/securityaction/spinoff" %}}): Beschreibt das Erfassen, Anwenden und Rückgängigmachen einer Abspaltung und die Aufteilung des Einstands.
+ [Fusion mit Barkomponente]({{% ref "/basedata/securityaction/merger" %}}) erklärt die Gegenleistung und die Entscheidung pro Depot.
+ [Wertpapiertransfer]({{% ref "/basedata/securityaction/securitytransfer" %}}): Beschreibt den Transfer eines Wertpapiers zwischen Depots.
+ [Offene Hinweise]({{% ref "/basedata/securityaction/hints" %}}): Beschreibt für Administratoren die Arbeitsliste der fehlenden Wertpapieraktionen.
