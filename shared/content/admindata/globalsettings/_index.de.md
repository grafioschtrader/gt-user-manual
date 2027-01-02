---
title: "Globale Einstellungen"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 30
archetype: "default"
---
Dieser Tabelle können Sie die **globalen Einstellungen** von {{< app short >}} entnehmen. Die Veränderung der Eigenschaften ist dem Administratoren vorbehalten.

{{% callout note %}}
Die **Limiten** {{< product gt >}}— beispielsweise die Anzahl möglicher Portfolios pro Klient oder die Anzahl der Änderungen pro Tag —{{< /product >}} sind nicht mehr Bestandteil dieser Tabelle. Sie werden in der Ansicht [Limite Informationsklasse]({{% relref "/admindata/entitylimit" %}}) verwaltet. In den globalen Einstellungen verbleiben die Schwellenwerte für die Sperrung eines Benutzers, `g.max.security.breach.count` und `g.max.limit.request.exceeded.count`; diese sind keine Limiten auf Daten, siehe [Benutzerrechte]({{% relref "/intro/userrights" %}}).
{{% /callout %}}

## Bearbeiten globale Einstellungen
Nur der Administrator kann diese bearbeiten, zudem kann nur der **Eigenschaftswert** der vorhandenen Einstellungen geändert werden.

## Eigenschaften und Tabellenspalten
Die Eigenschaften sind selbsterklärend und werden nicht weiter erläutert.

## Besondere Einstellungen
Die Bedeutung gewisser Einstellung wird an anderer Stelle in diesem Dokument beschrieben. An dieser Stelle werden nur die Einstellungen erwähnt, die umfangreicher sind oder nicht an anderer Stelle in dieser Dokumentation erläutert werden.

### Einstellung Passwort (g.password.regex.properties)
Mit dieser Eigenschaft kann eine bestimmte Passwortstärke für das Benutzerpasswort festgelegt werden. Diese Einstellung hat in der Ansicht eine aufklappbare Tabellenzeile, aus der die aktuelle Einstellung entnommen werden kann. Mit Hilfe eines regulären Ausdrucks kann eine bestimmte Mindestanforderung für ein gültiges Passwort festgelegt werden. Nachfolgend einige Beispiele:
 
- "^(?=.*[A-Za-z])(?=.*\d)[A-Za-z\d]{8,}$": Mindestens acht Zeichen, mindestens ein Buchstabe und eine Zahl.
- "^(?=.*[A-Za-z])(?=.*\d)(?=.*[@$!%*#?&])[A-Za-z\d@$!%*#?&]{8,}$": Mindestens acht Zeichen, mindestens ein Buchstabe, eine Zahl und ein Sonderzeichen.
- "^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$": Mindestens acht Zeichen, mindestens ein Grossbuchstabe, ein Kleinbuchstabe, eine Zahl und ein Sonderzeichen.
- "^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,10}$": Mindestens acht und höchstens 10 Zeichen, mindestens ein Grossbuchstabe, ein Kleinbuchstabe, eine Zahl und ein Sonderzeichen.

Standardmässig ist in {{< app short >}} das erste Beispiel eingestellt. Die Benutzer werden nicht aufgefordert, ein neues Passwort einzugeben.

#### Parameter für die Passworteinstellung
Die nachfolgenden Parameter müssen für die Passworteinstellung vorliegen:
- **regex**: Hier weisen sie den regulären Ausdruck zu.
- **forceRegex**: Entspricht ein Passwort nicht mehr den Anforderungen des **regulären Ausdrucks**, kann der Benutzer gezwungen werden, ein neues, den Anforderungen entsprechendes Passwort einzugeben. Ist "**forceRegex**" auf "**true**" gesetzt, so wird nach der Anmeldung bei Nichterfüllung der **Passwortstärke** der Dialog zur Passwortänderung geöffnet. Nach erfolgreicher Eingabe des neuen Passwortes muss sich der Benutzer erneut anmelden. Ist "**forceRegex**" auf "**false**" gesetzt, so werden die bestehenden Passwörter weiterhin akzeptiert und erst bei einer Passwortänderung wird der reguläre Ausdruck angewendet.
- **de** und **en**: Zur Zeit unterstützt {{< app short >}} diese beiden Sprachen. Daher muss ein Hinweis- bzw. Fehlertext für die entsprechende Sprache und den regulären Ausdruck vorhanden sein. Aus diesem Text muss der Benutzer die Anforderungen des regulären Ausdrucks nachvollziehbar ableiten können.

## Validierung der Eingaberegeln für Globalparameters

Damit nicht jeder Unsinn eingegeben werden kann. Es gibt eine Validierung für einige Eigenschaftenwerte.  Diese ist gleichzeitig auch ein Hinweis darauf, welche Eingabewerte akzeptiert werden. Dieselbe Syntax wird auch für die Werte der [Limite Informationsklasse]({{% relref "/admindata/entitylimit" %}}) verwendet, dort gehört die Regel jedoch zur Limite selbst und nicht zur einzelnen Zeile.

Unterstützte Regeln

| Regel   | Syntax            | Beschreibung                                      | Gilt für       |
|---------|-------------------|---------------------------------------------------|----------------|
| min     | min:N             | Minimal zulässiger Wert                           | propertyInt    |
| max     | max:N             | Maximal zulässiger Wert                           | propertyInt    |
| enum    | enum:N1,N2,N3,... | Wert muss einer der angegebenen Werte sein        | propertyInt    |
| pattern | pattern:REGEX     | Wert muss dem Regex-Muster entsprechen            | propertyString |

Syntax

Regeln werden durch Kommas getrennt: regel1:wert1,regel2:wert2

Hinweis: Bei enum sind die Werte ebenfalls durch Kommas getrennt, aber der Parser behandelt dies korrekt, indem er nur bei `,` trennt, wenn ein Regelname und `:` folgen.

Beispiele

| inputRule            | Beschreibung                        | Gültige Werte | Ungültige Werte |
|----------------------|-------------------------------------|---------------|-----------------|
| min:1,max:99         | Wert zwischen 1 und 99              | 1, 50, 99     | 0, 100, -5      |
| min:0,max:100        | Prozentwert                         | 0, 50, 100    | -1, 101         |
| enum:1,7,30,365      | Bestimmte Tagesintervalle           | 1, 7, 30, 365 | 2, 14, 60       |
| enum:0,1             | Boolean-ähnliche Ganzzahl           | 0, 1          | 2, -1           |
| min:1                | Mindestens 1 (keine Obergrenze)     | 1, 100, 9999  | 0, -1           |
| max:10               | Höchstens 10 (keine Untergrenze)    | -5, 0, 10     | 11, 100         |
| pattern:^[A-Z]{2,3}$ | 2-3 Grossbuchstaben                  | "CH", "USD"   | "ch", "EURO"    |
| pattern:^[a-z0-9.]+$ | Kleinbuchstaben, Ziffern und Punkte | "gt.test"     | "{{< app short >}}.Test"       |

Kombinierte Regeln

Mehrere Regeln können kombiniert werden:

| inputRule                         | Beschreibung                                                    |
|-----------------------------------|-----------------------------------------------------------------|
| min:1,max:99                      | Bereichsvalidierung                                             |
| min:0,max:100,enum:0,25,50,75,100 | Bereich + bestimmte erlaubte Werte (enum hat Vorrang)           |
{{% product gt %}}
## Datenquellen auswählen
Bei **gt.sector.sources**, **gt.sector.gtnet.share.sources** und **gt.fundamental.sources** wählen Sie die Quellen im Bearbeitungsdialog aus einer Liste. In der Tabelle erscheinen ihre Kurznamen, getrennt durch Kommas. Eine leere Auswahl ist erlaubt und schaltet alle Quellen der betreffenden Einstellung aus. Änderungen wirken ohne Neustart. Prüfen Sie vor dem Einschalten einer Quelle die Bedingungen des Anbieters.
## Sprachmodelle und Mandantenschlüssel
Mit **gt.ai.tenant.providers** legen Sie fest, welche Anbieter Benutzer unter {{% optref "/intro/settings/ai/providerkeys" "Einstellungen > Sprachmodell-Schlüssel" %}} konfigurieren dürfen. Der Standard ist `anthropic,openai,gemini`; `none` erlaubt keinen Anbieter. Ergänzen Sie `ollama` nur, wenn Mandanten die Hardware der Instanz verwenden dürfen. Bereits gespeicherte Einträge eines nicht mehr zugelassenen Anbieters bleiben erhalten, werden jedoch nicht mehr verwendet.
**gt.ai.providers** beschreibt ausschliesslich die Anbieter und Modelle der Instanzschlüssel. **gt.ai.instance.keys.propose.rule** steht standardmässig auf `0`. Erst mit `1` dürfen Regelvorschläge nach den eigenen Anbietern auf Instanzschlüssel ausweichen. Für Wertvorschläge ist dieser Rückgriff immer ausgeschlossen. **gt.ai.daily.requests.instance** begrenzt ausschliesslich Versuche mit Instanzschlüsseln; eigene Schlüssel belasten dieses Budget nicht. Für alle Versuche und Schlüsseltests gilt zusätzlich das tägliche Limit pro Benutzer, das Sie unter [Limite]({{% relref "/admindata/entitylimit" %}}) festlegen (standardmässig 500 Anfragen) und das die Rechenzeit der Instanz schützt. Die Kosten ihrer eigenen Schlüssel begrenzen die Mandanten selbst mit dem täglichen Abfragelimit jedes Schlüssels.
{{% /product %}}
## KI-Assistenten (MCP)
{{% product gt %}}Mit **gt.mcp.use** öffnen (`1`) oder schliessen (`0`) Sie den MCP-Server, über den KI-Assistenten die Portfolios der Benutzer lesen. Nach der Installation ist er geschlossen. Beim Schliessen wird jedes Zugriffstoken sofort abgewiesen.{{% /product %}} **g.public.base.url** enthält die öffentliche HTTPS-Adresse der Instanz, zum Beispiel `https://gt.example.org`, ohne Schrägstrich am Ende. Aus ihr entstehen der Endpunkt, den Benutzer im Dialog sehen, und die Adressen der Anmeldung per OAuth, die Assistenten wie ChatGPT verlangen. Mit `none` funktionieren nur persönliche Zugriffstoken. Dieselbe Adresse liefert den Link in der E-Mail zum [Zurücksetzen des Passworts]({{% relref "/intro/register#passwort-vergessen" %}}) und ist Voraussetzung für [Passkeys]({{% relref "/intro/settings#passkeys" %}}). Passkeys verlangen einen Hostnamen; mit einer IP-Adresse bietet {{< app short >}} sie nicht an. Ein Passkey ist an diesen Hostnamen gebunden: Ändern Sie ihn, werden alle registrierten Passkeys der Benutzer unbrauchbar, während Passwörter und Authenticator-Apps weiterhin funktionieren. Beide Einstellungen wirken ohne Neustart. Mehr dazu unter [KI-Assistenten (MCP)]({{% relref "/intro/settings/aiassistant" %}}).
## Sichtbarkeit des Spitznamens
Mit **g.user.nickname.visible** legen Sie fest, ob die Benutzer Ihrer Instanz den **Spitznamen** anderer Benutzer sehen. Bei `0` erscheint nur die ID des Benutzers, den Spitznamen sieht allein der Administrator. Bei `1` sehen ihn alle Benutzer. Nach der Installation ist `0` eingestellt. Erlaubt sind nur diese beiden Werte.
Der Spitzname erscheint dort, wo ein Benutzer sonst nur eine ID sähe. Das ist heute die Spalte **Von Benutzer** in der Tabelle **Datenänderungswunsch für Benutzer**. Ist von einem Benutzer kein Spitzname bekannt, bleibt die ID stehen. Beachten Sie, dass der Spitzname dann für alle Benutzer der Instanz sichtbar ist. Die Einstellung erreicht einen Benutzer bei der Anmeldung; wer bereits angemeldet ist, sieht die Änderung nach der nächsten Anmeldung. Mehr zur Benutzer-ID unter [Daten und Benutzerrechte]({{% relref "/intro/userrights" %}}).
