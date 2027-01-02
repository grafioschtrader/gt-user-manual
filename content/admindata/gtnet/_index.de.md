---
title: "GTNet"
date: 2027-01-01T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---
{{% callout style="warning" icon="fa fa-wrench" title="In Bearbeitung - Zielversion V0.42.0" %}}
Die Implementierung von GTNet ist noch nicht vollständig abgeschlossen. Diese Dokumentation beschreibt die geplante und teilweise bereits umgesetzte Funktionalität.
{{% /callout %}}
GTNet (Grafioschtrader-Netzwerk) ist ein dezentrales Peer-to-Peer-System, das mehreren Grafioschtrader-Instanzen den Austausch von Finanzdaten ermöglicht. Jede Installation kann gleichzeitig als Datenanbieter und Datennutzer im Netzwerk agieren. Diese Seite gibt einen Überblick über den Aufbau des Netzwerks, über die Stellen im Programm, an denen es wirkt, und über seine Grenzen. Die eigentliche Einrichtung beschreibt [Erste Schritte mit GTNet](gettingstarted/), den laufenden Betrieb [GTNet überwachen](monitoring/).

### Warum GTNet?
Ein Portfolio lässt sich nur so gut beurteilen wie die Kurse, mit denen es bewertet wird. Diese Kurse müssen irgendwo herkommen, und GT ruft sie über Konnektoren bei Datenanbietern ab. Doch Anbieter ändern ihre Schnittstellen, beschränken den Zugriff oder stellen ihren Dienst ein, und kaum einer deckt alle Wertpapiere ab. Jeder Betreiber einer Portfolio-Software muss solche Lücken normalerweise allein schliessen, obwohl ein anderer den fehlenden Kurs vielleicht längst gespeichert hat.

Hier setzt GTNet an: Was eine Instanz bereits weiss, muss die andere nicht noch einmal suchen. Ob Sie das nutzen, entscheiden Sie selbst. Sie können GT als Insellösung betreiben, dann stammen alle Daten aus Ihren eigenen Quellen. Oder Sie verbinden Ihre Instanz mit anderen, den Gegenparts, und helfen sich gegenseitig aus. Ihre Konnektoren behalten Sie in beiden Fällen, denn GTNet ergänzt sie und ersetzt sie nicht.

![Zwei geschlossene Netze aus je zwei GT-Instanzen, verbunden durch eine neue GTNet-Verbindung zwischen B und D, daneben die austauschbaren Daten und darunter zwei eigenständige Instanzen ohne GTNet](gtnet_linked_networks_de.svg)

Die Grafik zeigt beide Betriebsarten. Die Instanzen E und F arbeiten als Insellösung. A und B bilden ein geschlossenes Netz, C und D ein zweites. Geschlossen heisst hier, dass nur Instanzen teilnehmen, die der jeweilige Administrator zugelassen hat. Die Grösse spielt dabei keine Rolle: Instanz B hat nur einen Benutzer und ist trotzdem ein vollwertiger Gegenpart.

Ein solches Netz wächst Verbindung um Verbindung. Einigen sich B und D, tauschen sie ihre Daten direkt aus. A und C erhalten dadurch keinen neuen Gegenpart, denn jede Verbindung gilt nur zwischen den beiden Instanzen, die sie vereinbart haben. Kurse können trotzdem weiter wandern, wenn eine Instanz dazwischen einen gemeinsamen Kursdatenpool führt und daraus weitergibt, was sie selbst erhalten hat. Wählen Sie Ihre Gegenparts deshalb mit Bedacht. Den Grund dafür erklärt der Abschnitt [Grenzen](#grenzen-die-ausgetauschten-daten-werden-nicht-geprüft).

Rechts in der Grafik steht, was sich austauschen lässt. Bestände, Transaktionen und Mandanten gehören nicht dazu. Ein Gegenpart erfährt aber, zu welchen Wertpapieren Ihre Instanz bei ihm Daten anfragt.

### Überblick
GTNet verbindet verschiedene Grafioschtrader-Instanzen miteinander und ermöglicht den gegenseitigen Austausch von Kursdaten. Dabei kann jede Instanz selbst entscheiden, ob sie Daten bereitstellt, empfängt oder beides gleichzeitig tut. Es gibt keine zentrale Stelle, welche das Netz verwaltet: Jede Instanz kennt nur jene Gegenparts, die ihr Administrator erfasst oder zugelassen hat.

Der Austausch erfolgt automatisiert über eine Maschine-zu-Maschine-Kommunikation (M2M). Sobald sich zwei Instanzen einig sind, läuft er ohne weiteres Zutun eines Benutzers ab; im Programm ist davon nur das Ergebnis zu sehen, nämlich zusätzliche Kurse und ausgefüllte Wertpapier-Stammdaten.

{{< mermaid >}}
graph LR;
    ME["Eigene Instanz"]
    P1["Gegenpart, Modus Offen"]
    P2["Gegenpart, Modus Push Offen"]
    POOL[("Gemeinsamer Kursdatenpool")]
    ME <-->|Intraday-Kurse| P1
    ME <-->|Historische Kurse| P2
    ME -->|Anfrage Wertpapier-Metadaten| P1
    P2 --- POOL
{{< /mermaid >}}

Die Einstellungen zu GTNet tragen zwei Präfixe, welche diesen Aufbau widerspiegeln. Einstellungen mit **g.gnet** betreffen das Netzwerk selbst, also Verbindungen, Nachrichten und Protokollierung. Einstellungen mit **gt.gtnet** betreffen das, was über dieses Netzwerk gehandelt wird, also die Kursdaten von Grafioschtrader. Alle sind unter [Globale Einstellungen GTNet](globalsettings/) beschrieben.

### Die beiden Rollen einer Instanz
Lieferant und Bezüger sind keine Eigenschaften einer Installation, sondern eines einzelnen Austauschs. Dieselbe Instanz kann einem Gegenpart Kurse liefern und von einem anderen welche beziehen, und sie kann mit demselben Gegenpart in der einen Datenart liefern und in der anderen beziehen. Beide Richtungen dürfen gleichzeitig aktiv sein.

Welche Rolle für ein einzelnes Instrument gilt, legen dessen vier Austauschoptionen fest: «Erhalte Intraday Preis» und «Erhalte historische Preisdaten» machen die Instanz zum Bezüger, «Sende Intraday Preise» und «Sende historische Preisdaten» zum Lieferanten. Diese Optionen werden unter [Austausch Preisdaten](exchange/) gepflegt.

### Arten des Datenaustauschs
GTNet unterstützt sechs Arten von Daten für den Austausch:
- **Intraday-Kurse**: Aktuelle Tageskurse für Wertpapiere und Währungspaare mit OHLCV-Daten (Eröffnung, Hoch, Tief, Schluss, Volumen).
- **Historische Kurse**: Tägliche Schlusskurse für die Vergangenheit.
- **Wertpapier-Metadaten**: Stammdaten von Wertpapieren wie ISIN, Name, Anlageklasse, Börseninformationen und Konnektoreinstellungen. Dies ermöglicht das Übernehmen von Wertpapierkonfigurationen aus anderen GTNet-Instanzen. Dazu gehören auch die [Wertpapieraktionen]({{% relref "/basedata/securityaction" %}}), die eine Instanz zu einem Wertpapier erfasst hat, also ISIN-Änderungen, Spin-offs und Fusionen, sowie die Splits des Wertpapiers.
- **Sektor- und Durchblickdaten**: Sektor, Land und Name von Aktien sowie die Zusammensetzung von Fonds. Damit schliesst GT Lücken in der [Sektorallokation]({{% relref "/reportportfolio/sectorallocation" %}}) und im [Durchblick]({{% relref "/reportportfolio/lookthrough" %}}), wenn die eigenen Quellen eine Aktie nicht einordnen können oder den Bestand eines Fonds nicht liefern.
- **Dividenden**: Die vergangenen Dividenden öffentlicher Wertpapiere. Damit füllt GT die Dividendenhistorie eines Wertpapiers, für das kein funktionierender Dividenden-Konnektor eingerichtet ist.
- **Generische Konnektoren**: Die Definition ausgewählter [generischer Konnektoren]({{% relref "/basedata/genericconnector/gtnet" %}}), also wie die Kurse bei einem Anbieter abgerufen werden. Hat eine Instanz einen Konnektor nach einer Änderung beim Anbieter korrigiert, übernehmen die anderen die Korrektur.

Die beiden Kursarten werden als laufender Austausch vereinbart und danach immer wieder abgerufen. Wertpapier-Metadaten dagegen brauchen keine dauernde Vereinbarung. GT fragt sie ab, wenn jemand ein Wertpapier erfassen will oder Korrekturen zu einem [Instrumentdefekt]({{% relref "/watchlistinstrument/instrumentdefects" %}}) aufklappt oder [Korrekturen für viele Defekte]({{% relref "/watchlistinstrument/instrumentdefects#viele-defekte-auf-einmal-korrigieren" %}}) sucht, und einmal pro Woche für [fehlende Wertpapieraktionen]({{% relref "/basedata/securityaction/hints" %}}).

{{% callout style="info" title="Weitergabe der Wertpapieraktionen" %}}
Nimmt Ihre Instanz Anfragen zu Wertpapier-Metadaten an, gibt sie jedem verbundenen Gegenpart auf Anfrage auch die bei Ihnen erfassten Wertpapieraktionen weiter. Eine eigene Einstellung dafür gibt es nicht. Aktionen, an denen ein privates Wertpapier beteiligt ist, sowie Kommentare und die deutsche Steuerbehandlung einer Fusion bleiben auf Ihrer Instanz. Bei einer Abspaltung reist die deutsche steuerliche Einordnung jedes Zielwertpapiers als Vorschlag mit. Was umgekehrt die Gegenparts aus den Abfragen Ihrer Instanz erfahren, steht unter [Offene Hinweise]({{% relref "/basedata/securityaction/hints" %}}#was-andere-gtnet-instanzen-erfahren).
{{% /callout %}}

{{% callout style="info" title="Weitergabe des Zustands eines Wertpapiers" %}}
Sucht ein Gegenpart Korrekturen für seine Instrumentdefekte, teilt ihm Ihre Instanz unter derselben Einstellung mit, wie Sie das Wertpapier führen: Handelsplatz, Konnektoren mit URL-Erweiterung, Ausschüttungshäufigkeit, **Aktiv bis Datum**, der Tag des letzten gelieferten Kurses und eine Markierung als [Instrument ohne Kursdaten]({{% relref "/basedata/bankruptsecurity" %}}). Deren Bemerkung, API-Schlüssel, Bestände und Mandanten verlassen Ihre Instanz nicht. Umgekehrt erfährt jeder angefragte Gegenpart, welche öffentlichen Wertpapiere bei Ihnen defekt sind.
{{% /callout %}}

#### Sektor- und Durchblickdaten
Diese Datenart ist anfangs geschlossen, auch nach einem Update einer bestehenden Installation. Ein Administrator öffnet sie im eigenen Eintrag und vereinbart sie danach mit jedem Gegenpart über eine Datenanfrage. Eine Vereinbarung für Kurse genügt nicht. Zum Beziehen tragen Sie zusätzlich `gtnet` bei den [Datenquellen]({{% relref "/admindata/adminonly/lookthrough" %}}#sektordaten-über-gtnet) ein. Dort legen Sie auch fest, welche Angaben Ihre Instanz weitergibt.

GT fragt die Gegenparts nur nach **Aktien**, für die keine eigene Quelle einen Sektor kennt. Dabei erfahren sie die ISIN oder, falls diese fehlt, Börse und Ticker. Sie erfahren weder, wer die Aktie hält, noch wie viele Stücke es sind. Eine Aktie, die nur in einem privaten Wertpapier oder privaten Fonds vorkommt, fragt GT nicht an, und auf eine Anfrage danach antwortet Ihre Instanz wie bei einer unbekannten Aktie. Was von einem Gegenpart stammt, gibt GT nicht weiter.

Bei **Fonds** geht GT in drei Schritten vor:
1. **Bestandesliste**: Zu Beginn jedes Laufs nennt GT allen Gegenparts die ISIN aller fälligen öffentlichen Fonds und fragt, zu welchen sie eine Zusammensetzung haben. Die Gegenparts erfahren damit, welche öffentlichen Fonds bei Ihnen verwendet werden, auch wenn eine eigene Quelle sie danach liefert. Sie erfahren nicht, wer die Fonds hält.
2. **Zusammensetzung**: Diese fordert GT nur an, wenn keine eigene Quelle verwertbare Einzelpositionen liefert.
3. **Veröffentlichung**: GT prüft die Antwort und ordnet die enthaltenen Aktien den eigenen Sektoren zu. Bei einer widersprüchlichen Antwort versucht GT den nächsten Gegenpart.

Private Fonds nennt GT nicht, und Rohstofffonds werden nicht ausgetauscht.

Mit der Priorität 0, einem Widerruf oder dem Löschen des Gegenparts enden die Abfragen. Bereits übernommene Angaben bleiben bestehen, bis eine eigene Quelle, ein anderer Gegenpart oder ein Administrator sie ersetzt.

#### Dividenden
Auch diese Datenart ist anfangs geschlossen. Ein Administrator öffnet sie im eigenen Eintrag und vereinbart sie danach mit jedem Gegenpart über eine Datenanfrage. Wer sie öffnet, gibt den Gegenparts mit einer Vereinbarung **alle** Dividenden weiter, welche die eigene Instanz selbst bezogen hat, auch jene aus einem Dividendenkalender. GT speichert nicht, von welchem Anbieter eine Dividende stammt, und kann deshalb keinen davon ausnehmen. Prüfen Sie vorher, ob die Nutzungsbedingungen Ihrer Datenquellen eine Weitergabe erlauben. Von Hand erfasste Dividenden, Dividenden eines anderen Gegenparts und private Wertpapiere gibt GT nie weiter.

Der eigene Konnektor hat Vorrang. GT fragt die Gegenparts nur nach einem Wertpapier, das Ausschüttungen vorsieht und keinen Dividenden-Konnektor hat oder dessen Konnektor die erlaubten Fehlversuche aufgebraucht hat. Das geschieht einmal pro Woche und zusätzlich, wenn ein solches Wertpapier erstellt oder sein Dividenden-Konnektor entfernt wird. Jeder Gegenpart mit einer Vereinbarung erfährt dabei, welche öffentlichen Wertpapiere das sind, aber weder Bestände noch Mandanten. Siehe [Aufgabe 64]({{% relref "/admindata/taskdatachangemonitor/taskdescription/splitdividend#JOB64" %}}).

GT fragt alle Gegenparts und verwendet pro Wertpapier die Dividenden eines einzigen, und zwar jenes mit der längsten Historie, die noch aktuell ist. Dabei gilt:
- Dividenden, die Ihre Instanz selbst bezogen hat oder die ein Benutzer erfasst hat, bleiben unverändert. Ergänzt wird nur, was fehlt.
- Liefert später wieder ein Konnektor Dividenden, ersetzen sie jene des Gegenparts im gelieferten Zeitraum. Ältere Dividenden des Gegenparts bleiben bestehen, wenn die Historie des Konnektors kürzer ist.
- Ändern sich die Splits eines Wertpapiers, rechnet GT die splitbereinigten Beträge neu.

Die Dividenden eines Gegenparts gehen wie alle anderen in die Dividendenrendite, die Gesamtrendite und die Simulationen ein. Transaktionen entstehen daraus nicht. In der [Dividendentabelle]({{% relref "/watchlistinstrument/watchlist/dividendsplit" %}}) erkennen Sie sie am Symbol.

{{% callout style="info" title="Wann keine Dividenden übernommen werden" %}}
Beide Instanzen müssen das Wertpapier mit derselben ISIN und Währung führen, und beim Gegenpart muss der Dividenden-Konnektor funktionieren. Angekündigte Dividenden mit einem künftigen Ex-Tag werden nicht ausgetauscht. GT lehnt eine Historie ab, wenn die Splits der beiden Instanzen zu verschiedenen Beträgen führen oder wenn die Beträge den eigenen Dividenden widersprechen. Einen Split, der nur auf einer Seite erfasst ist und vor allen gelieferten Dividenden liegt, kann GT nicht erkennen. Ein Konnektor, der ohne Fehler antwortet, aber keine Dividenden liefert, gilt als funktionierend. Entfernen Sie ihn beim Wertpapier, damit GT die Gegenparts fragt.
{{% /callout %}}

#### Generische Konnektoren
Auch diese Datenart ist anfangs geschlossen. Ein Administrator öffnet sie im eigenen Eintrag und vereinbart sie danach mit jedem Gegenpart über eine Datenanfrage. Anders als bei den Dividenden gibt das Öffnen allein noch nichts weiter: Jeder Konnektor wird einzeln angeboten, nachdem der Administrator gesehen hat, was gesendet wird. API-Schlüssel, Name und Beschreibung sind nie dabei. GT fragt nur, wenn ein Administrator die Angebote öffnet, und übernimmt nichts ohne seine Bestätigung. Beides beschreibt [Austausch über GTNet]({{% relref "/basedata/genericconnector/gtnet" %}}).

### Wie eine Instanz am Netz teilnimmt
Für jede Datenart legt eine Instanz getrennt fest, in welchem Umfang sie andere bedient. Der gewählte Modus wird den Gegenparts mitgeteilt, damit diese wissen, ob sich eine Anfrage überhaupt lohnt.

| Modus | Bedeutung |
|-------|-----------|
| Geschlossen | Für diese Datenart wird nichts geliefert. Anfragen werden abgewiesen. |
| Offen | Anfragen werden beantwortet, soweit die eigenen Instrumente die gewünschten Daten hergeben. |
| Push Offen | Anfragen werden beantwortet, und zusätzlich werden Kurse entgegengenommen, die ein Gegenpart von sich aus schickt. Diese landen in einem gemeinsamen Kursdatenpool. |

Eine Instanz im Modus «Push Offen» kann deshalb auch Kurse zu Instrumenten liefern, die sie selbst gar nicht führt: Sie gibt weiter, was ihr Pool enthält. Sie ist der bevorzugte Gegenpart, weil sie mehr und aktuellere Daten hält. Für Wertpapier-Metadaten steht dieser Modus nicht zur Verfügung, weil Stammdaten nicht zugeschickt, sondern einzeln abgefragt werden. Die Unterschiede der Modi im Betrieb, insbesondere die Reihenfolge, in welcher Lieferanten angefragt werden, sind unter [GTNet und Nachrichten](setup/) beschrieben.

### Wo GTNet in Grafioschtrader wirkt
GTNet ist keine eigene Funktion, die man aufruft, sondern eine zusätzliche Datenquelle, die an mehreren Stellen des Programms einspringt.

{{< mermaid >}}
graph TD;
    W["Watchlist aktualisieren"] --> LP["Intraday-Kurse aus dem Netz"]
    H["Historische Kursdaten laden"] --> HP["Schlusskurse und Auffüllen von Lücken"]
    K["Konnektor liefert nicht mehr"] --> FB["GTNet als Ersatzquelle"]
    I["Einzelnes Instrument erfassen"] --> MD["Wertpapier-Metadaten und Konnektoreinstellungen"]
    B["Wertpapiere in Menge anlegen"] --> MD
    T["Transaktions-Import mit unbekanntem Wertpapier"] --> MD
    D["Korrektur eines Instrumentdefekts"] --> MD
    D --> SA["Wertpapieraktionen anderer Instanzen"]
    O["Offene Hinweise"] --> SA
{{< /mermaid >}}

#### Benutzergesteuerte Verwendung
- **Watchlist-Aktualisierung**: Beim Aktualisieren einer Watchlist können Instrumente, die für den GTNet-Austausch konfiguriert sind, Intraday-Kurse von verbundenen Gegenparts empfangen. Siehe [Austausch letzter Preis](exchange/lastprice/) für Details.
- **Laden historischer Daten**: Beim Laden historischer Kursdaten kann GTNet Lücken aus anderen Instanzen füllen. Siehe [Austausch historische Kurse](exchange/historicalprice/) für Details.
- **Ausgefallener Konnektor**: Erreicht der Wiederholungszähler eines Instruments das Konnektor-Limit, übernimmt GTNet als Ersatzquelle, ohne dass der Ausfall dadurch verdeckt wird. Siehe [Wiederholungszähler und GTNet-Fallback](quoteretry/).
- **Wertpapiererstellung**: Beim Erstellen eines neuen Wertpapiers ermöglicht die [GTNet Wertpapiersuche](../../watchlistinstrument/instrument/securityderived/#gtnet-wertpapiersuche) das Übernehmen von Wertpapier-Metadaten und Konnektoreinstellungen aus anderen GTNet-Instanzen.
- **Wertpapiere in Menge anlegen**: Der [GTNet Wertpapierimport](../../basedata/gtnetsecurityimport/) legt zu einer Liste von Wertpapieren die Stammdaten in einem Durchgang an und hält fest, was dabei nicht zugeordnet werden konnte.
- **Transaktions-Import**: Enthält ein Import ein Wertpapier, das es hier noch nicht gibt, lässt es sich über den [Wertpapierimport für Transaktionen](../../tenantportfolio/securityaccounts/transactionimport/securityimportfortransaction/) aus dem Netz erfassen, statt es von Hand anzulegen.
- **Instrumentdefekte**: Klappt jemand den Defekt eines öffentlichen Wertpapiers auf, schlägt GT Konnektoren, einen Produkt Hyperlink und Wertpapieraktionen vor, die andere Instanzen für dieses Wertpapier verwenden oder erfasst haben. Die Suche nach Korrekturen für viele Defekte übernimmt zusätzlich Handelsplatz, Ausschüttungshäufigkeit und die Markierung ohne Kursdaten als Vorschlag. Siehe [Korrekturvorschläge aus dem GTNet]({{% relref "/watchlistinstrument/instrumentdefects" %}}#korrekturvorschläge-aus-dem-gtnet).
- **Offene Hinweise**: Fehlt zu einem Wertpapier eine Wertpapieraktion, kann ein Administrator die Gegenparts sofort danach fragen. Siehe [Offene Hinweise]({{% relref "/basedata/securityaction/hints" %}}).

#### Systemgesteuerte Verwendung
{{< mermaid >}}
graph LR;
    A[Anwendungsstart] -->|Broadcast| B[Server Online Nachricht]
    C[Anwendungsbeendigung] -->|Broadcast| D[Server Offline Nachricht]
    E[Einstellungen geändert] -->|Broadcast| F[Einstellungen aktualisiert Nachricht]
{{< /mermaid >}}

- **Anwendungsstart**: Wenn der GT-Server mit aktiviertem GTNet startet, wird automatisch ein «Online»-Status an alle verbundenen Gegenparts gesendet
- **Anwendungsbeendigung**: Bei ordnungsgemässem Herunterfahren wird ein «Offline»-Status gesendet, um die Gegenparts zu informieren
- **Einstellungsänderungen**: Konfigurationsänderungen werden automatisch mit verbundenen Instanzen synchronisiert
- **Fehlende Wertpapieraktionen**: Einmal pro Woche fragt GT die Gegenparts nach Wertpapieraktionen, die hier noch fehlen, und legt sie dem Administrator als offene Hinweise vor. Siehe [Aufgabe 59]({{% relref "/admindata/taskdatachangemonitor/taskdescription/gtnet#JOB59" %}})
- **Fehlende Sektoren**: Beim Laden der Sektordaten fragt GT die Gegenparts nach Aktien ohne Sektor. Siehe [Aufgabe 58]({{% relref "/admindata/taskdatachangemonitor/taskdescription/pricedata#JOB58" %}})
- **Fehlende Dividenden**: Einmal pro Woche fragt GT die Gegenparts nach den Dividenden der Wertpapiere ohne funktionierenden Dividenden-Konnektor. Siehe [Aufgabe 64]({{% relref "/admindata/taskdatachangemonitor/taskdescription/splitdividend#JOB64" %}})

### Verbindungsaufbau und Authentifizierung
Der Verbindungsaufbau zwischen zwei GTNet-Instanzen erfolgt über ein Handshake-Verfahren. Beim ersten Kontakt werden Authentifizierungstoken ausgetauscht, die für die weitere sichere Kommunikation verwendet werden. Jede Instanz kann selbst entscheiden, ob sie unbekannte Server automatisch akzeptiert oder nur vordefinierte Server zulässt.

Die Token können später erneuert werden. Weil beide Seiten das neue Token nicht im selben Augenblick übernehmen, bleibt das abgelöste Token noch eine begrenzte Zeit gültig. Geht die Antwort auf eine Erneuerung unterwegs verloren, bricht die Verbindung deshalb nicht ab, sondern wird beim nächsten Versuch von selbst wieder in Ordnung gebracht. Lehnt der Gegenpart eine Erneuerung ab, gilt auf beiden Seiten wieder das bisherige Token.

### Freigabe des Datenaustauschs
Ein abgeschlossener Handshake bedeutet nur, dass sich zwei Instanzen kennen und miteinander sprechen dürfen. Er berechtigt noch zu keinen Kurs-, Sektor- oder Dividendendaten und zu keinen Konnektoren. Für Intraday-Kurse, historische Kurse, Sektor- und Durchblickdaten, Dividenden sowie generische Konnektoren muss zusätzlich je Datenart eine Datenanfrage gestellt und von der Gegenseite bewilligt worden sein. Ohne diese Bewilligung weist die angefragte Instanz die Anfrage ab, auch wenn sie die betreffende Datenart grundsätzlich anbietet.

Wertpapier-Metadaten sind davon ausgenommen. Sie werden bei Bedarf einzeln abgefragt und nicht als laufender Austausch vereinbart; hier genügt die eigene Einstellung, ob solche Anfragen angenommen werden. Ein Widerruf beendet solche Abfragen deshalb nicht. Dafür schliessen Sie die Datenart in Ihrem eigenen Eintrag oder setzen die **Priorität** des Gegenparts für diese Datenart auf 0, damit Ihre Instanz ihn nicht mehr fragt.

Wird eine Datenanfrage abgelehnt oder eine bestehende Bewilligung widerrufen, endet der Austausch auf beiden Seiten im gleichen Zustand. Ein Widerruf nennt die Datenarten, deren Austausch endet, und wirkt sofort. Beide Instanzen zeigen die Datenart danach wieder als nicht vereinbart an, und für eine erneute Aufnahme braucht es eine neue Datenanfrage.

{{% callout style="note" title="Bestehende Verbindungen" %}}
Gegenparts, mit denen bereits Kursdaten ausgetauscht wurden, behalten ihre Bewilligung beim Versionswechsel automatisch. Nur wer bisher lediglich einen Handshake, aber nie einen Austausch hatte, muss eine Datenanfrage stellen.
{{% /callout %}}

### Nachrichten und Statusmeldungen
GTNet nutzt ein nachrichtenbasiertes Kommunikationsprotokoll für verschiedene Zwecke:
- **Handshake-Nachrichten**: Zum Herstellen und Bestätigen von Verbindungen zwischen Instanzen.
- **Statusnachrichten**: Zur Mitteilung von Änderungen wie Online/Offline-Status, Wartungsmodus oder Kapazitätsauslastung. Meldet sich ein Gegenpart beim Herunterfahren ab, wird er sofort als offline geführt; früher blieb er bis zum nächsten fehlgeschlagenen Versand als online eingetragen.
- **Datenanfragen**: Zum Anfordern und Bewilligen des Austauschs bestimmter Datenarten.

### Wer darf was
GTNet betrifft die gesamte Instanz und nicht einen einzelnen Mandanten. Deshalb darf nur ein Benutzer mit Administratorrechten daran etwas verändern: Gegenparts erfassen, bearbeiten oder löschen, Nachrichten versenden und beantworten, Nachrichten löschen sowie die Regeln für die automatische Beantwortung pflegen. Alle übrigen angemeldeten Benutzer dürfen die GTNet-Ansichten lesen, also die Liste der Gegenparts mit deren Nachrichten, die angekündigten Wartungsfenster und das Austauschprotokoll.

Was einem Benutzer nicht erlaubt ist, wird ihm auch nicht angeboten: Die entsprechenden Menüpunkte und Dialoge erscheinen gar nicht, anstatt erst beim Speichern abgewiesen zu werden. Eine Ausnahme bilden die Austausch-Optionen einzelner Instrumente unter [Austausch Preisdaten](exchange/). Sie gehören zum Instrument und folgen dessen gewöhnlichen Bearbeitungsrechten: Ein Administrator und ein «Privilegierter Benutzer» dürfen jedes Instrument ändern, alle übrigen Benutzer nur die von ihnen selbst erfassten Instrumente.

Zwei Bereiche bleiben den Administratoren auch beim blossen Lesen vorbehalten. Die [Automatische Nachricht](autoanswer/) legt offen, unter welchen Bedingungen diese Instanz einen Gegenpart aufnimmt, und der Export der GTNet-Daten gibt den gesamten Bestand auf einmal heraus. Admin-Nachrichten, die als «Nur Admin» gekennzeichnet sind, bleiben zudem in sämtlichen Ansichten den Administratoren vorbehalten — auch dort, wo die Nachrichten eines einzelnen Gegenparts aufgeklappt werden.

Ein als «Nur Admin» gekennzeichneter Gesprächsverlauf bleibt es für jede Nachricht darin. Eine Antwort kann ihn nicht
öffnen — weder eine hier verfasste noch eine, die vom Gegenpart eintrifft, der ja nicht wissen kann, wie der von ihm
beantwortete Verlauf eingestuft ist. Massgebend ist die Nachricht, die das Gespräch begonnen hat.

Eine Nachricht, die noch auf eine Antwort wartet, lässt sich nicht löschen, und der zugehörige Gegenpart ebenso wenig,
solange die Antwort aussteht oder die Anfrage nicht abgelehnt wurde. Das gilt für jede Art von Anfrage, auch für jene,
welche die Instanzen unter sich austauschen — etwa die Token-Erneuerung und den Abgleich der Austauscheinstellungen.

Diese Sperre schützt nur Gegenparts, mit denen die Verbindung noch besteht. Wurde sie mit **«Neuen Handshake erlauben»**
zurückgesetzt, kann keine Antwort mehr eintreffen. Ein solcher Gegenpart lässt sich deshalb löschen, und seine offenen
Anfragen werden mit ihm entfernt. Soll ein Gegenpart entfernt werden, der nicht mehr antwortet, wird also zuerst ein
neuer Handshake erlaubt und der Eintrag danach gelöscht.

### Abfragelimits und Laststeuerung
Um Server vor Überlastung zu schützen, kennt GTNet zwei Begrenzungen. Das **Tägliche Abfragelimit** legt fest, wie viele Anfragen ein einzelner Gegenpart pro UTC-Tag stellen darf; es wirkt in beide Richtungen, denn die eigene Instanz hört von selbst auf zu fragen, sobald das von einem Gegenpart veröffentlichte Kontingent aufgebraucht ist. Das **Abfragelimit** begrenzt je Austauschart, wie viele Instrumente eine einzelne Anfrage umfassen darf. Beide sind unter [Abfragelimits](requestlimits/) beschrieben. Zusätzlich kann eine Instanz als «ausgelastet» markiert werden, wodurch nur noch Statusnachrichten kommuniziert werden.

### Grenzen: die ausgetauschten Daten werden nicht geprüft
{{% callout style="warning" title="Empfangene Kurse werden nicht überprüft" %}}
GTNet prüft, **wer** mit dieser Instanz spricht, aber nicht, **ob das Gelieferte stimmt**. Tauschen Sie deshalb nur mit Gegenparts Daten aus, denen Sie vertrauen.
{{% /callout %}}
Alle Schutzmassnahmen von GTNet richten sich gegen den falschen Absender und gegen Überlastung: Handshake und Token stellen sicher, dass nur zugelassene Instanzen überhaupt gehört werden, die Zulassung entscheidet, wer aufgenommen wird, und die Abfragelimits verhindern, dass ein Gegenpart die eigene Instanz mit Anfragen überzieht. Keine dieser Massnahmen sagt etwas darüber aus, ob ein gelieferter Kurs richtig ist.

Ein empfangener Kurs wird weder mit den eigenen Konnektoren verglichen noch auf Plausibilität geprüft. Er trägt auch keine Unterschrift und keine Prüfsumme, mit der sich nachträglich feststellen liesse, ob er unterwegs verändert wurde.

Ein gespeicherter Kurs hält zudem nicht fest, von welcher Instanz er stammt. Wird er über eine zweite Instanz weitergegeben, ist die ursprüngliche Herkunft nicht mehr erkennbar. Einen netzweiten Ruf, an dem sich die Zuverlässigkeit einer fremden Instanz ablesen liesse, gibt es ebenfalls nicht; jede Instanz beurteilt ihre Gegenparts nur anhand der eigenen Erfahrungen.

Die Erfolgsquote im [Austauschprotokoll](exchangelog/) misst lediglich, ob überhaupt geliefert wurde, nicht, ob richtig geliefert wurde. Dasselbe gilt für die Reihenfolge, in welcher Lieferanten angefragt werden: Sie bevorzugt den Gegenpart, der bisher zuverlässig geantwortet hat, nicht jenen mit den besseren Kursen.

Am wenigsten prüfen kann ausgerechnet jene Instanz, die am meisten weitergibt. Wer vor allem den gemeinsamen Kursdatenpool führt, hält zu diesen Kursen kein eigenes Wertpapier und damit auch keine Konnektoreinstellung, gegen die sich vergleichen liesse. Eine solche Instanz reicht Kurse weiter, die sie selbst nicht nachprüfen kann.

Daraus ergeben sich drei Empfehlungen. Nehmen Sie nur Gegenparts auf, deren Betreiber Sie einschätzen können. Behalten Sie für jedes Instrument einen funktionierenden Konnektor als Hauptquelle; GTNet ist als Ergänzung gedacht und nicht als Ersatz. Und prüfen Sie auffällige Kurse selbst, etwa in der Kursdatenansicht eines Instruments, wo sich einzelne Werte auch korrigieren lassen.

Eine automatische Prüfung der ausgetauschten Daten ist vorgesehen, aber noch nicht umgesetzt.

## Einrichtungsseiten
Die detaillierte Einrichtung erfolgt über die folgenden Unterseiten:
