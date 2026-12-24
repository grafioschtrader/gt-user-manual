---
title: "Update Grafioschtrader"
date: 2026-12-21T12:00:00+01:00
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
Der Hauptadministrator sieht nach dem Anmelden die Meldung «Neue Version verfügbar», wenn auf GitHub eine neuere Version veröffentlicht ist als die installierte. Die Meldung nennt beide Versionen und führt über «Versionshinweise» zu den Neuerungen. Sie bleibt stehen, bis sie geschlossen wird, und erscheint danach in diesem Browser erst bei der nächsten Version wieder. Hauptadministrator ist der Benutzer, dessen E-Mail-Adresse in der Einstellung `g.main.user.admin.mail` steht. In der mobilen Anwendung erscheint die Meldung nicht. Installiert wird die neue Version weiterhin von Hand, wie oben beschrieben.

Dafür fragt der Server kurz nach dem Start und danach einmal täglich bei GitHub nach der neusten Version. Eine Version wird erst sechs Stunden nach ihrer Veröffentlichung gemeldet, damit auch die Docker-Images bereitstehen. Wer diese Anfrage nicht möchte, trägt in `application-production.properties` die Zeile `g.release.check.repository=` ohne Wert ein und startet den Server neu.

## Bestehende Daten nach der Zeitzonenkorrektur
Die Zeitzonenkorrektur verhindert neue Datumsverschiebungen. Bereits früher falsch gespeicherte Angaben werden nicht automatisch anhand Ihrer Zeitzone berichtigt. Vergleichen Sie betroffene Transaktionen, Transfers und Kapitalmassnahmen mit Ihren Abrechnungen. Falls ein Transfer oder eine Kapitalmassnahme am falschen Tag verbucht wurde, machen Sie die Ausführung vor einer erneuten Erfassung rückgängig, damit keine doppelte Buchung entsteht.

Bereits durch eine frühere Split-Anwendung veränderte historische Kurse werden nicht automatisch wiederhergestellt. Wenden Sie den Split nicht einfach nochmals an; die Kursreihe muss zuerst geprüft und gegebenenfalls wiederhergestellt werden. Bereits überschriebene Erstellungszeitpunkte lassen sich ebenfalls nicht zuverlässig wiederherstellen. Ältere Systemzeitpunkte können aus unterschiedlichen bisherigen Server- und Datenbankeinstellungen stammen und werden nicht pauschal nachträglich verschoben.

Prüfen Sie ausserdem [im Voraus erfasste Daueraufträge]({{% relref "/transaction/standingorder" %}}), bei denen der nächste Termin noch fehlt.
