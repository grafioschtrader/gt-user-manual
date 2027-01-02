---
title: "Austausch über GTNet"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 70
archetype: "default"
---
Ändert ein Datenanbieter seine Website, liefert der zugehörige Konnektor auf allen Instanzen keine Kurse mehr. Über das [GTNet]({{% relref "/admindata/gtnet" %}}) genügt es, wenn ein Administrator den Konnektor auf einer Instanz korrigiert: Die anderen übernehmen seine Korrektur, ohne auf eine neue Version von GT zu warten. Auf demselben Weg gelangt ein Konnektor, den jemand neu gebaut hat, zu anderen Instanzen.
Ausgetauscht wird die Definition, also wie die Kurse beim Anbieter abgerufen werden. Die Kurse selbst haben ihren eigenen Austausch. Ob Ihre Instanz sie weitergibt, bestimmt weiterhin die Option **Kurse dürfen über GTNet gesendet werden** in der [Connector-Definition](../connectordefinition/).
{{< mermaid >}}
flowchart LR
    A["Administrator von A bietet den Konnektor an"] --> B["Administrator von B sieht die Angebote"]
    B --> C{"Konnektor bei B vorhanden?"}
    C -->|Nein| D["Übernehmen, danach aktivieren"]
    C -->|Ja, abweichend| E["Unterschiede ansehen und aktualisieren"]
{{< /mermaid >}}
## Voraussetzungen
Alle Schritte sind dem Administrator vorbehalten, denn eine Definition legt fest, welche Adressen der Server aufruft. Die Menüpunkte erscheinen nur, wenn das GTNet auf der Instanz eingeschaltet ist. Die Datenart **Generische Konnektoren** ist anfangs geschlossen. Wer Konnektoren anbieten will, öffnet sie im eigenen GTNet-Eintrag. Danach vereinbaren die beiden Instanzen den Austausch über eine Datenanfrage, wie unter [GTNet]({{% relref "/admindata/gtnet" %}}#generische-konnektoren) beschrieben. Eine Vereinbarung für Kurse reicht dafür nicht.
## Einen Konnektor anbieten
Wählen Sie den Konnektor aus und danach im Kontextmenü **Definition über GTNet anbieten...**. Der Dialog zeigt, was die Gegenparts erhalten: den Inhalt der Definition und als Beispiele höchstens ein öffentliches Wertpapier und ein Währungspaar, mit denen sich der Konnektor ausprobieren lässt. Name, Beschreibung, API-Schlüssel und Token-Konfiguration verlassen Ihre Instanz nie.
Gesendet werden nur Endpunkte, die schon einmal Daten geliefert haben. Die übrigen nennt der Dialog; sie folgen, sobald sie Daten geliefert haben.
{{% callout style="warning" title="Persönliche Schlüssel in der Definition" %}}
Ein persönlicher Schlüssel kann direkt in einem HTTP-Header oder in einer URL-Vorlage stehen, statt dass dort `{apiKey}` verwendet wird. GT hebt feste Werte hervor, die danach aussehen, und verlangt dafür eine zusätzliche Bestätigung. Die Hervorhebung findet nicht jedes Geheimnis. Sehen Sie deshalb die ganze Definition durch, bevor Sie sie anbieten.
{{% /callout %}}
Das Feld **Definition über GTNet** in der Detailanzeige des Konnektors zeigt den aktuellen Stand:
- **eigene**: Die Definition stammt von dieser Instanz und wird nicht angeboten.
- **angeboten**: Die Gegenparts mit einer Vereinbarung können sie abrufen.
- **von einem Peer**: Sie wurde von einer anderen Instanz übernommen und wird nicht weitergegeben. Ein Administrator kann sie erst anbieten, nachdem er ihren Inhalt geändert hat.

Mit **Angebot der Definition über GTNet zurückziehen** beenden Sie das Angebot. Es endet auch, wenn jemand ohne Administratorrechte seinen Inhalt ändert, zum Beispiel einen noch nicht verwendeten Endpunkt. GT weist in diesem Fall darauf hin. Solange ein angebotener Konnektor deaktiviert ist, wird er nicht gesendet. Bereits übernommene Definitionen bleiben bei den anderen Instanzen bestehen.
## Einen Konnektor übernehmen
**Generische Konnektoren aus GTNet...** im Kontextmenü fragt alle Gegenparts mit einer Vereinbarung und listet ihre Angebote auf. Bieten mehrere Gegenparts genau dieselbe Definition an, bilden sie eine Zeile. Die Spalte **Status** vergleicht jedes Angebot mit Ihrem Konnektor derselben Kurz-ID:
- **neu**: Diesen Konnektor haben Sie noch nicht. Sie können ihn übernehmen.
- **identisch**: Ihr Konnektor stimmt überein. Es ist nichts zu tun, ausser ihn zu aktivieren, falls er inaktiv ist.
- **abweichend**: Ihr Konnektor unterscheidet sich. Sie können ihn aktualisieren.
- **passt nicht zusammen**: Zusammen mit Ihren übrigen Endpunkten ergäbe das Angebot keinen gültigen Konnektor.
- **Kurz-ID vergeben**: Die Kurz-ID gehört bei Ihnen zu einem anderen Anbieter, oder es ist noch ein API-Schlüssel darunter gespeichert. Diesen löschen Sie zuerst, sonst ginge er an die Adresse des angebotenen Konnektors.
- **nicht vergleichbar**: Ihr eigener Konnektor verwendet Einstellungen, die nicht ausgetauscht werden.
- **nicht verwendbar**: Das Angebot verletzt eine Regel für Konnektoren. Der Grund steht darunter.

Fehlt einem Wertpapier aus dem [GTNet Wertpapierimport]({{% relref "/basedata/gtnetsecurityimport" %}}) ein Konnektor, erreichen Sie das Angebot für genau diesen Konnektor auch von der Import-Lücke aus.

Wählen Sie eine Zeile aus, um die Definition zu sehen. Mit **Konnektor ausprobieren** ruft GT den Anbieter mit dem Beispiel eines Gegenparts auf und beurteilt die Antwort, bevor etwas gespeichert ist. Für einen neuen Konnektor geben Sie einen Anzeigenamen und die Beschreibungen ein; GT schlägt beides vor. **Konnektor übernehmen** speichert ihn inaktiv. Danach aktivieren Sie ihn und tragen, falls nötig, seinen API-Schlüssel ein.
{{% callout style="info" title="Nutzungsbedingungen" %}}
Ob die Nutzungsbedingungen eines Anbieters das Abrufen seiner Kurse erlauben, entscheidet jede Instanz für sich. Bei einem übernommenen Konnektor ist die Weitergabe seiner Kurse über das GTNet zunächst ausgeschaltet, auch wenn der Gegenpart sie weitergibt.
{{% /callout %}}
## Den eigenen Konnektor aktualisieren
Bei einem abweichenden Angebot zeigt GT jede Einstellung mit dem eigenen und dem angebotenen Wert. Welche Seite neuer ist, lässt sich daraus nicht ablesen. Einen Hinweis gibt die Anzahl Ihrer Instrumente, die nach Fehlern nicht mehr geladen werden: Liefert Ihr Konnektor nichts mehr, ist das Angebot vermutlich die Korrektur.
**Eigenen Konnektor aktualisieren** übernimmt die angebotenen Einstellungen, Header und Endpunkte. Name, Beschreibung und die Einstellung zur Weitergabe der Kurse bleiben, ebenso Endpunkte, die der Gegenpart nicht anbietet. Ist der Konnektor aktiviert, setzt GT die Wiederholungszähler seiner Instrumente zurück, damit der nächste Lauf auch jene wieder lädt, die aufgegeben hatten.
{{% callout style="warning" title="Kein Rückgängig" %}}
Eine Aktualisierung lässt sich nicht rückgängig machen. Notieren Sie sich vorher die angezeigten eigenen Werte, falls Sie unsicher sind. Bereits gespeicherte Kurse werden nicht korrigiert und die URL-Erweiterungen der Instrumente nicht umgewandelt. Passen sie nicht mehr zum neuen Muster, nennt der Dialog ihre Anzahl.
{{% /callout %}}
## Grenzen
- Ein Konnektor mit einer [Token-Konfiguration](../tokenconfiguration/) oder mit Endpunkten auf verschiedenen Hosts lässt sich nicht austauschen.
- Ein Konnektor mit API-Schlüssel lässt sich vor dem Speichern nicht ausprobieren.
- Zieht ein Anbieter auf eine andere Domain um, ist keine Aktualisierung möglich. Dafür braucht es einen neuen Konnektor oder eine neue Version von GT.
- Nichts geschieht von selbst: Jede Übernahme und jede Aktualisierung bestätigt ein Administrator.
