---
title: "GTNet und Nachrichten"
date: 2026-12-29T22:54:47+01:00
draft: false
weight: 10
archetype: "default"
---
{{% callout style="warning" icon="fa fa-wrench" title="In Bearbeitung - Zielversion V0.42.0" %}}
Die Implementierung von GTNet ist noch nicht vollständig abgeschlossen. Diese Dokumentation beschreibt die geplante und teilweise bereits umgesetzte Funktionalität.
{{% /callout %}}
In dieser Ansicht werden alle bekannten GTNet-Instanzen verwaltet und die Kommunikation mit diesen gesteuert.

### Einrichtung des eigenen Servers
Bevor eine Kommunikation mit anderen Teilnehmern möglich ist, muss der eigene GT-Server eingetragen werden. Dabei ist wichtig, dass der Server von aussen erreichbar ist. Nach der Erfassung des eigenen Servers wird dessen ID als Referenz gespeichert. Anschliessend können weitere erreichbare Instanzen für die Kommunikation erfasst werden. Bleibt der rote Hinweis auf die notwendige Eintragung des eigenen Servers auch nach dem Speichern stehen, konnte die Applikation ihre eigene Adresse nicht wiedererkennen; wie sich das beheben lässt, ist unter [Globale Einstellungen GTNet](../globalsettings/) beim Parameter «g.gnet.my.entry.id» beschrieben.

### Server-Übersicht
Die Tabelle zeigt alle bekannten GTNet-Instanzen mit folgenden Informationen:
- **Domain**: Die Basis-URL der Instanz für die M2M-Kommunikation.
- **Zeitzone**: Die Zeitzone des Servers, hilft bei der Einschätzung der Betriebszeiten.
- **Server Online**: Zeigt den aktuellen Online-Status der Instanz an (Online, Offline, Unbekannt oder Ausser Betrieb).
- **Nutzung eingeschränkt**: Gibt an, ob die Instanz derzeit voll ausgelastet ist und keine Datenanfragen bearbeiten kann.
- **Austausch Letzter Preis**: Status des Intraday-Kursaustauschs mit dieser Instanz.
- **Austausch Entität**: Status des historischen Datenaustauschs mit dieser Instanz.
- **Neuverbindung angefragt**: Erscheint als hervorgehobenes Symbol, wenn diese Instanz vergeblich versucht hat, die Verbindung neu aufzubauen. Siehe [Verbindung wiederherstellen](troubleshooting/).

### Bedeutung der Status «Online», «Offline», «Unbekannt» und «Ausser Betrieb»
Die Spalte **Server Online** kennt vier Zustände, die sich grundlegend in ihrer Aussage zur Erreichbarkeit unterscheiden.

**Online** bedeutet, dass eine Ping-Nachricht erfolgreich gesendet und eine gültige GTNet-Antwort empfangen werden konnte. Erst eine vollständige Protokollantwort – nicht bereits eine offene TCP-Verbindung – gilt als Online. Damit wird verhindert, dass ein vorgeschalteter Reverse-Proxy oder ein DuckDNS-Platzhalter die Instanz als erreichbar erscheinen lässt, während die GT-Applikation selbst nicht läuft. Antwortet der Peer auf den Ping mit einem HTTP-Fehler (zum Beispiel 502 oder 503), wird die Instanz deshalb als Offline eingestuft.

**Offline** bedeutet, dass der Server nicht oder nicht korrekt antwortet. Es findet keinerlei Datenkommunikation statt. Dieser Status wird automatisch erkannt, wenn der Ping fehlschlägt oder der Server mit einem HTTP-Fehler antwortet. Er kann zusätzlich durch das Senden einer «Server ist jetzt offline»-Nachricht vor dem Herunterfahren proaktiv signalisiert werden.

**Unbekannt** bedeutet, dass der Status nicht geprüft werden kann, weil der ausgehende Handshake mit dem Peer noch nicht abgeschlossen ist – das Token für ausgehende Anfragen fehlt. Das ist der Fall, solange mit einem erfassten Gegenpart noch nie ein Handshake stattgefunden hat, und ebenso nach **«Neuen Handshake erlauben»**, das die Zugangsdaten verwirft. Solche Einträge bleiben mit dem Status «Unbekannt» sichtbar, damit kein veralteter «Online»-Zustand aus einer früheren Verbindung stehen bleibt. Nimmt diese Instanz eine «Erste Kontaktaufnahme» an, wird der Gegenpart sofort als «Online» geführt, denn er hat sich soeben erfolgreich gemeldet.

**Ausser Betrieb** bedeutet, dass die Instanz die Einstellung ihres Betriebs angekündigt hat und das angekündigte Datum erreicht ist. Sie wird nicht mehr kontaktiert, und der Zustand wird weder durch eine Statusprüfung noch durch eine eingehende Nachricht dieser Instanz aufgehoben. Wie es dazu kommt und wie sich der Eintrag anschliessend entfernen lässt, ist unter [Wartung und Betriebseinstellung](availability/) beschrieben.

### Unterschied zwischen «Nutzung eingeschränkt» und «Offline»
Der Zustand **Nutzung eingeschränkt** ist unabhängig vom Online-/Offline-Status zu sehen und betrifft nur Server, deren Verbindung tatsächlich nutzbar ist.

**Nutzung eingeschränkt** bedeutet, dass der Server erreichbar ist, aber aufgrund hoher Auslastung keine Datenanfragen bearbeiten kann. In diesem Zustand werden keine Anfragen für Intraday-Kurse oder historische Kurse an diesen Server gesendet. Statusmeldungen wie «Server befindet sich während des Zeitraums im Wartungsmodus», «Der Serverbetrieb wird ab diesem Datum eingestellt» oder «Einstellungen aktualisiert» werden jedoch weiterhin übertragen. Der Server kann eingehende Nachrichten empfangen und darauf antworten. Diese Einstellung kann über die Benutzeroberfläche für den eigenen Server aktiviert werden, um bei Kapazitätsengpässen die Last zu reduzieren.

### Status einer Instanz sofort prüfen
Der Online-Status wird durch die Hintergrundaufgabe **«Online-Status verfolgen»** (Aufgaben-ID 20) rund 30 Sekunden nach dem Serverstart einmalig aktualisiert. Wer nach einem frisch abgeschlossenen Handshake oder bei einem vermuteten Ausfall eines Peers nicht auf den nächsten Start warten möchte, kann im Kontextmenü der Server-Übersicht den Menüpunkt **«Status jetzt prüfen»** verwenden. Dieser sendet sofort einen Ping an die ausgewählte Instanz und aktualisiert die entsprechende Zeile in der Tabelle mit dem Ergebnis. Dabei werden auch die Angaben übernommen, die der Gegenpart über sich selbst bekanntgibt, etwa seine Zeitzone, sein Tägliches Abfragelimit und die Austauscheinstellungen seiner Datenarten. Der Menüpunkt ist nur für Administratoren aktiv und für den eigenen Server-Eintrag deaktiviert.
{{% callout info %}}
Peers ohne abgeschlossenen ausgehenden Handshake werden bei einer sofortigen Prüfung auf «Unbekannt» gesetzt, da ohne gültiges Token für ausgehende Anfragen keine authentifizierte Ping-Nachricht möglich ist.
{{% /callout %}}

### Einen Gegenpart wieder zulassen
Verliert ein Gegenpart seine Zugangsdaten – etwa weil seine Datenbank neu aufgebaut oder eine ältere Sicherung eingespielt wurde –, so wird seine erneute **«Erste Kontaktaufnahme»** hier abgewiesen, solange ein Handshake mit ihm verzeichnet ist. Er kann sich auch nicht auf anderem Weg melden, denn eine Admin-Nachricht setzt genau die Verbindung voraus, die ihm verweigert wird. Damit dieser Fall nicht unbemerkt bleibt, erscheint auf seiner Zeile das Symbol in der Spalte **Neuverbindung angefragt**.

Mit dem Kontextmenüpunkt **«Neuen Handshake erlauben»** oder einem Klick auf dieses Symbol werden die mit diesem Gegenpart geteilten Zugangsdaten verworfen, sodass seine nächste Kontaktaufnahme wieder angenommen wird. Nachrichtenhistorie, Austauscheinstellungen und erteilte Berechtigungen bleiben dabei erhalten. Der ganze Ablauf mit beiden Seiten ist unter [Verbindung wiederherstellen](troubleshooting/) beschrieben.

### Unterschiedliches Verhalten von Offen-Server und Push-Offen-Server
Das Verhalten dieser beiden Server-Typen beim Teilen von Preisdaten unterscheidet sich grundlegend. Um einen regen Austausch nützlicher Preisdaten zu ermöglichen, sollten sich die Instanzen möglichst auf Push-Offen-Server konzentrieren. Das Offen-Server-Konzept ist eher für Spezialfälle gedacht.
{{% callout info %}}
Der Preisaustausch sollte nicht dazu führen, dass die Konnektoren der einzelnen Instrumente nachlässig verwaltet werden. Die Konnektoren bleiben die primäre Datenquelle.
{{% /callout %}}

#### Grundlegende Unterschiede der Server-Typen
| Eigenschaft | Offen-Server | Push-Offen-Server |
|-------------|--------------|-------------------|
| Datenspeicherung | Direkt auf lokalen Instrumenten | Separater Preisdaten-Pool |
| Unabhängigkeit | Benötigt lokale Instrumente | Kann ohne lokale Instrumente betrieben werden |
| Austausch | Kann asymmetrisch sein | Immer bidirektional |
| Ideal für | Spezialfälle, wenige Partner | Zentraler Austauschknoten, viele Partner |

#### Identifikation der Instrumente
- **Wertpapiere**: ISIN + Währungscode
- **Währungspaare**: Basiswährung + Kurswährung

#### Lieferantenauswahl und Lastverteilung
Die Reihenfolge der Server-Abfragen unterscheidet sich je nach Server-Typ:

**Push-Offen-Server** verwenden eine einfache prioritätsbasierte Auswahl:
- Niedrigere Prioritätswerte (consumerUsage) werden zuerst abgefragt.
- Server mit gleicher Priorität werden **zufällig** ausgewählt, um die Last gleichmässig zu verteilen.

**Offen-Server** verwenden eine optimierte punktebasierte Auswahl, um erfolgreiche Datenaustausche zu maximieren:
1. **Primär**: **Punktzahl** = Abdeckung × Erfolgsrate (höher ist besser)
   - *Abdeckung*: Anzahl der angefragten Instrumente, die dieser Lieferant unterstützt (aus GTNetSupplierDetail)
   - *Erfolgsrate*: Verhältnis der erfolgreich aktualisierten Entitäten aus den letzten 30 Tagen (Standard 1.0 wenn keine Historie)
2. **Sekundär**: Priorität (consumerUsage, niedriger ist besser)
3. **Tertiär**: Zufällige Auswahl bei Servern mit gleicher Punktzahl und Priorität

Diese Optimierung stellt sicher, dass Offen-Server mit besserer Instrumentenabdeckung und höheren historischen Erfolgsraten zuerst abgefragt werden, wodurch unnötige Anfragen an Server reduziert werden, die wahrscheinlich keine nützlichen Daten liefern.

{{% callout note %}}
**Zusammenfassung der Kommunikationsszenarien:**
- **Push-Offen ↔ Push-Offen**: Beide nutzen und aktualisieren den gemeinsamen Preispool. Bidirektionaler Austausch.
- **Offen → Push-Offen**: Der Offen-Server erhält Preise aus dem Pool des Push-Offen-Servers und aktualisiert seine lokalen Instrumente.
- **Offen ↔ Offen**: Beide aktualisieren ihre lokalen Instrumente direkt. Asymmetrischer Austausch möglich.
{{% /callout %}}

### Arten des Datenaustauschs
GTNet unterstützt zwei Arten von Preisdaten für den Austausch. Die detaillierten Abläufe sind auf separaten Seiten beschrieben:
- **[Austausch letzter Preis](../exchange/lastprice/)**: Aktuelle Tageskurse für Wertpapiere und Währungspaare. Wird über die Watchlist ausgelöst.
- **[Austausch historische Kurse](../exchange/historicalprice/)**: Tägliche Schlusskurse für die Vergangenheit. Ermöglicht das Auffüllen von Datenlücken.

### Server-Konfiguration
Für jeden Server können verschiedene Einstellungen vorgenommen werden:
- **In Serverlisten weitergeben**: Die Einstellung wird allen Gegenparts mitgeteilt. Nur wenn sie aktiv ist, führen diese die eigene Instanz in den Serverlisten auf, die sie Dritten liefern, was die Netzwerk-Entdeckung fördert. Ob die eigene Serverliste abgefragt werden darf, entscheidet dagegen die Antwort auf «Abfrage dieser Serverliste».
- **Tägliches Abfragelimit**: Die Anzahl Anfragen, die ein einzelner Gegenpart pro UTC-Tag an die eigene Instanz richten darf. Der Wert gilt für jeden Gegenpart einzeln und nicht für alle zusammen; ein leeres Feld bedeutet unbegrenzt. Siehe [Abfragelimits](../requestlimits/).
- **Server-Erstellung erlauben**: Bestimmt, ob unbekannte Server beim ersten Handshake automatisch zur Liste hinzugefügt werden dürfen. Die Einstellung betrifft nur den Handshake. Instanzen aus einer selbst abgefragten Serverliste werden unabhängig davon aufgenommen.

### Begrenzung der Anfragen eines Gegenparts
GTNet begrenzt an zwei Stellen, was ein Gegenpart verlangen darf: Das **Tägliche Abfragelimit** beschränkt die Anzahl seiner Anfragen pro UTC-Tag, das **Abfragelimit** je Austauschart die Anzahl Instrumente in einer einzelnen Anfrage. Nur das zweite gilt als Verletzung und führt bei wiederholter Missachtung zur Abweisung des Gegenparts, bis ein Administrator eingreift. Beide Begrenzungen, ihre Wirkung und was der Administrator davon zu sehen bekommt, sind unter [Abfragelimits](../requestlimits/) beschrieben.

### Export und Import der GTNet-Daten
Beim Migrieren einer Datenbank von einem Server auf einen anderen wird die GTNet-Identität (Authentifizierungstoken, Peer-Verbindungen, Nachrichtenhistorie) überschrieben. Um den bestehenden GTNet-Zustand auf dem neuen Server wiederherzustellen, bietet GTNet eine Export- und Import-Funktion.

Administratoren finden den Menüpunkt **«GTNet-Daten exportieren»** im Menü **«Ansicht»** der Menüleiste, sobald die Server-Übersicht durch einen Klick aktiviert ist. Im Kontextmenü einer Zeile erscheint er nicht. Diese Funktion erzeugt eine SQL-Datei, die alle relevanten GTNet-Tabellen als DELETE- und INSERT-Anweisungen enthält. Die Datei trägt den Namen der Domain des eigenen Servers, zum Beispiel `gt.example.com.sql`. Ist kein eigener Server mit gültiger Domain erfasst, heisst sie `gtnet_export.sql`. Exportiert werden die Kernkonfiguration, also Verbindungen, Token, Nachrichtenhistorie, Austauscheinstellungen und Austauschprotokolle.

Zum Wiederherstellen wird über den Menüpunkt **«GTNet-Daten importieren»** im selben Menü **«Ansicht»** ein Datei-Upload-Dialog geöffnet, in dem die zuvor exportierte `.sql`-Datei ausgewählt werden kann. Nach erfolgreichem Import plant das System automatisch zwei Hintergrundaufgaben, die etwa fünf Minuten später ausgeführt werden: eine Konfigurationssynchronisation mit den verbundenen Peers sowie eine Überprüfung des Server-Status. Abgeleitete Daten wie Instrumenten-Pool, Lieferantendetails und Preisdaten-Pool werden dabei vom Import nicht erfasst, sondern durch diese Hintergrundaufgaben automatisch neu aufgebaut. Dadurch bleibt die Exportdatei kompakt und die abgeleiteten Daten entsprechen dem tatsächlichen Zustand des neuen Servers.

{{% callout note %}}
Export und Import sind ausschliesslich für Administratoren verfügbar.
{{% /callout %}}

Wurde eine Instanz ohne diesen Export umgezogen oder ihre Datenbank neu aufgebaut, sind die Zugangsdaten der Gegenparts verloren und die betroffenen Verbindungen lassen sich nicht mehr nutzen. Sie können nachträglich wiederhergestellt werden; das Vorgehen ist unter [Verbindung wiederherstellen](troubleshooting/) beschrieben.

### Aufgeklappte Zeile einer Instanz
Wird eine Zeile der Server-Übersicht aufgeklappt, erscheinen vier zugeklappte Bereiche, die je nach Bedarf einzeln geöffnet werden: **«Entity-Konfiguration»** mit den Austauscheinstellungen je Informationsobjekt, **«GT Message»** mit der Nachrichtenhistorie, **«Wartungsfenster»** mit den von dieser Instanz angekündigten Wartungszeiten und – nur für Administratoren – **«Zustellversuche»** mit dem Ergebnis ausgehender Hintergrundnachrichten. Jeder Bereich nennt in seinem Titel die Anzahl der enthaltenen Einträge, sodass bereits ohne Öffnen ersichtlich ist, wo etwas vorhanden ist.

Die Nachrichten werden in einer Hierarchie dargestellt, wobei zusammengehörige Nachrichten gruppiert werden; jede Nachricht zeigt Richtung (gesendet/empfangen), Nachrichtentyp und Status. Die Zustellversuche ergänzen dazu je Ziel die Spalten «Nachrichtenzeitpunkt», «Nachrichtencode», «Zieldomäne», «Versuchsstatus», «Versuche», «Letzter Versuch», «Zugestellt am» und «Letzter Fehler». Wie diese Angaben bei der Fehlersuche zu lesen sind, beschreibt [GTNet überwachen](../monitoring/#zustellversuche-von-nachrichten).

### Nachrichtenkategorien
GTNet verwendet ein nachrichtenbasiertes Kommunikationsprotokoll, bei dem jede Nachricht einer von drei Kategorien angehört:

**Anfragen** sind Nachrichten, die eine Antwort vom Empfänger erfordern. Der Absender erhält den Status «Antwort erwartet», bis der Empfänger reagiert. Zu den Anfragen gehören «Erste Kontaktaufnahme», «Token-Erneuerung», «Abfrage dieser Serverliste» und «Anfrage für Datenaustausch».

**Antworten** sind Reaktionen auf eingegangene Anfragen. Je nach Anfrage kann die Antwort eine Annahme oder eine Ablehnung sein. Beispielsweise wird auf eine «Erste Kontaktaufnahme» entweder mit «Kontaktaufnahme erfolgreich» oder «Kontaktaufnahme abgelehnt» geantwortet.

**Ankündigungen** sind einseitige Mitteilungen, die keine Antwort erfordern. Dazu gehören «Server ist jetzt offline», «Einstellungen aktualisiert» sowie die Wartungs- und Betriebseinstellungsmeldungen. Ankündigungen werden je nach Typ an alle verbundenen Peers gleichzeitig gesendet.

Sämtliche Nachrichten mit ihrer Wirkung sowie die Rückmeldungen, die eine Instanz selbständig sendet, sind unter [Nachrichten im Überblick](messages/) zusammengestellt.

### Lebenszyklus einer Peer-Verbindung
Die Beziehung zwischen zwei GTNet-Instanzen durchläuft verschiedene Zustände. Das folgende Diagramm zeigt den typischen Lebenszyklus:
{{< mermaid >}}
stateDiagram-v2
    [*] --> KeineVerbindung
    KeineVerbindung --> HandshakeAusstehend: Erste Kontaktaufnahme
    HandshakeAusstehend --> Verbunden: Kontaktaufnahme erfolgreich
    HandshakeAusstehend --> KeineVerbindung: Kontaktaufnahme abgelehnt
    Verbunden --> DatenaustauschAktiv: Datenanfrage angenommen
    DatenaustauschAktiv --> Verbunden: Datenaustausch widerrufen
    Verbunden --> KeineVerbindung: Neuen Handshake erlauben
    DatenaustauschAktiv --> KeineVerbindung: Neuen Handshake erlauben

    state KeineVerbindung: Keine Verbindung
    state HandshakeAusstehend: Handshake ausstehend
    state DatenaustauschAktiv: Datenaustausch aktiv

    note right of Verbunden : Token-Erneuerung möglich
    note right of DatenaustauschAktiv : Token-Erneuerung möglich
{{< /mermaid >}}

Nach der ersten Kontaktaufnahme und einer erfolgreichen Antwort werden Authentifizierungstoken ausgetauscht und die Verbindung ist hergestellt. Ab diesem Zeitpunkt kann ein Datenaustausch angefragt werden. Wird die Anfrage akzeptiert, erfolgt der automatische Austausch von Preisdaten. Der Datenaustausch kann jederzeit durch eine «Datenaustausch widerrufen»-Nachricht für die darin gewählten Datenarten beendet werden. Token können bei bestehender Verbindung jederzeit erneuert werden. Aus jedem verbundenen Zustand führt zudem **«Neuen Handshake erlauben»** zurück auf «Keine Verbindung»; das ist der Weg, einen Gegenpart wieder zuzulassen, der seine Zugangsdaten verloren hat.

### Verfügbare Nachrichten nach Zustand
Welche Nachrichten über das Kontextmenü versendet werden können, hängt vom aktuellen Zustand der Beziehung mit dem ausgewählten Peer ab.

Wenn **keine Verbindung** besteht, wird anstelle der «Token-Erneuerung» die «Erste Kontaktaufnahme» angeboten. Keine Verbindung besteht, solange mit dem Gegenpart noch nie ein Handshake stattgefunden hat, und ebenso, nachdem auf der eigenen Instanz **«Neuen Handshake erlauben»** aufgerufen wurde. Daneben sind «Abfrage dieser Serverliste» und, sofern der Zielserver Anfragen akzeptiert, «Anfrage für Datenaustausch» verfügbar; vor deren Versand wird die Kontaktaufnahme automatisch durchgeführt.

Die «Token-Erneuerung» erscheint nur, solange beide Seiten ihre Zugangsdaten ausgetauscht haben. Sie ersetzt gültige Zugangsdaten durch neue, kann verlorene aber nicht wiederherstellen, denn sie muss selbst mit den bisherigen Zugangsdaten gesendet werden. Wie eine verlorene Verbindung wiederhergestellt wird, ist unter [Verbindung wiederherstellen](troubleshooting/) beschrieben.

Bei einer **bestehenden Verbindung** können folgende Nachrichten gesendet werden: «Token-Erneuerung», «Abfrage dieser Serverliste» und «Admin-Nachricht». Zusätzlich ist «Anfrage für Datenaustausch» verfügbar, sofern der Zielserver Anfragen akzeptiert und noch kein aktiver Austausch besteht. Umgekehrt erscheint «Datenaustausch widerrufen» nur dann, wenn bereits mindestens ein aktiver Austausch existiert. Im Feld «Auszutauschende Datenarten» werden dann nur die Datenarten mit aktivem Austausch angeboten, und der Widerruf wirkt sofort. Falls die Serverliste zuvor geteilt wurde, kann diese Berechtigung mit «Meine Serverliste darf nicht mehr abgefragt werden» widerrufen werden.

Für **Broadcast-Nachrichten** (an alle verbundenen Peers gleichzeitig) stehen die folgenden Optionen zur Verfügung: «Server ist jetzt offline» ist immer verfügbar. «Server befindet sich während des Zeitraums im Wartungsmodus» ist ebenfalls immer verfügbar, denn es dürfen mehrere Wartungsfenster gleichzeitig angekündigt sein; abgewiesen wird lediglich ein Fenster, das sich mit einem bereits angekündigten überschneidet. «Der Serverbetrieb wird ab diesem Datum eingestellt» erscheint dagegen nur, wenn keine offene Betriebseinstellung vorhanden ist. Beide Ankündigungen sind unter [Wartung und Betriebseinstellung](availability/) beschrieben.

### Anfrage-Antwort-Paare
Das folgende Diagramm zeigt die möglichen Antworten auf jede Anfrage:
{{< mermaid >}}
flowchart LR
    A["Erste Kontaktaufnahme"] -->|Erfolgreich| B["Verbindung hergestellt"]
    A -->|Abgelehnt| C["Keine Verbindung"]
    D["Token-Erneuerung"] -->|Akzeptiert| E["Token aktualisiert"]
    D -->|Abgelehnt| F["Bisheriger Token bleibt"]
    G["Abfrage Serverliste"] -->|Erlaubt| H["Liste geteilt"]
    G -->|Nicht erlaubt| I["Nicht geteilt"]
    J["Anfrage Datenaustausch"] -->|Angenommen| K["Austausch aktiv"]
    J -->|Abgelehnt| L["Kein Austausch"]
{{< /mermaid >}}

Die «Abfrage dieser Serverliste» enthält ausser dem optionalen Begleittext im Feld «Nachricht» keine weiteren Angaben. Wird sie erlaubt, liefert der Gegenpart sämtliche ihm bekannten Instanzen, bei denen **In Serverlisten weitergeben** aktiv ist. Eine bereits bekannte Instanz wird mit den gelieferten Angaben aktualisiert, sofern diese neuer sind als die eigenen. Eine noch unbekannte Instanz wird immer aufgenommen, auch wenn beim eigenen Eintrag **Server-Erstellung erlauben** nicht aktiviert ist. Sie erscheint zunächst mit unbekanntem Status und ohne Datenaustausch. Für einen Austausch mit ihr ist zuerst eine «Erste Kontaktaufnahme» nötig.

### Widerrufbare Ankündigungen
Die beiden Ankündigungen zur geplanten Nichtverfügbarkeit können nach dem Versenden wieder aufgehoben werden. Dazu wählt man die gesendete Ankündigung in der Nachrichtenliste des eigenen Eintrags aus und ruft im Kontextmenü **«Widerrufen»** auf; gesendet wird dann «Wartung abgesagt» beziehungsweise «Betriebseinstellung abgesagt». Der Menüpunkt erscheint nur, solange der angekündigte Zeitpunkt noch in der Zukunft liegt. Damit werden die verbundenen Peers darüber informiert, dass der angekündigte Zustand nicht mehr gilt. Siehe [Wartung und Betriebseinstellung](availability/).

### Automatische Antworten
Ohne konfigurierte Regeln erfordert jede eingehende Anfrage eine manuelle Genehmigung durch den Administrator. Um den Betrieb zu vereinfachen, können in der Ansicht [Automatische Antwort](../autoanswer/) regelbasierte Antworten eingerichtet werden. Diese Regeln verwenden Bedingungsausdrücke, die Variablen wie Tageszeit, Zeitzonenunterschied oder Anzahl bestehender Verbindungen auswerten. Wird keine Regel ausgelöst, bleibt die Anfrage zur manuellen Prüfung stehen.

### Versenden von Nachrichten
Über das Kontextmenü können Nachrichten an die ausgewählte Instanz gesendet werden. Die verfügbaren Optionen hängen vom Verbindungsstatus und vorherigen Nachrichten ab, wie oben unter «Verfügbare Nachrichten nach Zustand» beschrieben. Bei Anfragen, die eine Antwort erfordern, wird der Status «Antwort erwartet» angezeigt. Administrative Freitext-Nachrichten werden über den separaten Reiter [Admin-Nachrichten](msgadmin/) verwaltet, der eine eigene Konversationsführung mit Sichtbarkeitssteuerung bietet.
