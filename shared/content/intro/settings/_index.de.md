---
title: "Einstellungen"
date: 2026-12-07T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---
Die Einstellungen sind unter Menüpunkt **Einstellungen** in der **Menüleiste** verfügbar.

## Passwort ändern
Damit können Sie Ihr bestehendes Passwort ändern. Geben Sie zuerst unter **Bisheriges Passwort** Ihr aktuelles Passwort ein und danach das **Neue Passwort** ein zweites Mal unter **Neues Passwort bestätigen**. Stimmen die beiden Eingaben nicht überein, lässt sich der Dialog nicht speichern. Welche Anforderungen ein Passwort erfüllen muss, legt der Administrator der Instanz fest; die Meldung unter dem Eingabefeld nennt die geltende Regel. Standardmässig besteht ein Passwort aus mindestens acht Zeichen mit mindestens einem Buchstaben und einer Zahl. Ist das bisherige Passwort falsch, wird die Änderung abgewiesen.
Nach einer erfolgreichen Änderung bleiben Sie in der aktuellen Sitzung angemeldet, auch bei einem gewechselten Klienten. Alle anderen Browsersitzungen enden beim nächsten Aufruf. Sie erhalten eine Sicherheitsmitteilung per E-Mail; ein ausstehender Reset-Code wird ungültig. Persönliche Zugriffstokens und Autorisierungen von KI-Assistenten bleiben bestehen und können bei Bedarf im Dialog **KI-Assistenten (MCP)** widerrufen werden. Einem [Demo-Konto](#demokonto) wird dieser Menüpunkt nicht angeboten. Haben Sie das bisherige Passwort vergessen, verwenden Sie **Passwort vergessen** auf der Anmeldeseite.
{{% callout note %}}
Verschärft der Administrator die Passwortregel, kann Ihr bestehendes Passwort diese nicht mehr erfüllen. In diesem Fall öffnet sich der Dialog **Passwort ändern** gleich nach der Anmeldung von selbst und lässt sich erst schliessen, wenn Sie ein neues, gültiges Passwort gesetzt haben.
{{% /callout %}}

## Anmeldesicherheit
Im Dialog **Anmeldesicherheit** verwalten Sie zwei Anmeldemethoden, die Ihr Passwort ergänzen: **Passkeys** und eine **Authenticator-App (TOTP)**. Das Passwort bleibt in jedem Fall bestehen; ein Konto ohne Passwort gibt es nicht. Wie die Anmeldung mit diesen Methoden abläuft, beschreibt [Registrieren und Anmelden]({{% relref "/intro/register#authentifizierung" %}}).
Jede Änderung in diesem Dialog, ausser dem Umbenennen eines Passkeys, beendet alle anderen Browsersitzungen beim nächsten Aufruf. In der aktuellen Sitzung bleiben Sie angemeldet. Zudem erhalten Sie eine Sicherheitsmitteilung per E-Mail, die das Ereignis und den Zeitpunkt nennt, aber nie einen Code oder ein Geheimnis. Falsche Passwörter und Codes, die Sie in diesem Dialog eingeben, zählen zur selben Sperre wie falsche Codes bei der Anmeldung: Nach fünf Fehlern innert 15 Minuten nimmt {{< app short >}} für Ihr Konto 15 Minuten lang keine weitere Bestätigung an. Einem [Demo-Konto](#demokonto) wird dieser Menüpunkt nicht angeboten.

### Passkeys
Ein Passkey meldet Sie ohne Passwort und ohne zweiten Faktor an: Ihr Gerät bestätigt Sie per Fingerabdruck, Gesicht oder PIN. Ein Passkey ist an die Adresse der Instanz gebunden. Eine nachgeahmte Anmeldeseite unter einer anderen Adresse kann ihn deshalb nicht abfragen, was ihn sicherer macht als ein Passwort. Die Tabelle zeigt für jeden Passkey die **Bezeichnung**, das Datum **Erstellt**, den Zeitpunkt **Zuletzt verwendet** und ob er **Synchronisiert** ist. Ein synchronisierter Passkey lag bei der Registrierung in einem Passwortmanager, der ihn auf Ihre weiteren Geräte überträgt; ein nicht synchronisierter Passkey existiert nur auf dem Gerät, auf dem Sie ihn erstellt haben.
Mit **Passkey hinzufügen** bestätigen Sie zuerst mit Ihrem Passwort. Solange eine Authenticator-App aktiviert ist, geben Sie zusätzlich einen ihrer Codes oder einen Wiederherstellungscode ein. Unter **Bezeichnung** benennen Sie den Passkey mit höchstens 40 Zeichen, beispielsweise nach dem Gerät. Danach fragt Ihr Browser nach dem Gerät, auf dem der Passkey entstehen soll. Brechen Sie diesen Dialog des Browsers ab, bleibt das Formular ohne Fehlermeldung offen; für einen neuen Versuch geben Sie das Passwort und gegebenenfalls einen neuen Code erneut ein, denn die erste Bestätigung ist verbraucht. Standardmässig sind pro Benutzer höchstens zehn Passkeys möglich.
Über **Bearbeiten** ändern Sie die Bezeichnung, über **Löschen** entfernen Sie einen Passkey. Beides verlangt keine Bestätigung mit dem Passwort, denn es entfernt höchstens einen Zugang. Löschen Sie einen Passkey auch in Ihrem Passwortmanager oder auf Ihrem Gerät, sonst bietet der Browser ihn weiterhin an, obwohl {{< app short >}} ihn nicht mehr annimmt.
Erscheint statt der Tabelle ein Hinweis, sind Passkeys auf dieser Seite nicht verfügbar. Passkeys setzen voraus, dass der Administrator die öffentliche Adresse der Instanz mit einem Hostnamen und HTTPS eingerichtet hat und dass Sie {{< app short >}} unter dieser Adresse geöffnet haben. Über eine IP-Adresse funktionieren Passkeys nicht. Ändert sich der Hostname der Instanz, werden alle registrierten Passkeys unbrauchbar; das Passwort bleibt gültig, und Sie können unter der neuen Adresse neue Passkeys registrieren. In der Telefonanwendung können Sie sich mit einem Passkey anmelden; registrieren und verwalten lassen sich Passkeys nur im Browser in diesem Dialog.
{{% callout note %}}
Ein Passkey schützt nur die Anmeldungen, die mit ihm erfolgen. Mit E-Mail und Passwort kann man sich weiterhin anmelden. Gegen ein gestohlenes Passwort schützt Ihr Konto erst eine zusätzlich aktivierte Authenticator-App.
{{% /callout %}}

### Authenticator-App (TOTP)
Eine Authenticator-App auf Ihrem Telefon erzeugt alle 30 Sekunden einen neuen sechsstelligen Code. Ist sie aktiviert, verlangt {{< app short >}} bei der Anmeldung mit Passwort zusätzlich diesen Code. Geeignet ist jede App, die zeitbasierte Einmalcodes nach dem Standard TOTP unterstützt. Der Dialog zeigt, ob die App **Aktiviert** oder **Nicht aktiviert** ist, und bei einer aktivierten App die Anzahl **Verbleibende Wiederherstellungscodes**.
Die Einrichtung erfolgt in vier Schritten:
1. Wählen Sie **Authenticator-App einrichten** und bestätigen Sie mit Ihrem Passwort. Ist bereits eine App aktiviert, geben Sie zusätzlich einen ihrer Codes oder einen Wiederherstellungscode ein.
2. Scannen Sie den angezeigten QR-Code mit der App oder geben Sie das **Geheimnis** von Hand ein. Die App führt den Eintrag unter dem Namen der Anwendung und Ihrer E-Mail-Adresse.
3. Tragen Sie innert 10 Minuten den aktuellen **Code der Authenticator-App** ein und wählen Sie **Aktivieren**. Nach 10 Minuten verfällt die Einrichtung, und Sie beginnen erneut.
4. {{< app short >}} zeigt nun zehn Wiederherstellungscodes. Diese werden nur dieses eine Mal angezeigt. Übernehmen Sie sie mit **Codes kopieren** und bewahren Sie sie sicher und getrennt vom Telefon auf.

Jeder Wiederherstellungscode ersetzt einmal einen Code der App, falls Sie das Telefon nicht zur Hand haben. Wird einer verwendet, erhalten Sie eine Sicherheitsmitteilung mit der Anzahl der verbleibenden Codes. Auch ein Code der App lässt sich nur einmal verwenden.
Eine bereits aktivierte App bleibt in Kraft, bis eine neue Einrichtung mit **Aktivieren** abgeschlossen ist. Eine abgebrochene oder verfallene Einrichtung schwächt Ihren Schutz deshalb nicht. Wechseln Sie das Telefon, richten Sie die App einfach neu ein. Wurde die Einrichtung in einem zweiten Fenster erneut gestartet, gilt nur der neueste QR-Code.
Mit **Neue Wiederherstellungscodes** ersetzen Sie alle bisherigen Wiederherstellungscodes, etwa wenn nur noch wenige übrig sind. Dafür ist ein aktueller Code der App nötig; ein Wiederherstellungscode wird hier nicht angenommen. Die neuen Codes werden wiederum nur einmal angezeigt.
Mit **Authenticator-App deaktivieren** schalten Sie den zweiten Faktor aus. Dafür sind Ihr Passwort und ein Code der App oder ein Wiederherstellungscode nötig. Die Wiederherstellungscodes werden dabei ebenfalls gelöscht.
{{% callout warning %}}
Bewahren Sie die Wiederherstellungscodes sorgfältig auf. Ein Reset des Passworts per E-Mail entfernt die Authenticator-App nicht. Ohne App und ohne Wiederherstellungscodes können Sie sich zwar mit einem Passkey anmelden, sofern Sie einen besitzen, die App aber nicht selbst deaktivieren. Den zweiten Faktor entfernt dann nur noch ein Administrator, siehe [Benutzer Einstellungen]({{% relref "/admindata/user#zweiten-faktor-entfernen" %}}).
{{% /callout %}}

## Geräte für Push-Benachrichtigungen {#pushdevices}
Der Dialog **Geräte für Push-Benachrichtigungen** listet die Telefone und Tablets, die Ihre Push-Benachrichtigungen empfangen. Ein Gerät fügen Sie auf dem Gerät selbst hinzu, in der mobilen Anwendung unter der Glocke des Dashboards{{% product gt %}}; das Vorgehen beschreibt {{% optref "/intro/settings/pushnotification" "Push-Benachrichtigungen" %}}{{% /product %}}. Hier verwalten Sie Ihre Geräte, auch wenn Sie eines nicht zur Hand haben, etwa nach dem Verlust eines Telefons.
Die Tabelle zeigt **Gerätename**, **Push-Dienst**, **Vollständiger Text**, **Erstellt**, **Zuletzt bestätigt**, **Zuletzt vom Push-Dienst angenommen** und **Fehlgeschlagene Versuche**. **Push-Dienst** nennt den Anbieter, über den das Gerät erreicht wird: Apple, Google, Mozilla oder Microsoft. **Zuletzt bestätigt** ist die letzte Anmeldung auf dem Gerät, welche die Registrierung bestätigt hat. **Fehlgeschlagene Versuche** zählt die gescheiterten Sendeversuche seit dem letzten Erfolg; ein Gerät, das der Push-Dienst nicht mehr kennt, entfernt {{< app short >}} selbst. Mit **Bearbeiten** ändern Sie im Dialog **Gerät für Push-Benachrichtigungen** den **Gerätenamen** und wählen mit **Vollständiger Text**, ob die Benachrichtigungen auf diesem Gerät den ganzen Inhalt zeigen. Ohne diese Wahl erscheint nur ein kurzer Hinweis, der auf einem gesperrten Bildschirm nichts Vertrauliches verrät. **Löschen** entfernt ein Gerät. Es erhält danach keine Benachrichtigungen mehr, bis Sie es auf dem Gerät selbst wieder aktivieren; Mitteilungen, die bereits unterwegs sind, können noch eintreffen.
Ihre Geräte bleiben bei einer Änderung des Passworts, der Passkeys oder der Authenticator-App bestehen; die Sicherheitsmitteilung per E-Mail nennt dann ihre Namen, damit Ihnen ein fremdes Gerät auffällt. Ein Reset des Passworts per E-Mail entfernt dagegen alle Geräte. Einem [Demo-Konto](#demokonto) wird dieser Menüpunkt nicht angeboten.

## Spitzname und Land/Sprache ändern
In diesem Dialog passen Sie drei persönliche Eigenschaften an. Der **Spitzname** ist zwischen 2 und 30 Zeichen lang und muss auf der Instanz eindeutig sein; ist er bereits vergeben, wird die Änderung abgewiesen. Unter **Sprache und Land** wählen Sie die Sprache der Benutzeroberfläche und zugleich die landesübliche Darstellung von Zahlen und Datumsangaben. Mit **Entitätsbesitzung sichtbar** werden in geteilten Daten, {{% product gt %}}etwa bei Instrumenten oder Börsen,{{% /product %}} jene Einträge hervorgehoben, die Sie selbst erfasst haben; in Tabellen erscheinen diese beispielsweise in Fettschrift.
Nach dem Speichern werden Sie abgemeldet. Die Änderungen gelten ab der nächsten Anmeldung. Bei einem [Demo-Konto](#demokonto) ist der Spitzname schreibgeschützt, die übrigen Angaben lassen sich ändern.

## Erscheinungsbild
Unter **Erscheinungsbild** wählen Sie, ob {{< app >}} hell oder dunkel dargestellt wird. Mit **Hell** und **Dunkel** legen Sie die Darstellung fest. Mit **System** übernimmt {{< app >}} die Einstellung Ihres Betriebssystems und wechselt sofort mit, wenn das Betriebssystem beispielsweise am Abend in den dunklen Modus schaltet. Ohne eigene Wahl gilt **System**. Im Menü ist die gewählte Einstellung mit einem Häkchen markiert und nicht die gerade sichtbare Darstellung: Bei einem dunklen Betriebssystem bleibt also **System** markiert.
Die Wahl wird im Browser gespeichert und nicht im Benutzerkonto. Sie gilt deshalb bereits auf der Anmeldeseite und in allen geöffneten Registerkarten mit {{< app >}}. Auf einem anderen Gerät oder in einem anderen Browser gilt wieder **System**. Geöffnete Diagramme übernehmen die neuen Farben sofort, ohne dass Zoom, ausgeblendete Kurven oder Zeichnungen verloren gehen. PDF-Berichte und als PDF exportierte Diagramme bleiben unabhängig vom Erscheinungsbild hell, da sie für weisses Papier gedacht sind. Die Telefonanwendung folgt immer der Einstellung des Geräts.

{{% product gt %}}
## Sprachmodell-Schlüssel
Unter **Sprachmodell-Schlüssel** verwalten Sie die Anbieter für KI-gestützte Vorschläge Ihrer Zusatzfelder. Die Schlüssel gehören zu Ihrem Heimatmandanten. Anfragen mit diesen Schlüsseln werden bei Ihrem Anbieter abgerechnet. Der Administrator bestimmt, welche Anbieter zur Auswahl stehen; Ollama nutzt die Hardware der Instanz und muss ausdrücklich freigegeben werden.
Wählen Sie **Anbieter hinzufügen**, einen Anbieter und optional ein Modell. Ohne Modellangabe gilt das in der Tabelle angezeigte Standardmodell. Eine kleinere Zahl bei **Reihenfolge Auswertung** wird zuerst versucht. Pro Anbieter ist ein Eintrag möglich, standardmässig höchstens vier insgesamt. Über **Aktiv** können Sie einen Anbieter ausschalten, ohne seinen Schlüssel zu löschen. Mit **Tägliches Abfragelimit** begrenzen Sie die Anfragen pro UTC-Tag über diesen Schlüssel und damit Ihre Kosten; leer heisst kein Limit. Ist das Limit erreicht, versucht {{< app short >}} den nächsten Anbieter der Reihenfolge, und erst wenn alle Schlüssel ihr Limit erreicht haben, hält ein Lauf an. Die Spalte **Anfragen heute** zeigt den Verbrauch des laufenden Tages, fehlgeschlagene Versuche eingeschlossen. Unabhängig davon begrenzt die Instanz die Anfragen jedes Benutzers pro Tag, um ihre Rechenzeit zu schützen.
Der Schlüssel wird verschlüsselt gespeichert. Die Tabelle zeigt unter **Schlüsselende** nur seine letzten vier Zeichen. Beim Bearbeiten zeigt das Schlüsselfeld das gespeicherte Schlüsselende als Platzhalter, denn der Schlüssel selbst wird nie an den Browser zurückgegeben; ein leer gelassenes Schlüsselfeld bleibt unverändert. Mit **Schlüssel testen** prüfen Sie ausschliesslich den gewählten Eintrag, auch wenn er inaktiv ist. Der Test zählt zum Abfragelimit des Schlüssels und zum persönlichen Tageslimit der Instanz und zeigt Fehler des Anbieters, etwa einen ungültigen Schlüssel, fehlendes Guthaben oder ein nicht verfügbares Modell.
In einer Simulationsumgebung oder einem verwalteten Mandanten ist dieser Menüpunkt ausgeblendet und die Schlüsselverwaltung gesperrt. KI-Anfragen verwenden auch dort die Schlüssel Ihres Heimatmandanten. Schlüssel werden weder exportiert noch bei einem Mandantentransfer übertragen; richten Sie sie in einer neuen Instanz erneut ein. Beim Löschen des Kontos werden die Schlüssel des Heimatmandanten entfernt.
{{% /product %}}

## KI-Assistenten (MCP)
Über diesen Menüpunkt erlauben Sie einem KI-Assistenten wie Claude Code oder ChatGPT, Ihre {{% product gt %}}Portfolios{{% /product %}}{{% product gl %}}Daten{{% /product %}} zu lesen. Er erscheint nur, wenn der Administrator den MCP-Server geöffnet hat. Die Beschreibung finden Sie unter [KI-Assistenten (MCP)]({{% relref "/intro/settings/aiassistant" %}}).
## Persönliche Daten exportieren
Sie können ihre Daten jederzeit exportieren und diese dann für den Import in ein neues MariaDB-Schema von {{< app >}} verwenden. Mit diesem Vorgehen können Sie sich von einer geteilten {{< app short >}}-Instanz verabschieden, um eine **neue persönliche Instanz von {{< app short >}} zu starten**, oder die neu erstellte Datenbank mit entsprechenden Werkzeugen selbst bearbeiten bzw. auswerten.

Der Export ist als Umzugshilfe gedacht und wird bewusst klein gehalten: Er enthält alles, was sich nicht wieder beschaffen lässt, und überlässt alles Reproduzierbare den Datenanbietern, welche es nach dem ersten Start der neuen Instanz erneut liefern.

{{% product gt %}}
### Inhalt der Exportdatei
Der Export wird als Datei **`gtPersonalData.zip`** heruntergeladen und enthält drei Dateien.
- Die Datei **`gt_ddl.sql`** erstellt das leere Datenbankschema.
- Die Datei **`gt_data.sql`** enthält Ihre eigentlichen Daten.
- Die Datei **`broken_history_connectors.txt`** listet jene noch aktiven Instrumente auf, deren Konnektor für historische Kurse nicht mehr funktioniert. Diese Datei ist immer vorhanden; sind keine solchen Instrumente betroffen, wird dies darin entsprechend vermerkt.

### Was exportiert wird
Nebst Ihren **persönlichen Daten** werden die meisten **geteilten Daten** unabhängig vom Besitz exportiert. Immer enthalten sind Ihre Struktur (Portfolios, Konten, Transaktionen, Watchlists, Daueraufträge, Korrelationen und Transaktions-Importe), die von Ihnen verwendeten Instrumente samt Ihren **privaten Wertpapieren**, die benötigten Währungspaare sowie die **Dividenden und Splits**. Zur Struktur gehört auch der {{% optref "/algoalert/algo" "Regelbasierte Handel" %}} mit seiner Hierarchie, den Strategien und ihren Einstellungen, den Rebalancing-Empfehlungen und dem Stand laufender Strategien. Die darin verwendeten Instrumente werden gleich behandelt wie jene einer Watchlist und samt Dividenden, Splits und abgeleiteten Instrumenten exportiert. Ebenso exportiert werden geteilte Referenzdaten wie Börsen und Handelskalender, Anlageklassen, Steuertabellen, die Definitionen der Datenanbieter und die globalen Einstellungen.

Die **historischen Kursdaten** werden nur dann exportiert, wenn sie sich nicht wieder beschaffen lassen: für nicht mehr aktive Instrumente, für Währungspaare, für Instrumente des risikofreien Zinssatzes, für das bewahrte Altdaten-Archiv sowie neu auch für noch aktive Instrumente, deren Konnektor keine Kurse mehr liefert. Letztere finden Sie in der Datei `broken_history_connectors.txt`.

Nach dem Import **erneut beschafft** werden die historischen Kurse der noch aktiven Instrumente; diese werden einige Minuten nach dem ersten Start des Back-Ends durch die Konnektoren geladen. Die aktuellen Tages- bzw. Intraday-Kurse werden ohnehin laufend live abgerufen, und Ihre Bestände werden beim Import aus den Transaktionen neu berechnet. Nicht exportiert werden Nachrichten, die Alarmmeldungen der Strategien sowie die interne Aufgabenliste. Ebenfalls nicht exportiert werden die {{% optref "/algoalert/historicalrun/environment" "Simulationsumgebungen" %}} samt den Ergebnissen und dem Ereignisprotokoll ihrer historischen Wiederholungen. Diese erzeugt {{< app >}} selbst; in der neuen Instanz erhalten Sie sie durch eine erneute Simulation wieder.

Die folgende Tabelle fasst zusammen, was im Export enthalten ist.

| Daten | Im Export enthalten? |
|-------|----------------------|
| Persönliche Struktur, Transaktionen, Watchlists | Ja |
| Eigene und private Instrumente, Währungspaare | Ja |
| Dividenden und Splits | Ja |
| Regelbasierter Handel: Hierarchie, Strategien, Empfehlungen und deren Instrumente | Ja |
| Geteilte Referenzdaten (Börsen, Anlageklassen, Anbieter, Einstellungen) | Ja |
| Historische Kurse nicht aktiver Instrumente, Währungspaare, Altdaten-Archiv | Ja |
| Historische Kurse aktiver Instrumente mit defektem Konnektor | Ja (neu) |
| Historische Kurse aktiver Instrumente | Nein – nach dem Import neu geladen |
| Intraday-/Tageskurse | Nein – werden live abgerufen |
| Bestände/Positionen | Nein – aus Transaktionen neu berechnet |
| Simulationsumgebungen, Ergebnisse und Ereignisprotokoll der Wiederholung | Nein – durch eine erneute Simulation wiederherstellbar |

{{% /product %}}
{{< product gt >}}
{{% callout note %}}
Die historischen Kursdaten eines Instrumentes werden **nicht exportiert**, falls dieses zum Zeitpunkt des Exportes plus einen Monat noch **aktiv** ist; sie werden nach dem ersten Aufstarten des Back-Ends der neuen {{< app short >}}-Instanz nach einigen Minuten durch die entsprechenden Konnektoren geladen. Eine **Ausnahme** bilden noch aktive Instrumente, deren Konnektor für historische Kurse nicht mehr funktioniert: Deren Kurse werden mitexportiert, da sie sich sonst nicht wiederherstellen liessen.
{{% /callout %}}
{{< /product >}}
{{% product gt %}}

### Vom Export zur neuen Instanz
Das folgende Diagramm zeigt den gesamten Ablauf vom Export bis zur laufenden neuen Instanz.

{{% /product %}}
{{< product gt >}}
{{< mermaid >}}
flowchart TD
    A[Export in {{< app short >}} auslösen] --> B[gtPersonalData.zip]
    B --> C[gt_ddl.sql – leeres Schema]
    B --> D[gt_data.sql – Ihre Daten]
    B --> E[broken_history_connectors.txt – Bericht]
    C --> F[Schema in neuer Datenbank erstellen]
    D --> G[Daten importieren]
    F --> G
    G --> H[Back-End das erste Mal starten]
    H --> I[Konnektoren laden fehlende historische Kurse]
    H --> J[Bestände aus Transaktionen neu berechnet]
    I --> K[Laufende persönliche {{< app short >}}-Instanz]
    J --> K
{{< /mermaid >}}
{{< /product >}}
{{% product gt %}}

Das Laden der historischen Kurse setzt voraus, dass die API-Keys der Konnektoren in der neuen Instanz erfasst sind, und kann lange dauern. Was dabei zu beachten ist, beschreibt die Seite {{% optref "/intro/settings/historicalpriceload" "Historische Kurse nach dem Import" %}}.

### Export in Datenbank importieren
Falls Sie den Export gemäss Ihren Bedürfnissen weiter verarbeiten möchten, könnten Sie wie folgt vorgehen. Im folgenden wurde hier die Datenbank **grafioschtrader_s** und nicht **grafioschtrader** genannt.
````
# Unzip file gtPersonalData.zip
unzip gtPersonalData.zip
# Erstellen der Datenbank mit Ihrem gewünschten Passwort für grafioschtrader
mysql -u root -p -e "create database grafioschtrader_s; GRANT ALL PRIVILEGES ON grafioschtrader_s.* TO grafioschtrader@localhost IDENTIFIED BY 'YOUR_DB_PASSWORD'"
# GT-Datenbank Schema erstellen, das Passwort von oben ('YOUR_DB_PASSWORD') wird nachgefragt
mysql -ugrafioschtrader -p --default-character-set=utf8 grafioschtrader_s < gt_ddl.sql
# Import der persönlichen Daten, das Passwort von oben ('YOUR_DB_PASSWORD') wird nachgefragt
mysql -ugrafioschtrader -p --default-character-set=utf8 grafioschtrader_s < gt_data.sql 
# MariaDB-InnoDB hat einen Fehler, siehe MDEV-28327. Daher noch das folgende Kommando:
mysqlcheck -p -a grafioschtrader
````
Sie können die {{< app short >}}-Datenbank beispielsweise mit [phpMyAdmin](https://www.phpmyadmin.net/) auswerten bzw. bearbeiten.

### Export als neue GT-Instanz benutzen
Wir erwähnt, können Sie Ihre exportierten Daten als Grundlage für eine neue {{< app short >}}-Instanz benutzen. Für die Installation von {{< app short >}} folgen Sie dem [wiki auf GitHub](https://github.com/grafioschtrader/grafioschtrader/wiki). Nach der Installation kann der Export importiert werden.
```
# Beende Grafioschtrader Service falls er läuft 
sudo systemctl stop grafioschtrader.service
# Unzip file gtPersonalData.zip
unzip gtPersonalData.zip
# Löschen der bestehenden Datenbank
mysql -u root -p -D grafioschtrader -e "DROP DATABASE grafioschtrader"
# Erstellen der Datenbank mit Ihrem gewünschten Passwort für grafioschtrader
mysql -u root -p -e "create database grafioschtrader; GRANT ALL PRIVILEGES ON grafioschtrader.* TO grafioschtrader@localhost IDENTIFIED BY 'YOUR_DB_PASSWORD'"
# GT-Datenbank Schema erstellen, das Passwort von oben ('YOUR_DB_PASSWORD') wird nachgefragt
mysql -ugrafioschtrader -p --default-character-set=utf8 grafioschtrader < gt_ddl.sql
# Import der persönlichen Daten, das Passwort von oben ('YOUR_DB_PASSWORD') wird nachgefragt
mysql -ugrafioschtrader -p --default-character-set=utf8 grafioschtrader < gt_data.sql 
# MariaDB-InnoDB hat einen Fehler, siehe MDEV-28327. Daher noch das folgende Kommando:
mysqlcheck -p -a grafioschtrader
# Grafioschtrader Service starten falls er dieser existiert
sudo systemctl start grafioschtrader.service
```
{{% /product %}}
{{< product gt >}}
{{% callout warning %}}
Die {{< app short >}}-Instanz bzw. Quelleninstanz des Exportes muss der gleichen oder **tieferen Version** der neuen {{< app short >}}-Instanz bzw. Zielinstanz entsprechen.
{{% /callout %}}
{{< /product >}}
{{< product gt >}}
{{< youtube 2xmkteNucfs >}}
{{< /product >}}

## Löschen meiner Daten und des Benutzerkontos
Sie können ihre Daten zusammen mit dem Benutzerkonto löschen. Nach der Bestätigung dieser Löschaktion werden Sie von {{< app >}} abgemeldet. {{% product gt %}}Mit dem Benutzerkonto werden auch alle Ihre {{% optref "/algoalert/historicalrun/environment" "Simulationsumgebungen" %}} samt ihren Ergebnissen gelöscht.{{% /product %}}

Solange Sie noch andere Personen betreuen oder Ihr Portfolio mit jemandem teilen, ist die Löschung **gesperrt**. Sie müssen zuerst diese Verbindungen auflösen. Betreuen Sie als Berater eigenständige Klienten, müssen Sie diese zuvor löschen; das Vorgehen ist unter [Mehrere Klienten verwalten]({{% relref "/tenantportfolio/client/managedclients" %}}) beschrieben. Haben Sie einer anderen Person Lesezugriff auf Ihr eigenes Portfolio gegeben, müssen Sie diese Freigaben zuvor widerrufen; siehe dazu [Lesezugriff auf das eigene Portfolio teilen]({{% relref "/tenantportfolio/client/sharereadaccess" %}}). Eine Übersicht über beide Funktionen finden Sie unter [Geteilter Zugriff – Grundlagen]({{% relref "/tenantportfolio/client/sharedaccess" %}}). Versuchen Sie die Löschung trotzdem, weist Sie {{< app >}} mit einer entsprechenden Meldung darauf hin, was noch zu löschen oder zu widerrufen ist.

{{% callout warning %}}
Diese Aktion kann nicht rückgängig gemacht werden!!
{{% /callout %}}

## Demo-Konten {#demokonto}
Ein Demo-Konto ist ein gewöhnliches Benutzerkonto, dessen Passwort öffentlich bekannt ist. So können Interessierte {{< app >}} ohne eigene Registrierung ausprobieren. Welche Konten Demo-Konten sind, legt der Administrator der Instanz fest. Weil viele Besucher dasselbe Konto gleichzeitig und nacheinander benutzen, darf keiner es so verändern, dass es für die anderen unbrauchbar wird oder über den Besuch hinaus etwas zurücklässt.
Einem Demo-Konto werden deshalb die Menüpunkte **Passwort ändern**, **Anmeldesicherheit**, **Geräte für Push-Benachrichtigungen** und **Löschen meiner Daten und des Benutzerkontos** nicht angeboten, ebenso wenig **Klient erstellen** und **Lesezugriff teilen** im Menü **Klient**. Auch Zugriffstoken für KI-Assistenten lassen sich nicht erstellen: Der entsprechende Menüpunkt fehlt, und fragt ein KI-Assistent um Zugriff, bietet die Seite nur **Ablehnen** an. Im Dialog **Spitzname und Land/Sprache ändern** ist der Spitzname schreibgeschützt, denn er ist eindeutig und für andere Benutzer sichtbar; die Sprache lässt sich wechseln. Eine Freigabe eines anderen Benutzers kann ein Demo-Konto nicht erhalten. Versucht jemand eine dieser Funktionen auf anderem Weg, weist {{< app short >}} sie mit der Meldung «Diese Funktion kann mit einem Demo-Account nicht durchgeführt werden!» ab.
Abgewiesene Anfragen und überschrittene Limiten werden bei einem Demo-Konto protokolliert, sperren das Konto aber nie. Verschärft der Administrator die Passwortregel, verlangt {{< app short >}} von einem Demo-Konto kein neues Passwort.
{{% product gt %}}Jede Nacht setzt {{< app short >}} jedes Demo-Konto auf eine Kopie eines Quellmandanten zurück. Was Besucher tagsüber erfasst oder geändert haben, ist danach verschwunden, auch eine gewechselte Sprache. Wie der Administrator dies einrichtet, beschreibt die Aufgabe {{% optref "/admindata/taskdatachangemonitor/taskdescription#JOB41" "41 - Kopieren des Quellmandanten in die Demo-Konten" %}}.{{% /product %}}
{{% callout note %}}
Die Begrenzungen der Anfragen und die Tageslimiten gelten pro Benutzerkonto. Schöpfen Besucher sie aus, scheitern weitere Anfragen des Demo-Kontos für alle Besucher, bis das Kontingent wieder zur Verfügung steht: höchstens eine Stunde bei den stündlichen Begrenzungen, bis zum nächsten Tag bei den Tageslimiten. Das Konto erholt sich ohne Eingriff des Administrators.
{{% /callout %}}
