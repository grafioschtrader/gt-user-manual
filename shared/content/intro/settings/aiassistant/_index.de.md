---
title: "KI-Assistenten (MCP)"
date: 2026-12-10T18:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
Ein KI-Assistent, den Sie bereits verwenden, kann Ihre {{% product gt %}}Portfolios{{% /product %}}{{% product gl %}}Daten{{% /product %}} in {{< app >}} lesen und Fragen dazu beantworten{{% product gt %}}, etwa «Wie hat sich mein Portfolio dieses Jahr entwickelt?» oder «Welche Dividenden habe ich 2025 erhalten?»{{% /product %}}. Der Assistent verbindet sich dazu über das Model Context Protocol (MCP) mit dem MCP-Server Ihrer {{< app short >}}-Instanz. Den Dialog dafür öffnen Sie in der **Menüleiste** über den Menüpunkt **Einstellungen** mit dem Eintrag **KI-Assistenten (MCP)…**. Der Eintrag erscheint nur, wenn der Administrator den MCP-Server geöffnet hat, und erst nach Ihrer nächsten Anmeldung. Haben Sie in einen verwalteten Klienten gewechselt, fehlt er; kehren Sie zuerst mit **Zurück zu mir** zu Ihrem eigenen Mandanten zurück.
{{% callout warning %}}
Die Antworten, die Ihr Assistent von {{< app >}} erhält, gehen an den Anbieter seines Sprachmodells. Nur ein lokales Modell mit einem lokalen Client behält Ihre Daten im Haus. Ein Widerruf stoppt künftige Zugriffe, löscht aber bereits übertragene Daten nicht.
{{% /callout %}}
## Was ein Assistent darf
Mit der Berechtigung **Lesen** ist der Zugriff ausschliesslich lesend. Mit der Berechtigung **Schreiben** kann ein Assistent zusätzlich die schreibenden Werkzeuge der Anwendung verwenden{{% product gt %}}, in {{< app short >}} also Alarme anlegen und löschen{{% /product %}}. Transaktionen erfassen, ändern oder löschen kann ein Assistent in keinem Fall. Er erreicht immer Ihren eigenen Mandanten mit allen seinen Daten, nie einen Mandanten, den Sie für jemand anderen verwalten. Die Zahlen stammen aus denselben Berechnungen wie die Berichte der Benutzeroberfläche{{% product gt %}}; Beträge in der Hauptwährung entsprechen deshalb denen in {{< app short >}}{{% /product %}}.
Der Assistent wählt selbst, welche Abfrage er für Ihre Frage braucht. {{% product gt %}}Zur Verfügung stehen ihm die folgenden elf Abfragen:
- Er kann die Portfolios mit ihren Wertschriften- und Geldkonten auflisten.
- Er kann die Werte aller Portfolios an einem Stichtag abfragen, gruppiert nach Portfolio oder nach Währung, wie im Bericht {{% optref "/reportportfolio/portfolios" "Portfolios und Portfolio" %}}.
- Er kann die Positionen an einem Stichtag mit Stückzahl, Kurs, Wert, Gewinn/Verlust und Währungsgewinn lesen.
- Er kann die Performance zwischen zwei Daten abfragen, wie im Bericht {{% optref "/reportportfolio/periodperformance" "Periodenertrag" %}}, samt zeitgewichteter und geldgewichteter Rendite und dem Vergleich mit der gespeicherten oder einer anderen Benchmark.
- Er kann Erträge und Kosten pro Kalenderjahr lesen, wie im Bericht {{% optref "/reportportfolio/dividends" "Dividende und Zins" %}}.
- Er kann die Transaktionen in einem Instrument bis zu einem Stichtag lesen.
- Er kann die Buchungen eines Geldkontos in einem Kalenderjahr lesen.
- Er kann Wertpapiere und Währungspaare suchen, die in {{< app short >}} vorhanden sind.
- Er kann die Alarme auflisten, die er anlegen kann, auch wenn Sie sie in der Benutzeroberfläche erstellt haben.
- Er kann in diesem Benutzerhandbuch und in den Anleitungen zu Installation und Betrieb nach einer Antwort suchen.
- Er kann eine gefundene Seite ganz lesen.{{% /product %}}
Damit Ihre Daten und die Instanz geschützt bleiben, sind die Abfragen begrenzt. Ein Benutzer kann höchstens 10 Abfragen pro Minute und 100 pro Stunde stellen, dazu kommt ein Tageslimit, das der Administrator unter [Limite Informationsklasse]({{% relref "/admindata/entitylimit" %}}) als **MCP-Werkzeugaufrufe** festlegt (standardmässig 500). Rechenintensive Berichte laufen pro Benutzer nicht gleichzeitig. Wird ein Limit erreicht, erhält der Assistent eine Meldung, wann er es erneut versuchen kann.
{{% product gt %}}
## Fragen zu GT selbst
Sie können den Assistenten auch fragen, wie etwas in {{< app short >}} funktioniert, etwa «Wie erfasse ich eine Abspaltung?» oder «Was bedeutet der Währungsgewinn?». Er sucht die Antwort in diesem Benutzerhandbuch und in den englischen Anleitungen zu Installation und Betrieb und nennt Ihnen die Seite, auf die er sich stützt. Tut er das nicht von sich aus, bitten Sie ihn, in der Hilfe von {{< app short >}} nachzuschlagen. Das Handbuch beschreibt immer die neueste Version; läuft Ihre Instanz mit einer älteren, kann eine beschriebene Funktion noch fehlen.
## Alarme über einen Assistenten
Mit der Berechtigung **Schreiben** kann ein Assistent drei Arten von Alarmen für Sie anlegen, und zwar für jeweils ein Wertpapier. Ein **Kursalarm** meldet, wenn der letzte Kurs eine untere Grenze nach unten oder eine obere Grenze nach oben durchbricht, zum Beispiel «Informiere mich, wenn Nestlé unter 80 Franken fällt». Die Grenzen gelten in der Währung des Wertpapiers; nennen Sie eine andere Währung, sucht der Assistent die passende Notierung oder fragt nach. Ein **Positionsalarm** meldet, wenn Ihre offene Position in einem Wertpapier um einen bestimmten Prozentsatz im Gewinn oder im Verlust steht, etwa «Informiere mich, wenn meine Position in Roche 10 Prozent im Plus ist». Er misst über alle Portfolios hinweg den nicht realisierten Gewinn gegenüber den verbleibenden Einstandskosten, ohne Dividenden. Ein **Veränderungsalarm** meldet, wenn der Kurs gegenüber dem Schlusskurs vor einer Anzahl Kalendertagen um einen Prozentsatz steigt oder fällt, etwa «Informiere mich, wenn Novartis innerhalb eines Tages 10 Prozent gewinnt oder verliert». Prozentsätze sind ganze Zahlen.
Ein so angelegter Alarm ist ein gewöhnlicher Alarm von {{< app short >}}. Sie finden ihn unter den {{% optref "/algoalert/alert" "Alarmen" %}} und können ihn dort ändern oder löschen. Benachrichtigt werden Sie auf denselben Wegen wie bei jedem anderen Alarm; der Assistent sagt Ihnen beim Anlegen, ob eine Nachricht ankommen wird. Ohne anderen Wunsch meldet ein Alarm nur einmal und schaltet sich danach selbst aus. Sagen Sie dem Assistenten, dass Sie bei jedem Ereignis informiert werden möchten, meldet er höchstens einmal pro Tag und Richtung. Bitten Sie um einen Alarm, den es schon gibt, legt der Assistent keinen zweiten an, sondern nennt den bestehenden; ist dieser ausgeschaltet, schaltet er ihn nur auf Ihren Wunsch wieder ein. Eine andere Grenze ergibt einen zusätzlichen Alarm. Um einen Alarm zu ändern, löscht ihn der Assistent und legt ihn neu an.
Ein Kursalarm meldet nur das Durchbrechen einer Grenze. Liegt der Kurs beim Anlegen schon jenseits der Grenze, kommt die erste Meldung erst, wenn er zurückkehrt und die Grenze erneut durchbricht; der Assistent weist Sie darauf hin. Positions- und Veränderungsalarme prüfen dagegen bei jeder Auswertung, ob die Bedingung erfüllt ist. Alarme innerhalb einer Hierarchie mit regelbasiertem Handel sowie andere Arten, etwa der gleitende Durchschnitt oder der RSI, kann ein Assistent weder sehen noch anlegen oder löschen.
{{% /product %}}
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
Der Dialog **KI-Assistenten (MCP)** beginnt mit den Hinweisen zum Datenschutz und dem Endpunkt. Darunter folgt die Überschrift **Persönliche Zugriffstoken** mit der Tabelle Ihrer Token. Über der Tabelle steht die Schaltfläche **Token erstellen**; denselben Befehl finden Sie im Kontextmenü der Tabelle. Sie öffnet den gleichnamigen Dialog. Geben Sie einen **Token-Name** ein, unter dem Sie das Token später wiedererkennen, zum Beispiel den Namen des Assistenten oder des Geräts, und wählen Sie die **Gültigkeit in Tagen** zwischen 1 und 365 Tagen. Unter **Berechtigung** wählen Sie **Lesen** oder **Schreiben**. Ein Token mit **Schreiben** gilt höchstens 90 Tage; wählen Sie es, setzt der Dialog eine längere Gültigkeit auf 90 Tage herab. Ist Ihr eigener Mandant schreibgeschützt, lässt sich kein Token mit **Schreiben** erstellen. Nach dem Speichern zeigt {{< app short >}} das Token genau einmal an. Kopieren Sie es mit **Kopieren** sofort; damit gelangt es in die Zwischenablage, und der Dialog schliesst sich. Später lässt es sich nicht mehr abrufen, denn {{< app short >}} speichert nur einen daraus berechneten Prüfwert. Das neue Token erscheint gleich nach dem Erstellen in der Tabelle.
Unter **Endpunkt** steht die Adresse, die Sie in Ihrem Assistenten eintragen, und das **Konfigurationsbeispiel** zeigt eine fertige Konfiguration für Claude Code, in die Sie Ihr Token für `<TOKEN>` einsetzen. Erscheint stattdessen die Meldung, dass der Administrator die öffentliche Adresse noch nicht konfiguriert hat, fragen Sie ihn danach.
Die Tabelle zeigt pro Token den **Token-Anfang**, die **Berechtigung**, wann es **Erstellt** wurde, wann es **Läuft ab** und wann es **Zuletzt verwendet** wurde. So erkennen Sie ein Token, das Sie nicht mehr brauchen. Wählen Sie es in der Tabelle aus; neben **Token erstellen** erscheint dann die Schaltfläche **Widerrufen**, die auch im Kontextmenü steht. Ein Token kann nicht geändert werden; für eine andere Gültigkeit widerrufen Sie es und erstellen ein neues. Sie können höchstens fünf Token besitzen. Abgelaufene Token zählen dabei mit, bis {{< app short >}} sie 30 Tage nach ihrem Ablauf selbst löscht.
{{% callout warning %}}
Behandeln Sie ein Token wie ein Passwort. Setzen Sie es nie in einen Connector ein, der mit einer Organisation oder einem Team geteilt ist: Jedes Mitglied würde Ihre Daten lesen.
{{% /callout %}}
## Anmeldung per OAuth, zum Beispiel Claude, ChatGPT oder Grok
Bei einem Assistenten wie Claude, ChatGPT oder Grok legen Sie einen benutzerdefinierten Connector an und tragen als Adresse des Connectors nur den Endpunkt ein, den der Dialog anzeigt, zum Beispiel `https://gt.example.org/api/mcp`. Geben Sie die Adresse genau so ein, ohne Schrägstrich am Ende. Eine Client-ID oder ein Secret brauchen Sie nicht; wo der Assistent danach fragt, wählen Sie die veröffentlichte Identität des Assistenten, bei Claude etwa «Claudes veröffentlichte Identität verwenden». Beim Verbinden schickt Sie der Assistent auf die Seite **Zugriff auf {{< app >}} erlauben** von {{< app short >}}. Sind Sie nicht angemeldet, melden Sie sich zuerst an. Die Seite nennt die Anwendung und die Adresse, unter der sie sich ausweist, und beschreibt den Lesezugriff.{{% product gt %}} Bittet die Anwendung auch ums Schreiben, steht darunter das Kontrollkästchen «Auch Kursalarme anlegen und löschen erlauben». Es ist nicht vorausgewählt: Lassen Sie es leer, erhält die Anwendung nur Lesezugriff. Ist Ihr Mandant schreibgeschützt, fehlt das Kontrollkästchen, und die Seite weist darauf hin, dass nur Lesezugriff gewährt werden kann.{{% /product %}} Mit **Erlauben** geben Sie den Zugriff frei, mit **Ablehnen** verweigern Sie ihn. In beiden Fällen leitet {{< app short >}} Sie zum Assistenten zurück.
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
- Buchungen über einen Assistenten sind nicht möglich, auch nicht mit der Berechtigung **Schreiben**.
- Ruft ein Assistent mit der Berechtigung **Lesen** ein schreibendes Werkzeug auf, wird der Aufruf abgewiesen. Manche Assistenten bitten Sie dann, die Berechtigung zu erweitern; sonst erstellen Sie ein Token mit **Schreiben** oder erlauben den Zugriff erneut mit dem Kontrollkästchen.
- Ein Assistent erreicht nur Ihren eigenen Mandanten, auch wenn Sie weitere Mandanten verwalten.
- Zugriffstoken und berechtigte Anwendungen werden beim [Export der persönlichen Daten]({{% relref "/intro/settings" %}}) nicht exportiert. Beim Löschen Ihres Benutzerkontos werden sie mitgelöscht.
- Schliesst der Administrator den MCP-Server, wird jedes Token sofort abgewiesen, und es lassen sich keine neuen Token erstellen. Bestehende Token können Sie weiterhin einsehen und widerrufen.
## Für Administratoren
{{% product gt %}}Der MCP-Server ist in jeder Installation enthalten, aber nach der Installation geschlossen. Sie öffnen ihn in den [globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}) mit **gt.mcp.use** = `1`; mit `0` schliessen Sie ihn wieder. Für Fragen zu {{< app short >}} selbst lädt die Instanz das Handbuch von `grafioschtrader.github.io`, und zwar erst, wenn ein Assistent danach fragt. Sie braucht dafür einen direkten Zugang über HTTPS, ein Proxy wird nicht unterstützt. Möchten Sie diese Abfragen nicht anbieten, setzen Sie in der Datei `application-production.properties` die Eigenschaft `gt.mcp.help.index.url` auf einen leeren Wert und starten {{< app short >}} neu.{{% /product %}} Unter **g.public.base.url** tragen Sie die öffentliche HTTPS-Adresse der Instanz ein, zum Beispiel `https://gt.example.org`. Aus ihr bildet {{< app short >}} den Endpunkt im Dialog und alle Adressen der Anmeldung per OAuth. Mit dem Wert `none` funktionieren nur persönliche Zugriffstoken. Beide Einstellungen wirken ohne Neustart; den Menüpunkt sehen Benutzer nach ihrer nächsten Anmeldung.
