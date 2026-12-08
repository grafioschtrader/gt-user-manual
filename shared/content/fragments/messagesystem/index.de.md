---
title: "messagesystem"
date: 2026-12-07T12:00:00+01:00
headless: true
---
## Nachrichtensystem 
Mit der Datenänderungsanfrage kann bereits ein gezielter Vorschlag zur Verbesserung der Datenqualität für eine einzelne Entität gemacht werden. Andererseits kann es auch Probleme geben, die nicht mit einer einzelnen Entität zusammenhängen. Daher muss es möglich sein, dass der **Benutzer** mit einer der **privilegierten Benutzerrollen** kommunizieren kann. Darüber hinaus kann das **System** auch bestimmte **Überprüfungen der Daten** durchführen und den Benutzer auf eventuell fehlende Einträge hinweisen. Schliesslich muss der **Administrator** in der Lage sein, eine **Nachricht an alle** zu senden. Beispielsweise um eine Wartungsunterbrechung anzukündigen. Dies sind die Hauptgründe, warum {{< app short >}} ein Nachrichtensystem implementiert.

#### Nachricht Benutzer <--> Benutzer
Nur ein Benutzer der Benutzerrolle Administrator kann eine **Anfangsnachricht** direkt einen anderen Benutzer senden. Indirekt funktioniert dies auch für alle anderen Benutzer, indem dieser eine Nachricht aus einem bestimmten **Kontext** heraus erstellen. {{% product gt %}}Beispielsweise kann an den Ersteller eines bestimmten Wertpapiers eine Nachricht geschickt werden.{{% /product %}} Wie in diesem Fall dargelegt, wird der Empfänger nicht direkt ausgewählt, sondern aus dem Kontext ermittelt.

Um einem Missbrauch des Nachrichtensystems vorzubeugen — beispielsweise dem direkten Versand von Nachrichten über die Programmierschnittstelle unter Umgehung der Benutzeroberfläche — prüft das System bei einer solchen Kontextnachricht, ob der Empfänger tatsächlich der **Ersteller** des referenzierten Instruments ist und ob sich dieses Instrument in einer der **Watchlisten des Absenders** befindet. Nachrichten, welche diese Bedingungen nicht erfüllen, werden abgewiesen. Innerhalb eines bestehenden Nachrichtenthemas können zudem nur die daran beteiligten Benutzer antworten. Benutzer der Benutzerrolle **Administrator** unterliegen dieser Kontexteinschränkung nicht.

Als zusätzlichen Schutz vor Missbrauch ist die Anzahl der Nachrichten, die ein Benutzer der Rolle **Limits** pro Tag versenden darf, begrenzt. Der Administrator steuert dies in der Ansicht [Limite Informationsklasse]({{% relref "/admindata/entitylimit" %}}) über die Limite **Nachricht** der Limitenart **Änderungen pro Tag** (Standardwert 200). Für Benutzer mit privilegierten Rollen (Administrator oder ohne Limits) ist von Beginn weg keine solche Limite erfasst, womit sie unbeschränkt sind; der Administrator kann bei Bedarf jederzeit eine solche Limite anlegen.

#### Nachricht Benutzer <--> privilegierte Benutzerrolle
Eine indirekte Kommunikation zwischen zwei Benutzern findet bereits durch das Anbringen einer Datenänderungsanfrage statt. Andererseits kann es sein, dass der Benutzer unabhängig von einer Änderung einer Entität eine Anfrage an eine bestimmte Benutzerrolle richten möchte. 

#### Systemnachricht --> Benutzer
{{< app short >}} führt in regelmässigen Abständen einige **Überwachungsfunktionen** für private und gemeinsam genutzte Daten durch. In den meisten Fällen wird die Vollständigkeit der Daten überprüft und im Falle einer Unvollständigkeit kann eine Benutzerinteraktion diesen eventuellen Mangel beheben. Daher erstellt das System eine Nachricht und übermittelt diese an den entsprechenden Benutzer oder an die zuständige Benutzerrolle.

### Nachricht/en
Die Nachrichten werden in einer **Hierarchietabelle** dargestellt, wobei das Hauptelement die **Anfangsnachricht** eines **Nachrichtenthemas** darstellen und die **Unterelemente** den folgenden Nachrichtenaustausch enthalten. 
- Für die einfachere Identifizierung wird ein **Nachrichtenthema** mit **Unterelementen** auf der **Anfangsnachricht** farblich hervorgehoben.

#### Eigenschaften und Tabellenspalten
Die meisten Eigenschaften sind selbsterklärend und werden daher nicht weiter erläutert, zudem ist bei gewissen Eigenschaften eine Quickinfo vorhanden.
- **Anzahl der Antworten**: Eine **Anfangsnachricht** wird üblicherweise an eine Benutzerrolle geschickt. Diese kann privat beantwortet werden und ist somit für die anderen Benutzer dieser Benutzerrolle unsichtbar. Aus diesem Grund wird die Anzahl der Antworten angezeigt, damit eventuelle **unnötige Beantwortungen** vermieden werden.

#### Nachrichtenthema eines Benutzers
Oben wurde beschrieben, wie ein Nachrichtenthema von einem Benutzer erstellt werden kann. Die Nachrichten in einem solchen Nachrichtenthema sind privat und es handelt sich um eine Kommunikation zwischen zwei Benutzern.

#### Nachrichtenthema einer Benutzerrolle
In der Ansicht **Nachricht** können **Anfangsnachrichten** nur an eine **Benutzerrolle** gesendet werden. Alle Nachrichten eines solchen **Nachrichtenthemas** sind für alle Benutzer der angesprochenen Benutzerrolle sichtbar. Allerdings kann in einem solchen Nachrichtenthema auch privat geantwortet werden, also unsichtbar für die anderen Benutzer der Benutzerrolle. Dies ist der Hauptgrund für die Existenz der Tabellenspalte “**Anzahl der Antworten**”. Ein solches Rollen-Nachrichtenthema wird erst dann endgültig entfernt, wenn jedes Mitglied der Benutzerrolle es gelöscht hat; diese Bereinigung übernimmt eine tägliche [Hintergrundaufgabe]({{% relref "/admindata/taskdatachangemonitor/taskdescription/#JOB29" %}}).

#### Nachrichtenthema durch Systemnachricht an Benutzers
Auf Nachrichten des Systems sollte reagiert und die mögliche Aktion durchgeführt werden. Es besteht die Möglichkeit, die Systemnachricht an eine bestimmte Benutzerrolle zu **beantworten**. Dies kann verwendet werden, wenn der Empfänger nicht in der Lage ist, das in der Systemnachricht beschriebene Problem selbst zu lösen.

### Einstellung Nachrichten {#messagesettings}
Hier wird die Zuordnung zwischen **Nachrichtentyp** und **Kommunikationskanal** vorgenommen. Zurzeit unterstützt {{< app short >}} die zwei Kommunikationskanäle **{{< app short >}} Nachricht** und **E-Mail**. Werden keine individuellen Einstellungen durch den Benutzer vorgenommen, gelten die Standardeinstellungen. Nur die Benutzerrolle »Administrator« hat die Möglichkeit, die Nachricht an einen anderen Benutzer weiterzuleiten.
- Eine Nachricht, die an mehrere Benutzer versendet wird, wird standardmässig als **{{< app short >}} Nachricht** zugestellt; zusätzlich kann der Benutzer einstellen, ob er auch eine **E-Mail** erhalten will. Bei der Ankündigung des Administrators an alle kann der Benutzer stattdessen **nur E-Mail** wählen — in diesem Fall wird die Ankündigung nicht als {{< app short >}} Nachricht angezeigt (siehe Warnung unten).

{{% callout warning %}}
Setzt ein Benutzer den Kanal für **Ankündigung an alle durch den Administrator** auf **nur E-Mail**, wird die Ankündigung nicht mehr als {{< app short >}} Nachricht in seinem Posteingang angezeigt. Da {{< app short >}} keine eingehenden E-Mails empfängt, kann ein solcher Benutzer auf diese Ankündigung **nicht antworten**. Wählen Sie »nur E-Mail« nur dann, wenn keine Antwort erwartet wird.
{{% /callout %}}

Mit der Spalte **Push** erscheint eine Nachricht zusätzlich als Mitteilung auf den Telefonen und Tablets, die Sie für Push-Benachrichtigungen registriert haben{{% product gt %}}, siehe {{% optref "/intro/settings/pushnotification" "Push-Benachrichtigungen" %}}{{% /product %}}. Bearbeiten lässt sich die Spalte nur bei den Nachrichtentypen, die gepusht werden dürfen: den Ankündigungen und persönlichen Nachrichten des Administrators sowie den Systemnachrichten an Benutzer und Administrator. Dort ist Push zuerst ausgeschaltet. Nachrichten zwischen Benutzern und Änderungsvorschläge für gemeinsame Daten werden nie gepusht. Ein Gerät, das nicht den vollständigen Text zeigt, meldet nur «Neue Nachricht», weil Nachrichten private Inhalte enthalten können. Wird eine Nachricht an einen anderen Administrator weitergeleitet, erhält dieser die Push-Benachrichtigung auf seinen Geräten und nicht der ursprüngliche Empfänger. Eine Push-Benachrichtigung zu einer Nachricht wird nur einmal versucht; die Nachricht selbst hängt nicht von ihr ab. {{% product gt %}}Für **Algo-Alarm ausgelöst** ist Push von Anfang an eingeschaltet. Dort können Sie zudem **Keine Nachricht** wählen, um Alarme nur als Push-Benachrichtigung zu erhalten. **Keine Nachricht** zusammen mit ausgeschaltetem Push weist GT ab, weil der Alarm Sie sonst auf keinem Kanal erreichen würde.{{% /product %}}

An den Administrator gerichtete Anfragen — in der Praxis die Anfrage **Sperrung Benutzer Fremddaten/Anfragelimit** eines gesperrten Benutzers — gelangen an den [Hauptadministrator]({{% relref "/intro/userrights#hauptadmin" %}}), also an die Person, deren E-Mail Adresse in `application.properties` unter `g.main.user.admin.mail` festgelegt ist, und nicht an jeden Administrator. Teilen sich mehrere Personen die Benutzerrolle **Administrator**, so kann der Hauptadministrator eine solche Anfrage an einen anderen Administrator weitergeben, um die Arbeit untereinander aufzuteilen oder um seine eigene Abwesenheit, beispielsweise während der Ferien, zu überbrücken. Der andere Administrator wird über ein Auswahlmenü gewählt, das die übrigen Administratoren mit ihrem Spitznamen auflistet; bleibt die Auswahl leer, verbleibt die Anfrage beim Hauptadministrator.

{{% callout info %}}
Um eine endlose Weiterleitung zu verhindern, lässt {{< app short >}} keine Weiterleitung zu, die einen Zyklus bilden würde — beispielsweise leitet Administrator A an Administrator B weiter, während B bereits an A zurückleitet, oder ein Administrator leitet an sich selbst weiter. Eine solche Einstellung wird abgewiesen.
{{% /callout %}}

| Von             | An             | Nachrichtentyp                                                                                                                                                                       | Standard Kanal          |
|-----------------|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
| Benutzer        | Benutzer       | **Allgemeine Kommunikation von Nutzer zu Nutzer**: Eine direkte Nachricht zwischen zwei Benutzern. Nur ein Administrator kann eine solche Nachricht direkt beginnen; andere Benutzer erreichen einen Empfänger aus einem Kontext heraus. | {{< app short >}} Nachricht            |
| System          | Benutzer       | **Halten einer nicht aktiven Position**: Ein Instrument hat die Eigenschaft "Aktiv bis oder Fälligkeitstag", falls ein solches Instrument nach diesem Datum gehalten wird.           | {{< app short >}} Nachricht            |
| System          | Benutzer       | **Mögliche fehlende Zinsen/Dividenden**: {{< app short >}} versucht, mögliche fehlende Eintragungen bezüglich Zins oder Dividende zu ermitteln. Dieser Algorithmus erzeugt leider auch Fehlwarnungen. | {{< app short >}} Nachricht            |
| System          | Benutzer       | **Änderungsvorschlag für gemeinsame Daten**: Der Eigentümer gemeinsam genutzter Daten wird darüber informiert, dass eine Änderung an diesen Daten vorgeschlagen wurde.              | {{< app short >}} Nachricht            |
| Benutzer/System | Administrator  | **Sperrung Benutzer Fremddaten/Anfragelimit**: Der gesperrte Benutzer möchte zurück in {{< app short >}}. Dies ist auch bei den Benutzereinstellungen sichtbar.                                    | -                       |
| System          | Administrator  | **Mögliche Fehlfunktion Datenlieferanten historisch**: {{< app short >}} informiert den Hauptadministrator, dass eine Datenquelle für historische Kurse möglicherweise nicht mehr funktioniert.    | {{< app short >}} Nachricht            |
| System          | Administrator  | **Bestandstabellen weichen von den Transaktionen ab**: Die tägliche Prüfung der [Hintergrundaufgabe]({{% relref "/admindata/taskdatachangemonitor/taskdescription/#JOB54" %}}) hat Bestandseinträge gefunden, die nicht zu den Transaktionen passen. Als einziger Nachrichtentyp kann dieser auch ganz abgeschaltet werden, damit eine bereits bekannte Abweichung nicht täglich erneut gemeldet wird. | {{< app short >}} Nachricht            |
| Administrator   | Jeder Benutzer | **Bekanntmachung an alle durch Administrator**: Nur dieser hat die Möglichkeit, eine Nachricht an alle zu senden.                                                                    | {{< app short >}} Nachricht und E-Mail |
| Administrator   | Benutzer       | **Persönliche Nachricht vom Administrator**: Damit kann sich der Administrator direkt mit einem Benutzer unterhalten.      | {{< app short >}} Nachricht und E-Mail |
