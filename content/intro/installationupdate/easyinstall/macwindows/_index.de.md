---
title: "Grafioschtrader auf Mac und Windows"
date: 2026-12-18T12:00:00+01:00
draft: false
weight: 30
archetype: "default"
---
Grafioschtrader (GT) ist für einen Rechner gebaut, der ständig läuft. Die täglichen Aufgaben für Kurse, Dividenden, Daueraufträge und Bestände laufen zu festen Zeiten, Alarme werden alle fünf Minuten geprüft, und GTNet-Partner erwarten eine Instanz, die jederzeit erreichbar ist. Ein Mac oder ein Windows-PC, der schläft, ausgeschaltet wird oder das Netzwerk verlässt, erfüllt das nicht. Mit Docker Desktop läuft GT trotzdem auf einem solchen Rechner, und zwar mit denselben Containern wie auf einem Linux-Server (siehe [Docker-Architektur](../dockerarchitecture/)). Dieser Weg eignet sich, um GT mit den eigenen Daten auszuprobieren, bevor man sich für einen dauerhaften Rechner entscheidet, oder für eine einzelne Person, deren Rechner an den meisten Tagen läuft und die in Kauf nimmt, dass Kurse und Buchungen nur nachgeführt werden, solange der Rechner wach ist.
{{% callout style="tip" title="Empfehlung für den dauerhaften Betrieb" %}}
Für den dauerhaften Betrieb ist ein Linux-Rechner die Empfehlung, der ständig läuft. GT wird dann vom Mac oder PC aus über den Browser bedient. Dafür kommen drei Varianten in Frage:
- **Raspberry Pi oder ein anderer kleiner Linux-Rechner zu Hause**: Die Daten bleiben in den eigenen vier Wänden, und ausser dem Strom fallen keine laufenden Kosten an. Für den Zugriff von unterwegs und für GTNet müssen eine Domain und der Router eingerichtet werden.
- **Virtual Private Server (VPS)**: Ein gemieteter virtueller Server in einem Rechenzentrum kostet eine monatliche Gebühr, ist dafür rund um die Uhr unter einer festen öffentlichen Adresse erreichbar, unabhängig vom Internetanschluss und Router zu Hause. Für eine Installation mit wenigen Benutzern sollte er mindestens 2 GB, besser 4 GB Arbeitsspeicher haben.
- **Rootserver**: Ein gemieteter Server, dessen Hardware man mit niemandem teilt, bietet mehr Leistung, kostet aber auch mehr als ein VPS. Er lohnt sich, wenn viele Benutzer mit GT arbeiten oder auf demselben Server noch andere Anwendungen laufen. Für GT allein genügt meistens ein VPS.

Auf allen drei Varianten lässt sich GT mit dem Linux-Installer oder mit Docker einrichten, siehe [Einfache Installation](../). Ein einfaches Webhosting genügt nicht, weil die Installation Root-Rechte auf dem Server benötigt.
{{% /callout %}}

Ein VPS oder Rootserver ist aus dem ganzen Internet erreichbar. GT sollte dort deshalb nur mit einer Domain und HTTPS betrieben werden; das Zertifikat beschaffen beide Installationswege selbst. Für die Updates des Betriebssystems ist man in der Regel selbst verantwortlich, und die Sicherungen gehören zusätzlich auf ein Gerät ausserhalb des Servers. Zudem liegen die Finanzdaten bei einem Anbieter, dem man vertrauen muss. Wer GT zuerst auf dem Mac oder PC ausprobiert, kann seine Daten später mitnehmen: Auf dem Linux-Rechner wird dieselbe Version von GT mit Docker installiert und dort eine [Sicherung](#wo-die-daten-liegen) wiederhergestellt.

## Was eine Installation mit Docker Desktop nicht bietet

| Nicht möglich | Grund |
|---|---|
| Öffentliche Domain, Let's Encrypt, DuckDNS | Dafür müssen die Ports 80 und 443 eines Rechners rund um die Uhr erreichbar sein. |
| Zugriff von anderen Geräten im Netzwerk | GT ist nur auf dem eigenen Rechner unter `localhost` erreichbar. |
| GTNet | Andere Instanzen erreichen `localhost` nicht, und die Instanz ist nicht ständig online. |
| Anbindung von KI-Assistenten (MCP) | Dafür ist HTTPS nötig. |
| Alarme während der Rechner schläft | Eine Prüfung, die in den Schlaf fällt, wird nicht wiederholt. |
| Garantierte tägliche Läufe | Eine tägliche Aufgabe, die während Schlaf oder Ausschalten verpasst wurde, holt GT einmal nach, wenn der Rechner innerhalb von 24 Stunden wieder läuft. Eine längere Pause schliesst der nächste reguläre Lauf. |

## Einrichtung

Zuerst wird [Docker Desktop](https://docs.docker.com/desktop/) installiert und gestartet. In den Einstellungen von Docker Desktop sollte unter «General» die Option «Start Docker Desktop when you sign in» eingeschaltet werden, damit GT mit dem Rechner wieder startet. Danach genügt ein einziger Befehl: auf dem Mac im Terminal, unter Windows in der PowerShell. Unter Windows wird zusätzlich Git für Windows benötigt; fehlt es, bietet die Einrichtung an, es zu installieren. Die genauen Befehle stehen im Abschnitt «macOS and Windows (Docker Desktop)» des [Docker-README](https://github.com/grafioschtrader/grafioschtrader/tree/master/docker#macos-and-windows-docker-desktop).

Die Einrichtung lädt die neueste Version in den Ordner `Grafioschtrader` im eigenen Benutzerverzeichnis, prüft, ob deren Images bereits veröffentlicht sind, und stellt dann einige Fragen: die E-Mail-Adresse des Administrators, den Weg für ausgehende E-Mails und die maximale Anzahl Benutzer. Ist Port 80 bereits belegt, fragt sie zudem nach einem anderen Port. Eine Domain wird nicht abgefragt. Nach der Einrichtung ist GT unter `http://localhost/grafioschtrader/` erreichbar, bei einem anderen Port unter `http://localhost:<Port>/grafioschtrader/`.

Die maximale Anzahl Benutzer beträgt standardmässig eins. Das erste Konto, das seine Registrierung bestätigt, belegt diesen Platz. Deshalb registriert man sich zuerst mit der angegebenen Administrator-Adresse; dieses Konto erhält die Administratorrechte. Pro Docker Desktop ist nur eine Installation von GT möglich.

## E-Mails im lokalen Postfach

Für die Registrierung, das Zurücksetzen des Passworts und Alarme verschickt GT E-Mails. Statt eines Mailservers des eigenen Anbieters kann die Einrichtung ein lokales Postfach einrichten, das im Browser unter `http://localhost:8025/` geöffnet wird. Die Bestätigungs-E-Mail der Registrierung erscheint dann dort. Die Nachrichten bleiben bei einem Neustart erhalten, sind aber nicht Teil einer Sicherung. Jeder Benutzer des Rechners kann dieses Postfach öffnen, auch die E-Mails zum Zurücksetzen des Passworts. Auf einem Rechner, den mehrere Personen nutzen, ist deshalb ein richtiger Mailserver vorzuziehen. Wer später wechseln möchte, führt das Installationsskript erneut aus; frühere Nachrichten im lokalen Postfach sind nach einem Wechsel zurück wieder vorhanden.

## Starter für Update, Sicherung und Wiederherstellung

Im Ordner `docker` der Installation liegen Starter, die mit einem Doppelklick ausgeführt werden:

| Zweck | Mac | Windows |
|---|---|---|
| Update auf die neueste Version | `Update.command` | `update.cmd` |
| Sicherung | `Backup.command` | `backup.cmd` |
| Wiederherstellung einer Sicherung | `Restore.command` | `restore.cmd` |
| Deinstallation | `Uninstall.command` | `uninstall.cmd` |

Ein Update, solange die Images einer eben veröffentlichten Version noch erstellt werden, verändert nichts, und GT läuft weiter; nach etwa einer halben Stunde gelingt es. Vor jedem Update legt GT selbst eine Sicherung an. Die Deinstallation fragt, ob auch die Daten gelöscht werden sollen.

## Wo die Daten liegen

Die Daten von GT liegen innerhalb von Docker Desktop. «Reset to factory defaults», «Clean / Purge data» und das Deinstallieren von Docker Desktop löschen sie. Die Sicherungen dagegen landen im Ordner `docker/backups` der Installation auf dem Rechner selbst und überstehen das, nicht aber den Verlust des Rechners. Sie sollten deshalb regelmässig auf ein anderes Gerät kopiert werden, beispielsweise auf einen USB-Stick oder einen Netzwerkspeicher. Eine Sicherung enthält die Datenbank, die Passwörter der Installation und die Einstellungen; sie ist nur für den eigenen Benutzer lesbar.

{{< mermaid >}}
graph LR
    subgraph R["Mac oder Windows-PC"]
        subgraph DD["Docker Desktop"]
            C["Container und Datenbank"]
        end
        B["Ordner docker/backups"]
    end
    U["Anderes Gerät<br/>USB-Stick, Netzwerkspeicher"]
    C -->|"Sicherung"| B
    B -->|"Kopieren"| U
    B -->|"Wiederherstellung"| C
{{< /mermaid >}}

Eine Sicherung lässt sich nur in eine Installation derselben Version laden. Nach dem Zurücksetzen von Docker Desktop oder auf einem neuen Rechner wird GT deshalb zuerst mit dem Einrichtungsbefehl neu installiert, die Sicherung in den Ordner `docker/backups` kopiert und dann mit dem Starter für die Wiederherstellung geladen. Die Wiederherstellung ersetzt die ganze Datenbank; danach meldet man sich mit den Konten aus der Sicherung an.

## GT vollständig entfernen

Der Starter für die Deinstallation entfernt die Container von GT und fragt, ob auch die Daten gelöscht werden sollen. Wer mit «y» antwortet und die Rückfrage mit `DELETE` bestätigt, löscht die Datenbank und das lokale Postfach endgültig; eine Sicherung wird vorher nicht angelegt. Wer mit «N» antwortet, behält die Daten in Docker Desktop und kann GT später wieder starten.

In beiden Fällen bleiben die heruntergeladenen Images in Docker Desktop und der Ordner `Grafioschtrader` im eigenen Benutzerverzeichnis zurück. Um GT vollständig zu entfernen, antwortet man bei der Deinstallation mit «y» und löscht danach in Docker Desktop unter «Images» die Images `grafioschtrader-backend`, `grafioschtrader-web`, `mariadb` und `axllent/mailpit`; die beiden letzten nur, wenn kein anderes Programm sie verwendet. Zum Schluss wird der Ordner `Grafioschtrader` gelöscht. Er enthält die Einstellungen und im Unterordner `docker/backups` die Sicherungen mit den Passwörtern der Installation. Wer die Sicherungen behalten möchte, kopiert sie vorher auf ein anderes Gerät. Docker Desktop und unter Windows Git für Windows bleiben installiert; sie lassen sich bei Bedarf wie andere Programme deinstallieren. Die entsprechenden Befehle für Terminal und PowerShell stehen im Abschnitt «Removing Grafioschtrader completely» des [Docker-README](https://github.com/grafioschtrader/grafioschtrader/tree/master/docker#removing-grafioschtrader-completely).

## Weitere Hinweise
- Passkeys funktionieren nur unter der Adresse mit `localhost`, nicht unter `http://127.0.0.1/…`.
- Die Container erhalten den Arbeitsspeicher, den Docker Desktop seiner virtuellen Maschine zuteilt, nicht den ganzen Arbeitsspeicher des Rechners. Bei weniger als 3 GB warnt die Einrichtung und nennt die Stelle, an der sich der Wert erhöhen lässt.
- Die tägliche Kette für Kurse und Dividenden beginnt auf einem solchen Rechner zufällig zwischen 09:00 und 10:53 Uhr Ortszeit statt am frühen Morgen, weil ein Arbeitsplatzrechner frühmorgens oft ausgeschaltet ist. Nach der Umstellung zwischen Sommer- und Winterzeit verschiebt sie sich um eine Stunde.
- Getestet werden die Skripte bei jeder Änderung auf Windows mit Git Bash und auf macOS. Unterstützt sind Windows 11 mit dem WSL-2-Backend und Macs mit Apple-Silicon-Prozessor; Intel-Macs und Windows 10 sollten ebenfalls funktionieren, sind aber nicht getestet.
