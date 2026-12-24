---
title: "taskjobs-users"
date: 2026-11-30T12:00:00+01:00
headless: true
---
## Benutzer und Nachrichten {#USERS}
### 15 - Nicht abgeschlossene Benutzer-Registrierungen bereinigen {#JOB15}
Bei der Benutzerregistrierung wird ein Verifizierungstoken erstellt. Dieses muss in einem weiteren Schritt vom zukünftigen Benutzer per E-Mail bestätigt werden. Wird diese Verifizierung nicht erfolgreich durchgeführt, wird der Benutzer und das Verifizierungstoken gelöscht.

### 16 - Abgelaufene Zugriffstoken löschen {#JOB16}
Diese Aufgabe räumt die Zugänge der [KI-Assistenten]({{% relref "/intro/settings/aiassistant" %}}) auf. Sie löscht persönliche Zugriffstoken 30 Tage nach ihrem Ablauf. Bis dahin sieht der Benutzer ein abgelaufenes Token noch im Dialog und kann erkennen, warum ein Assistent nicht mehr funktioniert. Zudem entfernt sie widerrufene und beendete Berechtigungen von Anwendungen, die sich per OAuth angemeldet haben, samt deren Zugriffen. Die Aufgabe wird vom System einmal täglich erstellt, standardmässig um 23:40 Uhr (UTC).

### 29 - Rollen-Nachrichten löschen, die von allen Empfängern gelöscht wurden {#JOB29}
Eine an eine Benutzerrolle gerichtete Nachricht wird nicht entfernt, wenn ein einzelnes Mitglied sie löscht; sie wird für dieses Mitglied lediglich ausgeblendet, bleibt aber für die übrigen Mitglieder der Benutzerrolle sichtbar. Diese Aufgabe entfernt ein solches Rollen-Nachrichtenthema endgültig, sobald jedes Mitglied der angesprochenen Benutzerrolle es gelöscht hat. Direkt zwischen zwei Benutzern ausgetauschte Nachrichten werden sofort entfernt und sind von dieser Aufgabe daher nicht betroffen. Die Aufgabe wird einmal täglich ausgeführt, standardmässig am späten Abend (UTC).
