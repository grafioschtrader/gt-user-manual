---
title: "GTNet Wertpapierimport"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 70
archetype: "default"
---
{{% callout style="warning" icon="fa fa-wrench" title="In Bearbeitung" %}}
Die Implementierung von GTNet ist noch nicht vollständig abgeschlossen. Diese Dokumentation beschreibt die geplante und teilweise bereits umgesetzte Funktionalität.
{{% /callout %}}
Der **GTNet Wertpapier-Import** ermöglicht es, mehrere Wertpapiere effizient über das GTNet-Peer-Netzwerk anzulegen. Anstatt jedes Wertpapier manuell mit Metadaten, Datenkonnektoren und Anlageklassen zu konfigurieren, können Benutzer die Informationen von anderen GTNet-Instanzen abrufen und automatisch übernehmen.
## Arbeitsablauf
Die Funktion folgt einem Master-Detail-Muster in drei Schritten:
1. **Import-Set erstellen**: Ein benanntes Set für die zu importierenden Wertpapiere anlegen.
2. **Import-Positionen hinzufügen**: Für jedes Wertpapier ISIN, Ticker und Währung angeben.
3. **GTNet-Abfrage starten**: Die Positionen werden im Hintergrund bei erreichbaren GTNet-Peers abgefragt und die Wertpapiere automatisch erstellt oder verknüpft.
## Import-Set verwalten
Ein **Import-Set** dient als Container für zusammengehörige Wertpapiere. Über das Kontextmenü kann ein neues Import-Set erstellt, bearbeitet oder gelöscht werden.
- **Name** (erforderlich): Ein aussagekräftiger Name für das Import-Set, z.B. "Portfolio Migration 2024".
- **Bemerkung** (optional): Zusätzliche Notizen zum Import-Set.
## Positionstabelle
Nach Auswahl eines Import-Sets werden die zugehörigen Positionen in einer Tabelle angezeigt.
**Bearbeitbare Spalten:**
- **ISIN**: Die internationale Wertpapierkennnummer (max. 12 Zeichen).
- **Ticker/Symbol**: Das Börsenkürzel (max. 6 Zeichen).
- **Währung**: Der ISO-4217-Währungscode (z.B. USD, EUR, CHF).
**Schreibgeschützte Spalten (nach Verknüpfung):**
- **Verknüpftes Wertpapier**: Der Name des gefundenen oder erstellten Wertpapiers.
- **Anlageklasse**: Die Kategorie des Wertpapiers.
- **Finanzinstrument**: Der Instrumententyp.
- **Unter Anlageklasse**: Die Unterkategorie.
{{% callout style="info" title="Validierung" %}}
Mindestens ISIN oder Ticker muss angegeben werden. Die Währung ist immer erforderlich.
{{% /callout %}}
## Positionen hinzufügen
Es gibt zwei Möglichkeiten, Positionen hinzuzufügen:
- **Manuell**: Über das Kontextmenü **Erstellen Import-Position** eine neue Zeile anlegen und die Daten eingeben.
- **CSV-Import**: Über **CSV-Datei hochladen** mehrere Positionen auf einmal importieren. Das CSV-Format verwendet Semikolon als Trennzeichen mit den Spaltenüberschriften `isin`, `tickerSymbol` und `currency`.
## GTNet-Abfrage starten
Nachdem Positionen erfasst wurden, kann über das Kontextmenü **Wertpapiere von GTNet importieren** die Abfrage gestartet werden. Ein Hintergrundauftrag fragt die erreichbaren GTNet-Peers ab und verknüpft oder erstellt die Wertpapiere basierend auf dem besten Treffer.

Hat eine Position eine ISIN, zählt nur diese. GT verknüpft ein vorhandenes Wertpapier mit dieser ISIN und Währung und legt es sonst neu an. Das gilt auch, wenn bereits ein anderes Wertpapier denselben Ticker trägt, zum Beispiel jenes mit der alten ISIN vor einer [Wertpapieraktion]({{% relref "/basedata/securityaction" %}}). Kennt kein Gegenpart die ISIN, bleibt die Position ohne Wertpapier. Nur bei einer Position ohne ISIN sucht GT nach Ticker und Währung.
{{% callout style="warning" title="Hintergrundauftrag" %}}
Die GTNet-Abfrage wird als Hintergrundauftrag ausgeführt. Die aktuelle Ansicht wird **nicht automatisch aktualisiert**. Um den Status des Imports zu prüfen, verwenden Sie die **Hintergrund-Jobs** im Systemmenü. Sobald der Auftrag abgeschlossen ist, können Sie die Ansicht manuell aktualisieren, um die verknüpften Wertpapiere zu sehen.
{{% /callout %}}
{{% callout style="info" title="Tageslimit für Benutzer mit Limits-Berechtigung" %}}
Benutzer mit der Berechtigung "Limits" unterliegen einem täglichen Limit für die Anzahl der über GTNet erstellbaren Wertpapiere (standardmässig 150 pro Tag). Werden mehr Positionen angefragt als das Limit erlaubt, stoppt der Import-Vorgang und die verbleibenden Positionen werden nicht verarbeitet. Der Status kann in den **Hintergrund-Jobs** eingesehen werden, wo auch eine entsprechende Fehlermeldung angezeigt wird. Bereits erstellte Wertpapiere bleiben erhalten. Das Verknüpfen mit bereits existierenden Wertpapieren wird nicht auf das Limit angerechnet.
{{% /callout %}}
{{% callout style="info" title="Eigentümer der importierten Wertpapiere" %}}
Wertpapiere, die über GTNet erstellt werden, sind öffentlich zugänglich und gehören keinem bestimmten Mandanten. Alle Benutzer der Instanz können diese Wertpapiere verwenden. Eigentümer wird nicht der Benutzer, der den GTNet-Import auslöst, sondern der Hauptadministrator der Instanz. Benutzer mit der Berechtigung "Limits" können importierte Wertpapiere deshalb nicht direkt ändern, auch nicht jene aus dem eigenen Import. Ihre Änderungen gehen wie bei jedem fremden Wertpapier als Änderungsvorschlag an den Eigentümer.
{{% /callout %}}
## Import historischer Kursdaten
Nach dem Erstellen der Wertpapiere werden automatisch historische Kursdaten importiert. GTNet ermittelt dabei den optimalen Datenanbieter: Das System fragt bei allen erreichbaren GTNet-Peers die verfügbare Datenabdeckung ab, also das früheste und letzte Datum der vorhandenen Kursdaten. Der Peer mit der längsten historischen Abdeckung und der besten Erfolgsrate wird ausgewählt, und die historischen Kursdaten werden von diesem Peer abgerufen. Falls keine GTNet-Peers historische Daten für das betreffende Wertpapier anbieten, werden die konfigurierten Datenkonnektoren als Fallback verwendet. Kurse vor dem Datum **Handel ab** des Wertpapiers werden nicht übernommen.

## Splits und Dividenden
Die Splits übernimmt GT zusammen mit den Stammdaten vom Gegenpart. Dafür braucht das Wertpapier keinen eigenen Split-Konnektor. Vor dem Speichern vergleicht GT jeden Split mit den geladenen Kursen. Enthalten diese am Split-Datum noch den Kurssprung des Splits, sind sie nicht um ihn bereinigt, und GT lässt den Split weg. Erkennbar ist das nur bei einem Verhältnis von mindestens 1 : 2 oder 2 : 1. Einen Split, mit dem ein Datenanbieter eine [Abspaltung]({{% relref "/basedata/securityaction/spinoff" %}}) ausdrückt, gibt der Gegenpart nicht weiter, sofern er die Abspaltung erfasst hat.

In folgenden Fällen liest GT die Splits zusätzlich in einem eigenen Hintergrundauftrag, sofern das Wertpapier einen Split-Konnektor hat. Die Angaben des Konnektors ersetzen dann jene des Gegenparts.
- Der Gegenpart kennt die Splits nicht, oder sein eigener Split-Konnektor funktioniert nicht. Das gilt auch für Instanzen mit einer älteren GT-Version.
- Ein Split passt nicht zu den geladenen Kursen.
- Der letzte Split liegt nur wenige Tage zurück, und die Kurse sind vielleicht noch nicht angepasst.

Dividenden lädt GT immer in einem eigenen Hintergrundauftrag, sofern das Wertpapier einen Dividenden-Konnektor hat. Was ein Hintergrundauftrag lädt, ist erst einige Minuten nach dem Import sichtbar.

Bei einem Wertpapier, das bereits vorhanden war und nur verknüpft wurde, ändert der Import weder Splits noch Dividenden.
{{% callout style="info" title="Nicht alle Peers bieten Kursdaten" %}}
Die Bereitstellung von Wertpapier-Metadaten und historischen Kursdaten sind separate Funktionen in GTNet. Eine Peer-Instanz kann Wertpapierinformationen anbieten, ohne historische Kursdaten bereitzustellen. In solchen Fällen wird automatisch auf die lokalen Datenkonnektoren zurückgegriffen.
{{% /callout %}}
## Verknüpftes Wertpapier bearbeiten
Nach erfolgreicher Verknüpfung kann das importierte Wertpapier über das Kontextmenü **Bearbeiten Wertpapier** geöffnet und angepasst werden. Dies ermöglicht die Korrektur von Metadaten, Anlageklassen oder Datenkonnektoren.
## Positionen und Wertpapiere löschen
Das Kontextmenü bietet zwei Löschoptionen:
- **Datensatz löschen Import-Position**: Löscht nur den Positionseintrag. Das verknüpfte Wertpapier bleibt erhalten und kann weiterhin im System verwendet werden.
- **Verknüpftes Wertpapier löschen**: Entfernt die Verknüpfung zwischen Position und Wertpapier und löscht das Wertpapier aus dem System. Die Position bleibt erhalten und kann erneut über GTNet abgefragt werden. Diese Option ist nützlich, wenn das importierte Wertpapier nicht dem gewünschten Ergebnis entspricht. Sie steht nur für Wertpapiere zur Verfügung, die der Import selbst erstellt hat. Ein Wertpapier, das bereits vorhanden war und nur verknüpft wurde, lässt sich hier nicht löschen.
## Übertragene Daten prüfen
Nach der GTNet-Abfrage sollten die erstellten Wertpapiere visuell überprüft werden:
- **Konnektorverfügbarkeit**: Die Peer-Instanz kann Wertpapiere mit Datenkonnektoren liefern, die auf der eigenen Instanz nicht verfügbar sind. Dies tritt häufig bei Konnektoren auf, die ein kostenpflichtiges Abonnement erfordern. Prüfen Sie, ob die historischen und Intraday-Konnektoren für Ihre Instanz funktionieren.
- **Anlageklassen-Unterschiede**: Die "Unter Anlageklasse" ist benutzerdefiniert und kann zwischen Instanzen variieren. Fehlt eine Bezeichnung auf Ihrer Instanz oder gliedert der Gegenpart nach Sektoren statt nach Ländern und Regionen, kann GT eine falsche Anlageklasse zuordnen. In beiden Fällen erscheint die Import-Lücke **Anlageklasse**. Überprüfen Sie die Anlageklassenzuordnung und passen Sie diese bei Bedarf an, siehe [Austausch von Wertpapieren über GTNet]({{% relref "/basedata/assetclass#austausch-von-wertpapieren-über-gtnet" %}}).
- **Ticker-Symbol-Einschränkungen**: Bei der Suche nur mit Ticker und Währung (ohne ISIN) können die Ergebnisse ungenau sein. Im Gegensatz zur ISIN, die weltweit eindeutig ist, ist das Ticker-Symbol nicht eindeutig und kann auf verschiedenen Börsen unterschiedliche Wertpapiere bezeichnen. ISIN-basierte Abfragen sind zuverlässiger. Tragen mehrere vorhandene Wertpapiere den Ticker, verknüpft GT keines davon und zeigt die Import-Lücke **Ticker mehrdeutig**.
## Erweiterte Details
Zeilen in der Positionstabelle können erweitert werden, um zusätzliche Informationen anzuzeigen. Bei einem verknüpften Wertpapier sind dies seine Datenkonnektoren, bei einer unvollständigen Übertragung die Import-Lücken.
### Verknüpftes Wertpapier
Wenn ein Wertpapier verknüpft ist, zeigt die erweiterte Ansicht die URLs der konfigurierten Datenkonnektoren für historische Kurse, Intraday-Kurse, Dividenden und Splits.
### Import-Lücken
Wenn die GTNet-Abfrage ein Ergebnis von einer Peer-Instanz erhalten hat, GT es aber nicht vollständig übernehmen konnte, werden die **Import-Lücken** angezeigt. Sie erscheinen auch bei einem verknüpften Wertpapier, zum Beispiel wenn ihm ein Konnektor fehlt. Eine Konnektor-Lücke verschwindet, sobald das verknüpfte Wertpapier für diese Art von Daten einen Konnektor hat.
{{% callout style="info" title="Wann entstehen Import-Lücken?" %}}
Import-Lücken entstehen, wenn die lokale Instanz nicht alle Konfigurationen der Peer-Instanz unterstützt. Die Peer-Instanz sendet Informationen über das Wertpapier, aber bestimmte Elemente können lokal nicht zugeordnet werden. Dies verhindert nicht unbedingt die Erstellung des Wertpapiers, dokumentiert aber die Abweichungen.
{{% /callout %}}
Die Tabelle zeigt für jede Lücke den **Lückentyp**, die **erwartete Konfiguration** (was die Peer-Instanz anbietet) und die **GTNet Domäne** (von welcher Peer-Instanz das Ergebnis stammt). Folgende Lückentypen können auftreten:
- **Anlageklasse**: Ihre Instanz führt die Kombination aus Anlageklasse, Unter Anlageklasse und Finanzinstrument der Peer-Instanz nicht. Einem neuen Wertpapier weist GT in diesem Fall wenn möglich eine ähnliche Anlageklasse zu, die Sie prüfen müssen. Bei einem bereits vorhandenen Wertpapier bleibt die Anlageklasse unverändert. Die erwartete Konfiguration zeigt das Format "Anlageklasse / Unter Anlageklasse / Finanzinstrument" der Peer-Instanz.
- **Intraday-Konnektor**: Die Peer-Instanz verwendet einen Konnektor für Intraday-Kurse, der lokal nicht verfügbar ist. Die erwartete Konfiguration zeigt den Konnektornamen (z.B. "yahoo", "finnhub").
- **Historischer Konnektor**: Die Peer-Instanz verwendet einen Konnektor für historische Kurse, der lokal nicht verfügbar ist.
- **Dividenden-Konnektor**: Die Peer-Instanz verwendet einen Konnektor für Dividendendaten, der lokal nicht verfügbar ist.
- **Split-Konnektor**: Die Peer-Instanz verwendet einen Konnektor für Aktiensplit-Daten, der lokal nicht verfügbar ist.
- **Ticker mehrdeutig**: Die Position hat keine ISIN, und auf Ihrer Instanz tragen mehrere Wertpapiere diesen Ticker in derselben Währung. Die Spalte **Erwartete Konfiguration** nennt in diesem Fall Ticker, Währung und die ISINs dieser Wertpapiere. Tragen Sie bei der Position die richtige ISIN ein und starten Sie die Abfrage erneut.
{{% callout style="warning" title="Konnektoren mit Abonnement" %}}
Manche Konnektoren erfordern ein kostenpflichtiges Abonnement und einen API-Schlüssel. Wenn die Peer-Instanz solche Konnektoren verwendet, Ihre Instanz aber keinen entsprechenden API-Schlüssel konfiguriert hat, wird eine Konnektor-Lücke angezeigt. Das Wertpapier kann dennoch erstellt werden, aber die betroffenen Kursdaten müssen dann über einen anderen Konnektor bezogen werden.
{{% /callout %}}
### Fehlenden Konnektor aus GTNet holen
Fehlt ein historischer oder ein Intraday-Konnektor, bietet ihn vielleicht ein Gegenpart als [generischen Konnektor]({{% relref "/basedata/genericconnector/gtnet" %}}) an. Ein Administrator wählt die Lücke aus und danach im Kontextmenü **Generische Konnektoren aus GTNet...**. GT fragt die Gegenparts nur nach diesem Konnektor.
1. Übernehmen Sie den angebotenen Konnektor. Gibt es ihn bei Ihnen schon in einer anderen Fassung, aktualisieren Sie den eigenen.
2. Aktivieren Sie einen neuen Konnektor in der Ansicht der generischen Konnektoren.
3. Hat die Position noch kein Wertpapier, starten Sie die GTNet-Abfrage erneut. Ist bereits eines verknüpft, tragen Sie den Konnektor selbst über **Bearbeiten Wertpapier** ein.

Dabei gelten folgende Grenzen:
- Der Import trägt bei bereits verknüpften Wertpapieren keinen Konnektor nach.
- Ein Konnektor, der fest in GT eingebaut ist, wird nicht ausgetauscht. Er kommt mit einer neueren Version von GT.
- Für Dividenden und Splits gibt es diesen Weg nicht, weil generische Konnektoren nur Kurse laden.
- Ohne Administratorrechte sehen Sie, welcher Konnektor fehlt, können die Angebote aber nicht öffnen.
