---
title: "KI und Sprachmodelle"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
GT kommt auf zwei Arten mit künstlicher Intelligenz in Berührung. Entweder **fragt GT ein Sprachmodell**, etwa um einen fehlenden Wert zu einem Wertpapier vorzuschlagen. Oder **Ihr KI-Assistent fragt GT**, etwa wenn Sie Claude oder ChatGPT nach Ihren Dividenden fragen. Die beiden Richtungen sind voneinander unabhängig: Sie können nur eine, beide oder keine verwenden. Nach der Installation ist keine von beiden eingerichtet, und GT funktioniert ohne sie vollständig.
```mermaid
graph LR
    subgraph R2["Ihr KI-Assistent fragt GT"]
        S2(["Sie"]) -->|"stellen eine Frage"| K2["Ihr KI-Assistent<br>mit eigenem Sprachmodell<br>z.B. Claude oder ChatGPT"]
        K2 -->|"liest Ihre Daten"| G2["MCP-Server von GT"]
    end
    subgraph R1["GT fragt ein Sprachmodell"]
        S1(["Sie"]) -->|"verlangen einen Vorschlag<br>oder eine Recherche"| G1["GT"]
        G1 -->|"fragt mit Ihrem<br>Sprachmodell-Schlüssel"| L1["Sprachmodell<br>z.B. von Anthropic, OpenAI oder Gemini"]
    end
```
## Die beiden Richtungen im Vergleich
| | GT fragt ein Sprachmodell | Ihr KI-Assistent fragt GT |
|---|---|---|
| **Beispiel** | GT schlägt die Gesamtkostenquote eines ETF vor. | «Welche Dividenden habe ich 2025 erhalten?» |
| **Wo Sie arbeiten** | In der Benutzeroberfläche von GT | Im Assistenten |
| **Was es braucht** | Einen [Sprachmodell-Schlüssel]({{% relref "/intro/settings/ai/providerkeys" %}}) Ihres Mandanten | Einen vom Administrator geöffneten MCP-Server und Ihre [Erlaubnis für den Assistenten]({{% relref "/intro/settings/ai/assistant/connection" %}}) |
| **Menüpunkt unter Einstellungen** | **Sprachmodell-Schlüssel** | **KI-Assistenten (MCP)** |
| **Wer bezahlt** | Der Inhaber des Schlüssels, in der Regel Sie, pro Anfrage | Sie über Ihren Vertrag mit dem Anbieter des Assistenten |
| **Was GT verlässt** | Angaben zu einzelnen Wertpapieren, nie Ihre Bestände oder Transaktionen | Ihre Portfoliodaten, soweit der Assistent sie für Ihre Frage abruft |
| **Was sich in GT ändern kann** | Werte von Zusatzfeldern und Füllregeln sowie Angaben zu Wertpapieren, die Sie zuvor annehmen oder speichern | Je nach Berechtigung Alarme, Entwürfe generischer Konnektoren, Importvorlagen und Handelskalender-Regeln, nie Buchungen |

## Wo GT ein Sprachmodell fragt
In GT gibt es vier Funktionen, die ein Sprachmodell verwenden. Alles andere, etwa Performance, Dividenden, Alarme oder Simulationen, berechnet GT ohne Sprachmodell.

| Funktion | Wozu | Wer kann sie verwenden |
|---|---|---|
| [Wertvorschläge]({{% relref "/basedata/udfmetadata/instruments#wertvorschläge-durch-ein-sprachmodell" %}}) | Das Sprachmodell sucht für jedes Wertpapier den Wert eines Zusatzfeldes und belegt ihn mit einer Quelle. | Jeder Benutzer mit eigenem Sprachmodell-Schlüssel |
| [Regel vorschlagen]({{% relref "/basedata/udfmetadata/instruments#regel-vorschlagen-lassen" %}}) | Das Sprachmodell schreibt aus Ihren Beispielen einmalig eine Füllregel; die Werte bildet danach GT selbst. | Der Eigentümer des Zusatzfeldes, je nach Einstellung des Administrators auch ohne eigenen Schlüssel |
| [Mit KI recherchieren]({{% relref "/basedata/securityaction/hints#mit-ki-recherchieren" %}}) | Das Sprachmodell sucht im Web nach einer fehlenden Wertpapieraktion, etwa einer Fusion oder einem Split. | Administrator |
| [Ursache mit KI abklären]({{% relref "/watchlistinstrument/instrumentdefects#ursache-mit-ki-abklären" %}}) | Das Sprachmodell sucht im Web, warum ein Wertpapier keine Kurse mehr hat. | Administrator |

Die beiden Recherchen brauchen zusätzlich einen Schlüssel für den Suchdienst **Brave Search**, den der Administrator für die ganze Installation erfasst.

Von selbst fragt GT ein Sprachmodell nur in einem Fall: wenn Sie bei einem Zusatzfeld mit der Füllquelle **Sprachmodell** eine **Füllperiode** wählen. Dann ersetzt eine an der Quelle geprüfte neuere Antwort auch einen bereits angenommenen Wert ohne erneute Rückfrage. Alle anderen Anfragen lösen Sie selbst aus.

## Was Ihr KI-Assistent in GT tun kann
Ein verbundener Assistent arbeitet mit Werkzeugen, die GT ihm anbietet. Welche er verwenden darf, bestimmen Sie mit der Berechtigung.

| Aufgabe | Nötige Berechtigung |
|---|---|
| [Ihre Portfolios, Positionen, Erträge und Transaktionen lesen]({{% relref "/intro/settings/ai/assistant#abfragen-zu-ihren-daten" %}}) | **Lesen** |
| [Fragen zur Bedienung von GT beantworten]({{% relref "/intro/settings/ai/assistant#fragen-zu-gt-selbst" %}}) | **Lesen** |
| [Eine Importvorlage entwerfen und prüfen]({{% relref "/intro/settings/ai/assistant#importvorlage-mit-einem-assistenten-erstellen" %}}) | **Lesen** |
| [Handelskalender-Regeln entwerfen und mit veröffentlichten Schliesstagen vergleichen]({{% relref "/intro/settings/ai/assistant#handelskalender-regeln-mit-einem-assistenten-erstellen" %}}) | **Lesen** |
| [Alarme anlegen und löschen]({{% relref "/intro/settings/ai/assistant#alarme-über-einen-assistenten" %}}) | **Schreiben** |
| [Einen Datenanbieter prüfen und den Entwurf eines Konnektors speichern oder ändern]({{% relref "/intro/settings/ai/assistant#datenanbieter-für-einen-generischen-konnektor-prüfen" %}}) | **Schreiben und externe Zugriffe** |
| [Eine Importvorlage speichern oder ändern]({{% relref "/intro/settings/ai/assistant#was-beim-speichern-geschieht" %}}) | **Schreiben und externe Zugriffe** |
| [Handelskalender-Regeln speichern oder ändern]({{% relref "/intro/settings/ai/assistant#was-beim-speichern-eines-regelsatzes-geschieht" %}}) | **Schreiben und externe Zugriffe** |

## Welche Daten GT verlassen
Fragt GT ein Sprachmodell, gehen nur Angaben zu einzelnen Wertpapieren hinaus, zum Beispiel ISIN, Ticker und Name, dazu je nach Funktion Beispielwerte des Zusatzfeldes, bereits erfasste Wertpapieraktionen oder der Text öffentlicher Webseiten. Private Wertpapiere, Bestände, Transaktionen und Konten werden nie gesendet. Die Seiten der einzelnen Funktionen nennen die genauen Angaben.

Fragt Ihr KI-Assistent GT, ist es umgekehrt: Er soll Ihre Portfoliodaten lesen, und was er liest, geht an den Anbieter seines Sprachmodells. Dasselbe gilt für den Text eines Belegs oder einer CSV-Datei, den Sie ihm für eine Importvorlage geben.
{{% callout style="info" title="Nichts soll das Haus verlassen" %}}
Für beide Richtungen gibt es einen lokalen Weg. Damit GT ein lokales Sprachmodell fragt, muss der Administrator **Ollama** freigeben und bereitstellen. GT ruft dabei weiterhin öffentliche Webseiten ab, und eine Recherche fragt weiterhin den Suchdienst. Für die andere Richtung brauchen Sie einen Assistenten auf Ihrem Rechner, der mit einem lokalen Sprachmodell arbeitet.
{{% /callout %}}
## Häufige Missverständnisse
- **«Für den KI-Assistenten brauche ich einen Sprachmodell-Schlüssel.»** Nein. Der Assistent bringt sein eigenes Sprachmodell mit. Der MCP-Server von GT liefert ihm nur Daten und verwendet Ihre Schlüssel nie.
- **«Mit dem Sprachmodell-Schlüssel sieht der Anbieter meine Portfolios.»** Nein. Der Schlüssel erlaubt GT, den Anbieter zu fragen. Der Anbieter erhält damit keinen Zugang zu GT.
- **«Mein Abonnement von ChatGPT oder Claude gilt auch in GT.»** Meist nicht. Ein Abonnement für den Assistenten und ein API-Schlüssel für Anfragen von GT sind beim Anbieter in der Regel getrennte Angebote mit eigener Abrechnung.
- **«Der Assistent kann für mich handeln oder buchen.»** Nein. Transaktionen kann ein Assistent mit keiner Berechtigung erfassen, ändern oder löschen.

## Für Administratoren
Beide Richtungen steuern Sie in den globalen Einstellungen. Unter [Sprachmodelle und Mandantenschlüssel]({{% relref "/admindata/globalsettings#sprachmodelle-und-mandantenschlüssel" %}}) legen Sie fest, welche Anbieter die Benutzer verwenden dürfen, und unter [KI-Assistenten (MCP)]({{% relref "/admindata/globalsettings#ki-assistenten-mcp" %}}) öffnen Sie den MCP-Server. Wie viele Anfragen und Werkzeugaufrufe ein Benutzer pro Tag machen darf, bestimmen die [Limiten der Informationsklassen]({{% relref "/admindata/entitylimit" %}}).
