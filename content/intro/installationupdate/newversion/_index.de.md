---
title: "Update Grafioschtrader"
date: 2026-12-26T12:00:00+01:00
draft: false
weight: 70
archetype: "default"
---
Aufgrund der Architektur von GT ist die Installation zeitlich etwas aufwändig. Dafür ist das Einspielen von neuen Versionen sehr einfach. Dabei werden die bestehenden Daten automatisch in die neue Version migriert. Weitere Informationen werden unter "[Updating GT](https://github.com/grafioschtrader/grafioschtrader/wiki/Updating-GT)" gefunden. Eine Installation mit Docker wird mit dem Skript `update.sh` im Docker-Verzeichnis aktualisiert, siehe Abschnitt «Update» unter [Grafioschtrader with Docker](https://github.com/grafioschtrader/grafioschtrader/wiki/Grafioschtrader-with-Docker#update).
Durchführung und Anmerkungen zum Update
- Wie mit einen Shell-Script GT einen Update erhält
- Wie es GT mit der Versionierung hält
- Sind Ihre bisherigen Daten sicher?

{{< youtube l2etk4rNcfk >}}

## Hinweis auf eine neue Version
Wenn Sie sich als **Hauptadministrator** in der Desktop-Anwendung anmelden, informiert Sie GT mit «Neue Version verfügbar» über ein Update für die Installation, an der Sie sich angemeldet haben. Die Meldung nennt die installierte und die neue Version. Über «Versionshinweise» gelangen Sie zu den Neuerungen. Als Hauptadministrator gilt der Benutzer, dessen E-Mail-Adresse unter `g.main.user.admin.mail` eingetragen ist. In der mobilen Anwendung erscheint die Meldung nicht.

### Wann erscheint die Meldung?
Der Server fragt GitHub erstmals **zwei Minuten nach dem Start** und danach **alle 24 Stunden** nach der neuesten veröffentlichten Version. Bei der Anmeldung verwendet GT das Ergebnis der letzten erfolgreichen Abfrage. Eine erneute Anmeldung löst keine zusätzliche Abfrage aus.

Die Meldung erscheint bei der ersten Anmeldung, bei der der Server die neuere Version bereits kennt und seit ihrer Veröffentlichung **mindestens sechs Stunden** vergangen sind. So bleibt Zeit, die Docker-Images zu erstellen. Wenn Sie bereits angemeldet sind, erscheint die Meldung während der laufenden Sitzung nicht von selbst.

**Beispiel:** GitHub veröffentlicht eine Version um 18:22 Uhr. Hat der Server sie am selben Abend bereits abgerufen, sehen Sie den Hinweis frühestens bei einer Anmeldung ab 00:22 Uhr am Folgetag. Fragt der Server GitHub jeweils um 09:00 Uhr ab, erfahren Sie erst bei der ersten Anmeldung nach der erfolgreichen Abfrage am nächsten Morgen vom Update.

Die Meldung bleibt sichtbar, bis Sie sie schliessen. Danach erscheint sie in diesem Browser erst wieder für eine neuere Version. Das Update führen Sie wie oben beschrieben von Hand aus.

Um die GitHub-Abfrage auszuschalten, tragen Sie in `application-production.properties` die Zeile `g.release.check.repository=` ohne Wert ein und starten den Server neu.

## Bestehende Daten nach der Zeitzonenkorrektur
Die Zeitzonenkorrektur verhindert neue Datumsverschiebungen. Bereits früher falsch gespeicherte Angaben werden nicht automatisch anhand Ihrer Zeitzone berichtigt. Vergleichen Sie betroffene Transaktionen, Transfers und Kapitalmassnahmen mit Ihren Abrechnungen. Falls ein Transfer oder eine Kapitalmassnahme am falschen Tag verbucht wurde, machen Sie die Ausführung vor einer erneuten Erfassung rückgängig, damit keine doppelte Buchung entsteht.

Bereits durch eine frühere Split-Anwendung veränderte historische Kurse werden nicht automatisch wiederhergestellt. Wenden Sie den Split nicht einfach nochmals an; die Kursreihe muss zuerst geprüft und gegebenenfalls wiederhergestellt werden. Bereits überschriebene Erstellungszeitpunkte lassen sich ebenfalls nicht zuverlässig wiederherstellen. Ältere Systemzeitpunkte können aus unterschiedlichen bisherigen Server- und Datenbankeinstellungen stammen und werden nicht pauschal nachträglich verschoben.

Prüfen Sie ausserdem [im Voraus erfasste Daueraufträge]({{% relref "/transaction/standingorder" %}}), bei denen der nächste Termin noch fehlt.
