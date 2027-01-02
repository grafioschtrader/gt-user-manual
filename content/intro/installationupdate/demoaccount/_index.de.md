---
title: "Demo-Konten einrichten"
date: 2026-12-26T12:00:00+01:00
draft: false
weight: 95
archetype: "default"
---
Eine öffentlich zugängliche Instanz wie [grafioschtrader.info](https://www.grafioschtrader.info/grafioschtrader) bietet Interessierten Demo-Konten an, mit denen sie GT ohne eigene Registrierung ausprobieren können. Ein Demo-Konto ist ein gewöhnliches Benutzerkonto, dessen Passwort öffentlich bekannt ist. Weil viele Besucher dasselbe Konto gleichzeitig und nacheinander benutzen, schränkt GT dieses Konto ein und setzt seine Daten jede Nacht auf einen festgelegten Stand zurück.

## Kopieren in Demo-Konten ausschalten {#disable-demo}
Ab Version 0.41.2 können Sie das Kopieren direkt in den [Globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}) ausschalten. Setzen Sie `gt.source.demo.idtenant.de` für deutschsprachige und `gt.source.demo.idtenant.en` für englischsprachige Demo-Konten auf **`0`**. Die Änderung gilt ohne Neustart. Möchten Sie nur eine Sprache ausschalten, lassen Sie die Quellmandanten-ID der anderen Sprache unverändert.

Stehen beide Werte auf `0`, plant GT die [Aufgabe 41]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB41" %}}) nicht mehr ein. Bereits vorgemerkte oder von Hand gestartete Läufe kopieren dann keine Daten. Frühere Fehler bleiben im [Stapelverarbeitungs Monitor]({{% relref "/admindata/taskdatachangemonitor" %}}) sichtbar.

{{% callout warning %}}
Das **Update auf 0.41.2** setzt beide Werte einmalig auf `0`, auch auf Demo-Servern. Wenn Sie weiterhin Demo-Konten zurücksetzen möchten, notieren Sie vor dem Update die IDs der Quellmandanten und tragen Sie diese danach wieder ein.
{{% /callout %}}

Die Anmeldung an bestehenden Demo-Konten bleibt möglich. Wenn Sie den öffentlichen Zugang beenden möchten, entfernen Sie in der [Benutzerverwaltung]({{% relref "/admindata/user" %}}) bei diesen Konten das Häkchen **Aktiv**. Lassen Sie die Adressmuster unverändert, solange Besucher die Konten mit dem öffentlichen Passwort nutzen können.

### Bis einschliesslich Version 0.41.1
Fehlende Quellmandanten können bei jedem nächtlichen Lauf einen Fehler verursachen. Um die automatischen Läufe zu stoppen, setzen Sie in `application-production.properties` die Einstellung `gt.demo.account.tenant.copy=-`. Bei Neuinstallationen mit Docker oder dem Linux-Installer ist dies seit Version 0.40.2 bereits voreingestellt.

- **Docker** – Bearbeiten Sie im Verzeichnis mit `docker-compose.yml` die Datei `config/application-production.properties`. Führen Sie danach im selben Verzeichnis `docker compose restart backend` aus.
- **Linux-Installer** – Bearbeiten Sie als Benutzer `grafioschtrader` die Datei `~/build/grafioschtrader/backend/grafioschtrader-server/src/main/resources/application-production.properties`. Führen Sie danach `~/gtupbackend.sh` aus. Das Skript baut das Backend mit den geänderten Einstellungen neu und startet es wieder.

## Konfiguration
Drei Angaben machen eine Installation zum Demo-Server. Die ersten beiden stehen in `application-production.properties`, die dritte in den [Globalen Einstellungen]({{% relref "/admindata/globalsettings" %}}).
- **g.demo.account.pattern.de und g.demo.account.pattern.en**: Diese regulären Ausdrücke bestimmen anhand der E-Mail-Adresse, welche Benutzer deutsch- bzw. englischsprachige Demo-Konten sind. Ein Muster muss die ganze Adresse treffen, und ein Punkt in der Domain wird als `[.]` geschrieben. Auf grafioschtrader.info gilt beispielsweise `gt[1-4]@grafioschtrader[.]info` für die deutschsprachigen und `gt[5-6]@grafioschtrader[.]info` für die englischsprachigen Konten. Eine Adresse darf nur auf eines der beiden Muster passen.
- **gt.demo.account.tenant.copy**: Dieser Cron-Ausdruck legt fest, wann die nächtliche Wiederherstellung startet. Die Zeit ist in UTC angegeben, beispielsweise `0 10 05 * * ?` für 05:10 UTC. Der Wert `-` schaltet die Wiederherstellung aus.
- **gt.source.demo.idtenant.de und gt.source.demo.idtenant.en**: Dies sind die IDs der beiden Quellmandanten, deren Daten in die Demo-Konten der jeweiligen Sprache kopiert werden. Bei `0` oder fehlender Angabe überspringt GT diese Sprache ohne Fehler. Eine ungültige positive ID führt zu einer Fehlermeldung.

## Einrichtung Schritt für Schritt
1. Registrieren Sie für jede Sprache einen gewöhnlichen Benutzer, dessen Adresse auf **kein** Demo-Muster passt, und erfassen Sie in seinem Klienten die Portfolios, Konten, Watchlists und Transaktionen, welche die Besucher sehen sollen. Dieser Klient ist der Quellmandant. Sein Passwort bleibt geheim, damit niemand die Vorlage selbst verändert.
2. Registrieren Sie die Demo-Konten mit Adressen, die auf das Muster der gewünschten Sprache passen. Da die Registrierung mit einem Bestätigungslink per E-Mail abgeschlossen wird, müssen Sie diese Postfächer empfangen können.
3. Tragen Sie die beiden Muster und den Cron-Ausdruck in `application-production.properties` ein und starten Sie das Backend neu.
4. Hinterlegen Sie in den Globalen Einstellungen unter `gt.source.demo.idtenant.de` und `gt.source.demo.idtenant.en` die IDs der beiden Quellmandanten.
5. Wer nicht bis zur nächsten Nacht warten möchte, erstellt im [Stapelverarbeitungs Monitor]({{% relref "/admindata/taskdatachangemonitor" %}}) die Hintergrundaufgabe [41 - Kopieren des Quellmandanten in die Demo-Konten]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB41" %}}) von Hand. Endet sie als fehlgeschlagen, nennt ihre Fehlermeldung die betroffenen Konten.

Ein Quellmandant ist nur geeignet, wenn genau ein Benutzer Schreibrecht auf ihn hat und dieser Benutzer selbst kein Demo-Konto ist. Ist eine Quelle ungeeignet, überspringt GT die Demo-Konten dieser Sprache, ohne etwas zu löschen.

## Was Besucher tun können und was nicht
In einem Demo-Konto lässt sich GT fast vollständig ausprobieren: Besucher können Portfolios, Konten, Watchlists und Transaktionen erfassen, ändern und löschen, Berichte und Diagramme ansehen und auch die Sprache des Kontos wechseln. Sie dürfen dabei bewusst alles verändern, denn die Wiederherstellung stellt den Ausgangszustand in der folgenden Nacht wieder her.
Abgewiesen wird dagegen alles, was das Konto für die nächsten Besucher unbrauchbar machen oder über den Besuch hinaus etwas zurücklassen würde:
- Das Passwort lässt sich weder ändern noch über **Passwort vergessen** zurücksetzen, und Passkeys oder eine Authenticator-App können nicht hinzugefügt werden.
- Der Spitzname ist schreibgeschützt, weil er eindeutig und für andere Benutzer sichtbar ist.
- Das Benutzerkonto und seine Daten lassen sich nicht löschen.
- Ein Demo-Konto kann keinen weiteren Klienten erstellen, keinen Lesezugriff teilen und keine Freigabe eines anderen Benutzers erhalten.
- Zugriffstoken und Autorisierungen für KI-Assistenten können weder erstellt noch erteilt werden. Ein Token oder eine Autorisierung, die vor der Einstufung als Demo-Konto entstanden ist, gewährt keinen Zugriff mehr.
- Geräte für Push-Benachrichtigungen lassen sich nicht registrieren.

Die betreffenden Menüpunkte werden einem Demo-Konto gar nicht angeboten. Versucht jemand eine dieser Funktionen auf anderem Weg, antwortet GT mit der Meldung «Diese Funktion kann mit einem Demo-Account nicht durchgeführt werden!». Wie sich das aus Sicht des Besuchers zeigt, beschreibt [Demo-Konten]({{% relref "/intro/settings#demokonto" %}}) in den persönlichen Einstellungen.
Verletzungen der Sicherheits- und Nutzungsgrenzen werden auch bei einem Demo-Konto protokolliert, sperren es aber nie dauerhaft. Sonst könnte ein einzelner Besucher das Konto für alle anderen blockieren. Die kurzfristige Drosselung zu vieler Anfragen bleibt bestehen; ein gedrosseltes Demo-Konto ist nach kurzer Zeit ohne Eingriff des Administrators wieder nutzbar. Verschärft der Administrator die Passwortregel, verlangt GT von einem Demo-Konto kein neues Passwort.

## Nächtliche Wiederherstellung
Zum eingestellten Zeitpunkt setzt die Hintergrundaufgabe 41 jedes Demo-Konto auf eine Kopie seines Quellmandanten zurück. Jedes Konto wird für sich behandelt; scheitert eines, bleiben die übrigen davon unberührt.
```mermaid
flowchart TD
    S([Zeitpunkt gemäss gt.demo.account.tenant.copy]) --> Q{Quellmandant<br/>der Sprache geeignet?}
    Q -- nein --> X[Demo-Konten dieser Sprache<br/>bleiben unverändert]
    Q -- ja --> Z{Demo-Konto geeignet?}
    Z -- nein --> Y[Konto wird übersprungen]
    Z -- ja --> E[Freigaben, Leserzugänge und vom<br/>Demo-Konto erstellte Klienten entfernen]
    E --> L[Daten des Demo-Klienten löschen]
    L --> K[Daten des Quellmandanten kopieren]
    K --> B[Bestände neu berechnen]
```
Ein Demo-Konto wird nur zurückgesetzt, wenn seine Adresse genau ein Muster trifft, es weder ein Leserzugang noch ein Administrator ist und als einziger Benutzer Schreibrecht auf seinen eigenen Klienten hat. So wird nie ein fremder Klient geleert, auch wenn eine Adresse zufällig auf ein Muster passt.
Kopiert werden Portfolios, Konten, Daueraufträge, Watchlists, Transaktionen samt Wertpapierüberträgen und angewendeten Kapitalmassnahmen, Korrelationen und Zusatzfelder. Name, Währung und weitere Angaben des Klienten sowie die Sprache des Kontos übernimmt das Demo-Konto von der Quelle, und die Zähler der Sicherheits- und Limitverletzungen stehen danach auf null. Nicht kopiert werden der regelbasierte Handel, Simulationsumgebungen, Importe, private Wertpapiere und das Dashboard, das wieder die Standardanordnung zeigt. Was ein Besucher tagsüber erfasst oder geändert hat, ist danach verschwunden. Anschliessend berechnet GT die Bestände des Demo-Klienten neu.
Läuft in einer Simulationsumgebung eines Demo-Kontos gerade eine historische Wiederholung, wird nur dieses Konto um 15 Minuten verschoben und danach erneut versucht, höchstens acht Mal. Weitere Einzelheiten beschreibt die Hintergrundaufgabe [41 - Kopieren des Quellmandanten in die Demo-Konten]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB41" %}}).
