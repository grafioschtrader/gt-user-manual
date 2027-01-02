---
title: "KI-Assistenten (MCP)"
date: 2026-12-29T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
Ein KI-Assistent, den Sie bereits verwenden, kann Ihre {{% product gt %}}Portfolios{{% /product %}}{{% product gl %}}Daten{{% /product %}} in {{< app >}} lesen und Fragen dazu beantworten{{% product gt %}}, etwa «Wie hat sich mein Portfolio dieses Jahr entwickelt?» oder «Welche Dividenden habe ich 2025 erhalten?»{{% /product %}}. Der Assistent verbindet sich dazu über das Model Context Protocol (MCP) mit dem MCP-Server Ihrer {{< app short >}}-Instanz. Den Dialog dafür öffnen Sie in der **Menüleiste** über den Menüpunkt **Einstellungen** mit dem Eintrag **KI-Assistenten (MCP)…**. Der Eintrag erscheint nur, wenn der Administrator den MCP-Server geöffnet hat, und erst nach Ihrer nächsten Anmeldung. Haben Sie in einen verwalteten Klienten gewechselt, fehlt er; kehren Sie zuerst mit **Zurück zu mir** zu Ihrem eigenen Mandanten zurück.
{{% callout warning %}}
Die Antworten, die Ihr Assistent von {{< app >}} erhält, gehen an den Anbieter seines Sprachmodells. Nur ein lokales Modell mit einem lokalen Client behält Ihre Daten im Haus. Ein Widerruf stoppt künftige Zugriffe, löscht aber bereits übertragene Daten nicht.
{{% /callout %}}
## Was ein Assistent darf
Mit der Berechtigung **Lesen** ist der Zugriff ausschliesslich lesend. Mit der Berechtigung **Schreiben** kann ein Assistent zusätzlich die schreibenden Werkzeuge der Anwendung verwenden{{% product gt %}}, in {{< app short >}} also Alarme anlegen und löschen{{% /product %}}. Die Berechtigung **Schreiben und externe Zugriffe** umfasst beides und dazu Werkzeuge, bei denen die Instanz vom Assistenten genannte Adressen abruft oder Daten entstehen, die andere Benutzer sehen{{% product gt %}}; in {{< app short >}} sind das das Prüfen, Speichern und Ändern eines generischen Konnektors sowie das Speichern einer Importvorlage{{% /product %}}. Transaktionen erfassen, ändern oder löschen kann ein Assistent in keinem Fall. Er erreicht immer Ihren eigenen Mandanten mit allen seinen Daten, nie einen Mandanten, den Sie für jemand anderen verwalten. Die Zahlen stammen aus denselben Berechnungen wie die Berichte der Benutzeroberfläche{{% product gt %}}; Beträge in der Hauptwährung entsprechen deshalb denen in {{< app short >}}{{% /product %}}.
{{% product gt %}}Welche Abfragen es gibt und wie ein Assistent Alarme anlegt oder einen Konnektor prüft, beschreibt {{% optref "/intro/settings/ai/assistant" "Was ein KI-Assistent kann" %}}.{{% /product %}}
## Zwei Arten der Verbindung
Wie sich ein Assistent anmeldet, hängt vom Assistenten ab. Assistenten, bei denen Sie die Verbindung selbst konfigurieren, etwa Claude Code, verwenden ein **persönliches Zugriffstoken**. Assistenten, die Sie als Connector im Web oder in der Desktop-App hinzufügen, etwa Claude, ChatGPT oder Grok, verwenden eine **Anmeldung per OAuth**, bei der Sie den Zugriff in {{< app short >}} erlauben.
```mermaid
graph TD
    A[KI-Assistent] --> B{Können Sie die Verbindung<br>selbst konfigurieren?}
    B -->|Ja, z.B. Claude Code| C[Persönliches Zugriffstoken<br>im Dialog erstellen]
    B -->|Nein, z.B. ChatGPT| D[Nur die Endpunkt-Adresse eingeben,<br>Zugriff in {{< app short >}} erlauben]
    C --> E[MCP-Server liest Ihren Mandanten]
    D --> E
```
## Persönliche Zugriffstoken
Der Dialog **KI-Assistenten (MCP)** beginnt mit den Hinweisen zum Datenschutz und dem Endpunkt. Darunter folgt die Überschrift **Persönliche Zugriffstoken** mit der Tabelle Ihrer Token. Über der Tabelle steht die Schaltfläche **Token erstellen**; denselben Befehl finden Sie im Kontextmenü der Tabelle. Sie öffnet den gleichnamigen Dialog. Geben Sie einen **Token-Name** ein, unter dem Sie das Token später wiedererkennen, zum Beispiel den Namen des Assistenten oder des Geräts, und wählen Sie die **Gültigkeit in Tagen** zwischen 1 und 365 Tagen. Unter **Berechtigung** wählen Sie **Lesen**, **Schreiben** oder **Schreiben und externe Zugriffe**. Ein Token mit einer der beiden schreibenden Berechtigungen gilt höchstens 90 Tage; wählen Sie eine davon, setzt der Dialog eine längere Gültigkeit auf 90 Tage herab. Ist Ihr eigener Mandant schreibgeschützt, lässt sich kein solches Token erstellen. Nach dem Speichern zeigt {{< app short >}} das Token genau einmal an. Kopieren Sie es mit **Kopieren** sofort; damit gelangt es in die Zwischenablage, und der Dialog schliesst sich. Später lässt es sich nicht mehr abrufen, denn {{< app short >}} speichert nur einen daraus berechneten Prüfwert. Das neue Token erscheint gleich nach dem Erstellen in der Tabelle.
Unter **Endpunkt** steht die Adresse, die Sie in Ihrem Assistenten eintragen, und das **Konfigurationsbeispiel** zeigt eine fertige Konfiguration für Claude Code, in die Sie Ihr Token für `<TOKEN>` einsetzen. Erscheint stattdessen die Meldung, dass der Administrator die öffentliche Adresse noch nicht konfiguriert hat, fragen Sie ihn danach.
Die Tabelle zeigt pro Token den **Token-Anfang**, die **Berechtigung**, wann es **Erstellt** wurde, wann es **Läuft ab** und wann es **Zuletzt verwendet** wurde. So erkennen Sie ein Token, das Sie nicht mehr brauchen. Wählen Sie es in der Tabelle aus; neben **Token erstellen** erscheint dann die Schaltfläche **Widerrufen**, die auch im Kontextmenü steht. Ein Token kann nicht geändert werden; für eine andere Gültigkeit widerrufen Sie es und erstellen ein neues. Sie können höchstens fünf Token besitzen. Abgelaufene Token zählen dabei mit, bis {{< app short >}} sie 30 Tage nach ihrem Ablauf selbst löscht.
{{% callout warning %}}
Behandeln Sie ein Token wie ein Passwort. Setzen Sie es nie in einen Connector ein, der mit einer Organisation oder einem Team geteilt ist: Jedes Mitglied würde Ihre Daten lesen.
{{% /callout %}}
## Anmeldung per OAuth, zum Beispiel Claude, ChatGPT oder Grok
Bei einem Assistenten wie Claude, ChatGPT oder Grok legen Sie einen benutzerdefinierten Connector an und tragen als Adresse des Connectors nur den Endpunkt ein, den der Dialog anzeigt, zum Beispiel `https://gt.example.org/api/mcp`. Geben Sie die Adresse genau so ein, ohne Schrägstrich am Ende. Eine Client-ID oder ein Secret brauchen Sie nicht; wo der Assistent danach fragt, wählen Sie die veröffentlichte Identität des Assistenten, bei Claude etwa «Claudes veröffentlichte Identität verwenden». Beim Verbinden schickt Sie der Assistent auf die Seite **Zugriff auf {{< app >}} erlauben** von {{< app short >}}. Sind Sie nicht angemeldet, melden Sie sich zuerst an. Die Seite nennt die Anwendung und die Adresse, unter der sie sich ausweist, und beschreibt den Lesezugriff.{{% product gt %}} Bittet die Anwendung auch ums Schreiben, steht darunter das Kontrollkästchen «Auch Kursalarme anlegen und löschen erlauben». Es ist nicht vorausgewählt: Lassen Sie es leer, erhält die Anwendung nur Lesezugriff. Verlangt die Anwendung auch externe Zugriffe, folgt ein zweites Kontrollkästchen, das mit «Auch generische Konnektoren prüfen, speichern und ändern sowie Importvorlagen speichern erlauben» beginnt. Es lässt sich erst wählen, wenn das erste gesetzt ist. Haben Sie eine Anwendung vor dieser Erweiterung berechtigt, behält sie ihre bisherige Berechtigung. Ist Ihr Mandant schreibgeschützt, fehlen die Kontrollkästchen, und die Seite weist darauf hin, dass nur Lesezugriff gewährt werden kann.{{% /product %}} Mit **Erlauben** geben Sie den Zugriff frei, mit **Ablehnen** verweigern Sie ihn. In beiden Fällen leitet {{< app short >}} Sie zum Assistenten zurück.
```mermaid
sequenceDiagram
    participant Sie
    participant Assistent as Assistent (z.B. ChatGPT)
    participant {{< app short >}} as {{< app >}}
    Sie->>Assistent: Connector mit der Endpunkt-Adresse anlegen
    Assistent->>{{< app short >}}: Erste Anfrage ohne Berechtigung
    {{< app short >}}-->>Assistent: Hinweis, wo die Anmeldung erfolgt
    Assistent->>Sie: Weiterleitung zu {{< app short >}}
    Sie->>{{< app short >}}: Anmelden und «Erlauben» wählen
    {{< app short >}}-->>Assistent: Rückleitung mit einmaligem Code
    Assistent->>{{< app short >}}: Code gegen Zugriff eintauschen
    Assistent->>{{< app short >}}: Abfragen, z.B. Positionen
```
Ein so erteilter Zugriff gilt höchstens 90 Tage. Danach müssen Sie ihn im Assistenten erneut erlauben. Die berechtigten Anwendungen sehen Sie im selben Dialog unter der Tabelle der persönlichen Token, bei der Überschrift **Per Anmeldung berechtigte Anwendungen (OAuth)**. Die Tabelle nennt die **Anwendung**, unter **Identifiziert durch** die Adresse, mit der sie sich ausweist, und unter **Zuletzt erneuert** den Zeitpunkt, an dem sie ihren Zugriff zuletzt verlängert hat. Wählen Sie eine Anwendung aus, erscheint über der Tabelle die Schaltfläche **Widerrufen**; sie beendet den Zugriff der Anwendung sofort. Es können höchstens zehn Anwendungen gleichzeitig berechtigt sein; erlauben Sie derselben Anwendung erneut, ersetzt die neue Berechtigung die alte.
{{% callout note %}}
Ein solcher Connector greift von den Servern des Anbieters aus dem Internet auf Ihre {{< app short >}}-Instanz zu. Die Instanz muss deshalb unter einem öffentlichen Domänennamen mit HTTPS erreichbar sein. ChatGPT und Claude verbinden sich nur über IPv4: Eine Instanz, die wie bei vielen Heimanschlüssen mit DS-Lite nur über IPv6 erreichbar ist, können sie nicht verwenden. Ein Assistent, der auf Ihrem eigenen Rechner läuft, wie Claude Code, braucht diese öffentliche Erreichbarkeit nicht, solange er die Instanz erreicht.
{{% /callout %}}
## Einschränkungen
- Ein Token oder eine OAuth-Anmeldung wird nur über eine verschlüsselte Verbindung (HTTPS) angenommen. Eine Instanz, die im lokalen Netz nur über HTTP erreichbar ist, kann mit KI-Assistenten nicht verwendet werden.
- Buchungen über einen Assistenten sind nicht möglich, auch nicht mit einer schreibenden Berechtigung.
- Ruft ein Assistent ein Werkzeug auf, das seine Berechtigung nicht umfasst, wird der Aufruf abgewiesen. Manche Assistenten bitten Sie dann, die Berechtigung zu erweitern; sonst erstellen Sie ein Token mit der nötigen Berechtigung oder erlauben den Zugriff erneut mit dem Kontrollkästchen.
- Ein Assistent erreicht nur Ihren eigenen Mandanten, auch wenn Sie weitere Mandanten verwalten.
- Zugriffstoken und berechtigte Anwendungen werden beim [Export der persönlichen Daten]({{% relref "/intro/settings" %}}) nicht exportiert. Beim Löschen Ihres Benutzerkontos werden sie mitgelöscht.
- Schliesst der Administrator den MCP-Server, wird jedes Token sofort abgewiesen, und es lassen sich keine neuen Token erstellen. Bestehende Token können Sie weiterhin einsehen und widerrufen.
## Für Administratoren
{{% product gt %}}Der MCP-Server ist in jeder Installation enthalten, aber nach der Installation geschlossen. Sie öffnen ihn in den [globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}) mit **gt.mcp.use** = `1`; mit `0` schliessen Sie ihn wieder. Für Fragen zu {{< app short >}} selbst lädt die Instanz das Handbuch von `grafioschtrader.github.io`, und zwar erst, wenn ein Assistent danach fragt. Sie braucht dafür einen direkten Zugang über HTTPS, ein Proxy wird nicht unterstützt. Möchten Sie diese Abfragen nicht anbieten, setzen Sie in der Datei `application-production.properties` die Eigenschaft `gt.mcp.help.index.url` auf einen leeren Wert und starten {{< app short >}} neu.{{% /product %}} Unter **g.public.base.url** tragen Sie die öffentliche HTTPS-Adresse der Instanz ein, zum Beispiel `https://gt.example.org`. Aus ihr bildet {{< app short >}} den Endpunkt im Dialog und alle Adressen der Anmeldung per OAuth. Mit dem Wert `none` funktionieren nur persönliche Zugriffstoken. Beide Einstellungen wirken ohne Neustart; den Menüpunkt sehen Benutzer nach ihrer nächsten Anmeldung.
