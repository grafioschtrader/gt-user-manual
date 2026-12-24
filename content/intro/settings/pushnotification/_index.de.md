---
title: "Push-Benachrichtigungen"
date: 2026-12-07T12:00:00+01:00
draft: false
weight: 30
archetype: "default"
---
Ein ausgelöster Alarm und auf Wunsch weitere Nachrichten erreichen Ihr Telefon oder Tablet als Mitteilung des Betriebssystems, auch auf dem Sperrbildschirm und in der Mitteilungszentrale. Dafür verwendet GT den Standard Web Push, den die Browser von Apple, Google, Mozilla und Microsoft unterstützen. Es braucht keine App aus einem App Store und kein Konto bei Apple oder Google. Empfänger ist die Telefonanwendung von GT, die Sie im Browser des Geräts unter der Adresse der Instanz mit dem Zusatz `/grafioschtrader/m/` öffnen.
Jede GT-Instanz sendet direkt an den Push-Dienst des Browserherstellers, der die Mitteilung an das Gerät weiterreicht. Der Inhalt ist zwischen GT und Ihrem Gerät verschlüsselt; der Push-Dienst kann ihn nicht lesen.
{{< mermaid >}}
graph LR
    A[Alarm oder Nachricht in GT] --> B[GT-Server]
    B -->|verschlüsselt| C[Push-Dienst von Apple, Google, Mozilla oder Microsoft]
    C --> D[Telefon oder Tablet]
    D -->|Tippen| E[Telefonanwendung von GT]
{{< /mermaid >}}

## Voraussetzungen der Instanz
Push-Benachrichtigungen stehen nur zur Verfügung, wenn der Administrator die Instanz entsprechend eingerichtet hat. Fehlt eine Voraussetzung, nennt die Seite **Benachrichtigungen** der Telefonanwendung den Grund.
- Der globale Parameter `g.webpush.use` steht auf 1, was der Standard ist. Mit 0 schaltet der Administrator alle Push-Benachrichtigungen aus; die registrierten Geräte bleiben dabei erhalten.
- Unter `g.public.base.url` ist eine öffentliche Adresse mit HTTPS und einem Hostnamen eingetragen. Eine Adresse mit `localhost`, mit einer IP-Adresse oder mit `http` genügt nicht, weil Apple einen solchen Absender ablehnt.
- Die Instanz hat ein gültiges TLS-Zertifikat. iPhone und iPad akzeptieren für eine installierte Web-Anwendung kein selbst signiertes Zertifikat.
- Der Server darf über HTTPS (Port 443) die Push-Dienste von Apple, Google, Mozilla und Microsoft erreichen.

Meldet die Seite, dass der Schlüssel für Push-Benachrichtigungen nicht gelesen werden kann, stimmt das Verschlüsselungspasswort der Instanz nicht mit jenem überein, mit dem der Schlüssel erstellt wurde. Push pausiert dann, ohne dass Geräte oder Schlüssel verloren gehen; mit dem richtigen Passwort funktioniert alles wieder wie zuvor.

## Unterstützte Geräte
| Gerät | Browser | Installation auf dem Home-Bildschirm |
|---|---|---|
| iPhone | Safari | erforderlich, ab iOS 16.4 |
| iPad | Safari | erforderlich, ab iPadOS 16.4 |
| Android | Chrome, Edge, Samsung Internet, Opera | nicht nötig |
| Android | Firefox | nicht nötig |

Auf iPhone und iPad funktionieren Benachrichtigungen nur in der installierten Anwendung. Öffnen Sie die Telefonanwendung in Safari, tippen Sie auf **Teilen** und dann auf **Zum Home-Bildschirm**. Öffnen Sie GT danach immer über das neue Symbol. In einer gewöhnlichen Registerkarte von Safari bietet die Seite stattdessen diese Anleitung an. Auf einem Android-Gerät genügt der Browser; die Installation auf dem Home-Bildschirm ist möglich, aber nicht nötig. Der Desktop-Browser empfängt keine Push-Benachrichtigungen von GT.

## Benachrichtigungen aktivieren
Tippen Sie im Dashboard der Telefonanwendung auf die Glocke in der Kopfzeile. Die Seite **Benachrichtigungen** zeigt, was auf diesem Gerät möglich ist. Mit **Benachrichtigungen aktivieren** fragt der Browser, ob GT Mitteilungen senden darf. Erlauben Sie es, ist das Gerät registriert und erscheint unter **Ihre Geräte**. GT schlägt als Gerätename die Art des Geräts und den Browser vor, etwa «iPhone · Safari» oder «Android · Chrome»; den Namen können Sie danach ändern. Standardmässig sind pro Benutzer höchstens zehn Geräte möglich.
Die Seite zeigt je nach Lage einen der folgenden Zustände:
- **Benachrichtigungen werden vorbereitet …** erscheint kurz, bis der Browser bereit ist.
- **Dieser Browser unterstützt keine Benachrichtigungen.** Verwenden Sie einen der oben genannten Browser.
- **Benachrichtigungen sind blockiert.** Sie haben die Frage des Browsers früher abgelehnt. Auf iPhone und iPad erlauben Sie die Mitteilungen wieder unter Einstellungen → Mitteilungen → GT, auf Android in den Website-Einstellungen des Browsers für die Adresse der Instanz.
- **Registrierung abschliessen** erscheint, wenn der Browser die Mitteilungen erlaubt hat, die Registrierung beim Server aber fehlgeschlagen ist. Die Schaltfläche wiederholt nur den letzten Schritt.
- **Benachrichtigungen sind auf diesem Gerät aktiv.** Darunter ändern Sie den Gerätenamen, wählen den Umfang des Textes, senden eine Testbenachrichtigung oder deaktivieren die Benachrichtigungen.

Einem [Demo-Konto]({{% relref "/intro/settings#demokonto" %}}) bietet die Seite keine Aktivierung an, weil viele Besucher dasselbe Konto verwenden.

## Kurzer oder vollständiger Text
Ein neu aktiviertes Gerät zeigt nur einen kurzen Text, der nennt, dass es einen neuen Alarm gibt und zu welcher Strategie, beispielsweise «Neuer Alarm: Momentum-Strategie». Wer Ihr gesperrtes Telefon sieht, erfährt so weder das Instrument noch Kurse. Mit dem Schalter **Den vollständigen Text auf diesem Gerät zeigen** erhält dieses Gerät die ganze Meldung, etwa «Preisalarm ausgelöst: Nestlé – obere Grenze 95.00 überschritten, letzter Kurs 95.40». Die Wahl gilt pro Gerät. Bei einer Nachricht des Nachrichtensystems lautet der kurze Text nur «Neue Nachricht», weil Nachrichten private Inhalte enthalten können.
Der Push-Dienst sieht nie den Inhalt, wohl aber das Gerät, die Grösse, den Zeitpunkt, die Gültigkeitsdauer und die Dringlichkeit einer Mitteilung.

## Testbenachrichtigung
Mit **Testbenachrichtigung senden** prüfen Sie, ob Mitteilungen dieses Gerät erreichen. Die Antwort sagt nur, ob der Push-Dienst die Mitteilung angenommen hat, und nicht, ob das Gerät sie angezeigt hat. Schliessen Sie deshalb die Anwendung nach dem Test und prüfen Sie den Sperrbildschirm. Pro Benutzer sind fünf Testbenachrichtigungen innert zehn Minuten möglich.

## Tippen auf eine Benachrichtigung
Ein Tippen öffnet das Dashboard der Telefonanwendung mit dem Widget der Algo-Überwachung. Ist die Anwendung bereits offen, wechselt sie dorthin. Ohne gültige Sitzung melden Sie sich zuerst an und gelangen danach zum Dashboard. Die Telefonanwendung zeigt immer den Mandanten, mit dem Sie angemeldet sind. Betreuen Sie als Berater einen Klienten, kann ein Alarm von dessen Portfolio stammen, während das Dashboard Ihr eigenes zeigt.

## Was GT als Push-Benachrichtigung sendet
Ein ausgelöster Alarm geht standardmässig an jedes registrierte Gerät; mit der Aktivierung eines Geräts haben Sie zugestimmt. In den Einstellungen des Nachrichtensystems können Sie das für den Nachrichtentyp **Algo-Alarm ausgelöst** in der Spalte **Push** ausschalten oder umgekehrt die Alarme nur als Push-Benachrichtigung erhalten, siehe [Einstellung Nachrichten]({{% relref "/admindata#messagesettings" %}}). Für die Ankündigungen und persönlichen Nachrichten des Administrators und für die übrigen Systemnachrichten ist Push zuerst ausgeschaltet und lässt sich in derselben Spalte einschalten. Nachrichten zwischen Benutzern und Änderungsvorschläge für gemeinsame Daten werden nie gepusht.
Eine Push-Benachrichtigung zu einem Alarm ist bis 24 Stunden nach dem Alarm gültig. Ist ein Gerät länger nicht erreichbar oder konnte GT so lange nicht senden, verfällt sie; die GT Nachricht und die E-Mail bleiben bestehen. Ein Ausfall des Push-Dienstes verzögert die GT Nachricht und die E-Mail nicht. GT versucht die Push-Benachrichtigung später erneut, aber nur für die Geräte, die sie noch nicht angenommen haben. Wie weit die Zustellung eines Alarms gekommen ist, zeigt die Spalte **Push-Benachrichtigung** in der [Alarmdiagnose]({{% relref "/algoalert/alert#alarmdiagnose" %}}).
{{% callout note %}}
Die Zustellung einer Push-Benachrichtigung ist nicht garantiert. «Vom Push-Dienst angenommen» heisst nicht, dass das Gerät die Mitteilung angezeigt hat. Massgebend bleiben die GT Nachricht, die E-Mail und, wenn Sie Alarme nur als Push-Benachrichtigung erhalten, die Liste der Benachrichtigungen in der Alarmdiagnose.
{{% /callout %}}

## Benachrichtigungen beenden und Geräte entfernen
Mit **Benachrichtigungen deaktivieren** beenden Sie die Benachrichtigungen auf dem Gerät, auf dem Sie sich befinden. Unter **Ihre Geräte** sehen Sie alle Ihre Geräte mit dem Push-Dienst, dem Namen und dem Zeitpunkt, zu dem der Push-Dienst zuletzt eine Mitteilung angenommen hat. Dort löschen Sie auch ein anderes Gerät, etwa ein verlorenes Telefon. Ohne Telefon zur Hand entfernen Sie ein Gerät im Browser über das Menü **Einstellungen**, siehe [Geräte für Push-Benachrichtigungen]({{% relref "/intro/settings#pushdevices" %}}). Ein entferntes Gerät bleibt entfernt, bis Sie es auf diesem Gerät selbst wieder aktivieren. Mitteilungen, die der Push-Dienst bereits angenommen hat, können trotzdem noch eintreffen.
Abmelden und Schliessen der Anwendung beenden die Benachrichtigungen nicht; sie treffen weiterhin ein. Meldet sich in demselben Browser ein anderer Benutzer an, endet Ihre Registrierung auf diesem Gerät, und der andere Benutzer erhält erst Mitteilungen, wenn er selbst **Benachrichtigungen aktivieren** wählt. Stellt GT nach einer Anmeldung fest, dass dieses Gerät nicht mehr registriert ist, erscheint im Dashboard der Hinweis **Benachrichtigungen sind auf diesem Gerät nicht aktiv.**
Ein Reset des Passworts per E-Mail entfernt alle Ihre Geräte, denn er ist der Weg für jemanden, der die Kontrolle über sein Konto verloren hat. Eine gewöhnliche Änderung des Passworts, ein neuer Passkey oder eine Änderung der Authenticator-App behalten die Geräte; die Sicherheitsmitteilung per E-Mail nennt dann aber die Namen Ihrer registrierten Geräte, damit Ihnen ein fremdes Gerät auffällt. Auf iPhone und iPad entfernt das Löschen des Symbols vom Home-Bildschirm die Registrierung; GT löscht das Gerät beim nächsten Sendeversuch selbst.

## Hinweise zu den Plattformen
- **iPhone und iPad**: Die Mitteilungen von GT stellen Sie unter Einstellungen → Mitteilungen → GT ein. Fokus-Modi und die Einstellung «Vorschauen zeigen» gelten auch für GT.
- **Android**: Die Energiesparfunktionen mancher Hersteller verzögern Mitteilungen; eine Ausnahme für den Browser hilft. Geräte ohne Google-Play-Dienste empfangen Push-Benachrichtigungen nur in Firefox. Nach «Beenden erzwingen» des Browsers treffen keine Mitteilungen ein, bis der Browser wieder gestartet wird.
