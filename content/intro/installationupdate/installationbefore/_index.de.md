---
title: "Unterschiedliche Installationsarten"
date: 2026-12-18T18:54:47+01:00
draft: false
weight: 55
archetype: "default"
---
Grafioschtrader (GT) kann für unterschiedliche Nutzungen installiert werden.

## Domain und TLS-Zertifikat entscheiden über den Funktionsumfang
{{% callout style="important" title="Zuerst die Domain, dann die Installationsart" %}}
Welche Funktionen Ihnen zur Verfügung stehen, hängt kaum davon ab, wie Sie GT installieren, sondern davon, ob Ihre Instanz unter einem **Domainnamen mit TLS-Zertifikat** (HTTPS) erreichbar ist. Beides ist kostenlos möglich: Eine dynamische Domain, beispielsweise von [DuckDNS](https://www.duckdns.org/), genügt, und das Zertifikat stellt [Let's Encrypt](https://letsencrypt.org/) aus.
{{% /callout %}}
Die erste Tabelle zeigt, welche Installationsart eine Domain mit TLS-Zertifikat zulässt.

| Installationsart | Mit Domain und TLS-Zertifikat | Ohne Domain, im eigenen Netzwerk | Nur auf dem eigenen Rechner |
|---|:---:|:---:|:---:|
| [Linux-Installer]({{% relref "/intro/installationupdate/easyinstall/linuxinstaller" %}}) | ✓ | ✓ | – |
| [Docker auf einem Linux-Rechner]({{% relref "/intro/installationupdate/easyinstall/dockerarchitecture" %}}) | ✓ | ✓ | – |
| [Manuelle Installation](https://github.com/grafioschtrader/grafioschtrader/wiki/Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) | ✓ | ✓ | – |
| [Docker Desktop auf Mac oder Windows]({{% relref "/intro/installationupdate/easyinstall/macwindows" %}}) | – | – | ✓ |

Die zweite Tabelle zeigt, was GT in diesen drei Betriebsarten bietet. Nur mit Domain und TLS-Zertifikat steht alles zur Verfügung.

| Funktion | Mit Domain und TLS-Zertifikat | Ohne Domain, im eigenen Netzwerk | Nur auf dem eigenen Rechner (Docker Desktop) |
|---|:---:|:---:|:---:|
| GT im Browser | ✓ von überall | nur im eigenen Netzwerk | nur auf diesem Rechner |
| Verschlüsselte Verbindung | ✓ | – | nicht nötig |
| [GTNet]({{% relref "/admindata/gtnet" %}}) mit Partnern im Internet | ✓ | – | – |
| Telefonanwendung (mobile App) | ✓ von überall | nur im eigenen Netzwerk | – |
| [Alarme]({{% relref "/algoalert/alert" %}}) als GT Nachricht und E-Mail | ✓ | ✓ | nur solange der Rechner läuft |
| Alarme als [Push-Benachrichtigung]({{% relref "/intro/settings/pushnotification" %}}) | ✓ | – | – |
| Anmeldung mit [Passkey]({{% relref "/intro/settings#passkeys" %}}) | ✓ | – | ✓ |
| [KI-Assistenten (MCP)]({{% relref "/intro/settings/aiassistant" %}}) | ✓ | – | – |

Damit Push-Benachrichtigungen, Passkeys und die Anmeldung von KI-Assistenten mit einer Domain funktionieren, trägt der Administrator nach der Installation in den [globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}) unter `g.public.base.url` die öffentliche Adresse ein, zum Beispiel `https://gt.example.org`. GTNet und die KI-Assistenten müssen zudem eingeschaltet werden. Ist Ihr Internetanschluss nur über IPv6 erreichbar, wie oft bei DS-Lite, können ChatGPT und Claude Ihre Instanz trotz Domain nicht verwenden.

{{< youtube thVvVatOl-c >}}


### Lokale Installation ohne DNS und SSL/TLS Zertifikate
Es ist durchaus möglich GT lokal oder in einem lokalen Netzwerk zu installieren. Software-Entwickler arbeiten meistens mit einer lokalen Version. Sie können GT auch in einem lokalen Netzwerk ohne Domain Name System (DNS) nutzen, allerdings verzichten Sie dabei auf ein SSL/TLS Zertifikat.
+ **Vorteile**: 
  + Installation ist einfacher, kein DNS und TLS Zertifikat.
  + Sicher von Angriffen ausserhalb des lokalen Netzes.
  + Auch die geteilten Daten gehören Ihnen und Sie haben die Benutzerrechte des Administratoren.
+ **Nachteile**:
  + Sie müssen alle Ihre **geteilten Daten** selber verwalten.
  + Ihre Instanz kann über GTNet keine **Kursdaten** mit **GT-Instanzen** im Internet austauschen und bleibt damit ganz von den externen Datenquellen abhängig.
  + Die Telefonanwendung erreicht Ihre GT-Instanz nur im eigenen Netzwerk, und Push-Benachrichtigungen sind nicht möglich.

### Installation mit DNS und SSL/TLS Zertifikate
Sie können eine **GT-Instanz** für Ihre alleinige oder allgemeine Nutzung installieren. Dabei verwenden Sie **DNS** und ein **SSL/TLS Zertifikat**.
+ **Vorteile**: 
  + Sie können von den **anderen Benutzer profitieren**, da eine gemeinsame Verwaltung der **geteilten Daten**.
  + Alle Funktionen von GT stehen zur Verfügung, auch GTNet, Push-Benachrichtigungen und KI-Assistenten.
+ **Nachteil**:
  + Installation ist komplizierter.

#### Selbst gehostet mit DDNS/DNS und TLS Zertifikat
Eine kleine Installation mit wenigen Benutzer läuft schon auf einem privaten [Raspberry Pi 4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/). Ein TLS Zertifikat kriegen Sie bei [Let's Encrypt](https://letsencrypt.org/) gratis. Kostenlose freie dynamische DNS gibt es beispielsweise bei [DuckDNS](https://www.duckdns.org/). Leider ist bei vielen Internetanbietern die Upload Geschwindigkeit noch immer sehr gering, dies kann zu Verzögerungen bei externen Zugriffen auf Ihren an das Internet angeschlossenen Heim-Server führen.

Alternativ gibt es heute günstige Virtual Private Server (VPS), diese haben nicht den Nachteil von Upload Geschwindigkeiten oder einer sich ändernden IP-Adresse. Zudem müssen Sie sich auch nicht um die Firewall ihres Heimrouters kümmern.

#### Anbieter als (SaaS)
Falls Sie über die entsprechenden Computerressourcen im Internet verfügen, können Sie GT auch als **Software as a Service** (SaaS) anbieten. Dabei gibt es heute eine vielzahl von Möglichkeiten wie beispielsweise Root- und Virtual Server.

## Warum ein TLS Zertifikat
GTs **Benutzerauthentifizierung** basiert auf dem **JSON Web Token**. Für die Kommunikation im Internet ist ein **TLS Serverzertifikat** für GT notwendig, andernfalls kann keine sichere Verbindung zwischen dem Client und Server bzw. Server und Server statt finden. Zusätzlich sind dadurch Ihre sensiblen Finanzdaten geschützt.

### JSON Web Token (JWT)
Lange Zeit wurden Cookies für die Benutzerauthentifizierung im Web verwendet. Dies funktioniert für bestimmte Anwendungen sehr gut, hat aber den Nachteil, dass der Authentifizierungsvorgang einen Webbrowser benötigt. GT ist eine Single-Page-Webanwendung (SPA) die vorwiegend über ein REST-API mit dem Back-End kommuniziert. Dieses REST-API kann auch von einem nicht Webbrowser genutzt werden. Daher basiert die Authentifikation von GT auf dem **JSON Web Token** (JWT). Wer dieses **JWT** besitzt hat den Schlüssel der **Authentifizierung** und damit den **Zugang** zu den Daten, welche damit geschützt sind. Damit dieses **JWT** nicht in "falsche Hände" gerät, muss die Kommunikation im öffentlichen Netzwerk über eine **HTTPS-Verbindung** erfolgen.
