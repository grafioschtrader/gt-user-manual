---
title: "Import Vorlagengruppe"
date: 2026-12-29T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---
Die meisten Handelsplattformen bieten eine Exportfunktion von Transaktionen. Das Resultat dieses Exports kann möglicherweise in GT importiert werden. Da jede Handelsplattform ihre eigenes Design der **Dokumente** implementiert, muss in GT jeweils entsprechend dieser Dokumente eine oder mehrere **Importvorlage** erstellt werden. GT kann die zwei Dokumenttypen **PDF** und **CSV** verarbeiten.

{{% callout note %}}
Das Ziel von GT mit diesen Importvorlagen ist eine möglichst hohe Generalisierung des Transaktionsimports. Damit werden viele spezifische Implementierung pro Handelsplattform vermieden. Zudem führt eine Dokumentänderung der Handelsplattform nur in wenigen Fällen zu einem Update von GT, was dem Benutzer und Softwareentwickler sehr dienlich ist.
{{% /callout %}}

{{% callout style="info" title="Vorlagengruppe «Grafioschtrader»" %}}
Nebst den Vorlagengruppen für Handelsplattformen gibt es eine **einzigartige**, mit GT mitgelieferte Vorlagengruppe «**Grafioschtrader**». Sie enthält die Vorlagen, um die eigenen Exporte von GT, den CSV-Export der Transaktionen und die Transaktionsbelege, wieder einzulesen. Diese Vorlagengruppe sollte weder bearbeitet noch ein zweites Mal angelegt werden, siehe [Grafioschtrader-Import](../../tenantportfolio/securityaccounts/transactionimport/grafioschtrader/). Damit die Klienten sie benutzen können, muss ein **Administrator** sie einmalig dafür bestimmen: Vorlagengruppe auswählen und im Kontextmenü **Als Grafioschtrader-Vorlagengruppe verwenden** wählen. Diese Wahl gilt für die ganze Installation; der einzelne Klient entscheidet danach nur noch selbst, ob er die Vorlagen benutzen möchte, siehe [Klient](../../tenantportfolio/client/).
{{% /callout %}}
## Zweck der Import Vorlagengruppe
Für eine Handelsplattform kann es eine oder mehrere Importvorlagen geben, daher werden diese in einer **Vorlagengruppe** gehalten.

## Eigenschaften Vorlagengruppe
- **Name Vorlagengruppe**: Name der Vorlagengruppe.
- **Transaktion Implementierung**: In einigen Fällen benötigt die Verarbeitung der **PDF/CSV Dokumente** eine **spezielle Transaktionsimport Implementierung** im **Back-End**. Meistens genügt die allgemeine in GT implementierte Importfunktion mit den entsprechenden Importvorlagen für die Verarbeitung der Transaktionsdokumente einer Handelsplattform. In allen anderen Fällen muss in GT eine Importfunktion implementiert werden.

## Erstellen und bearbeiten Vorlagengruppe
Eine **Import Vorlagengruppe** wird im Hauptbereich in der Ansicht "**Import Vorlagengruppe**" erstellt, bearbeitet und gelöscht.
- **Löschen Import Vorlagengruppe**: Dieser Menüpunkt wird erst aktiv, wenn keine Importvorlagen dieser Vorlagengruppe existiert.

## Rechte an den Importvorlagen
Die Rechte an einer Importvorlage hängen an ihrer **Vorlagengruppe**, denn jede Vorlage wirkt auf alle Importe dieser Gruppe. Wer die Vorlagengruppe erstellt hat, darf darin Importvorlagen erstellen, bearbeiten, hochladen und löschen. **Administratoren** und **privilegierte Benutzer** dürfen das in jeder Vorlagengruppe. Wer eine einzelne Vorlage erstellt hat, spielt keine Rolle.

In der Vorlagengruppe eines anderen Benutzers entsteht beim Speichern ein **Datenänderungswunsch**. Das gilt auch für eine **neue** Importvorlage: Sie erscheint erst in der Tabelle und wird erst beim Import verwendet, wenn der Besitzer der Vorlagengruppe, ein Administrator oder ein privilegierter Benutzer den Wunsch angenommen hat. Der Empfänger kann die Vorlage vor dem Annehmen anpassen. Löschen können Sie eine Importvorlage in einer fremden Vorlagengruppe nicht.

{{% callout style="tip" title="Ohne Zustimmung arbeiten" %}}
Erstellen Sie eine eigene Vorlagengruppe, wenn Sie Importvorlagen ohne Zustimmung erstellen und ausprobieren möchten. Damit der Import sie verwendet, muss der **Handelsplattform-Plan** Ihres Depots auf diese Vorlagengruppe verweisen.
{{% /callout %}}

## Funktionen auf markierte Ansicht Import Vorlagengruppe
Es gibt zusätzliche Funktionalität nebst dem Bearbeiten der Vorlagengruppe. Diese Funktionen sind unterstützend beim Erstellen von Importvorlagen.
{{< youtube DXVgkHk1qc4 >}}

### Export und Import von Importvorlagen
Die **Importvorlagen** können exportiert bzw. importiert werden. Für den Austausch der Importvorlagen ist das Projekt [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) auf **GitHub** gedacht. Dort finden Sie möglicherweise die Importvorlagen für Ihre Handelsplattform. Falls Sie Ihre selbst erstellten Importvorlagen der Öffentlichkeit zur Verfügung stellen wollen, können Sie diese exportieren und in dieses Projekt einbringen.

{{% callout style="info" title="Dateiname und Einzigartigkeit" %}}
Die Eigenschaften Kategorie, Sprache, Vorlage, Dokumentart und Gültig ab werden für den Export und Import von Importvorlagen verwendet. Die Kombination dieser vier Eigenschaften ist einzigartig. Ausserdem wird der Dateiname einer Importvorlage aus diesen Eigenschaften generiert.
{{% /callout %}}

Ziehen Sie Dateien auf die Fläche **Vorlage-Dateien hier ablegen**, meldet GT danach für jede Datei genau ein Ergebnis:
- **Erfolgreich erstellt** und **Erfolgreich aktualisiert** kommen nur in Vorlagengruppen vor, die Sie bearbeiten dürfen. Diese Vorlagen sind gespeichert.
- **Datenänderungswünsche für neue Vorlagen** und **Datenänderungswünsche für bestehende Vorlagen** entstehen in der Vorlagengruppe eines anderen Benutzers. Als Begründung trägt GT den Dateinamen ein.
- **Unverändert** heisst, dass die Vorlage in GT bereits denselben Inhalt hat oder dass Sie denselben Datenänderungswunsch schon gestellt haben. GT speichert dann nichts.
- **Fehler in Dateinamen** und **Fehler im Inhalt** zählen die ausgelassenen Dateien. Die übrigen werden trotzdem verarbeitet.

Für Benutzer mit Limits zählt jede gespeicherte Vorlage und jeder Datenänderungswunsch zum Tageslimit. Ist es ausgeschöpft, bricht das Hochladen mit einer Meldung ab, und die bereits verarbeiteten Dateien bleiben gespeichert. Laden Sie am nächsten Tag einfach alle Dateien nochmals hoch: Die erledigten gelten dann als unverändert und zählen nicht zum Limit.

### Mitgelieferte Importvorlagen aktualisieren
Die Importvorlagen der Handelsplattformen, die GT bei einer Neuinstallation mitliefert, haben den Stand vom 1. Mai 2021. Ein Update von GT ändert sie nicht. Neuere Fassungen übernehmen Sie als Administrator selbst:
1. Laden Sie das Projekt [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) als ZIP-Datei herunter und entpacken Sie es. Jede Handelsplattform hat einen eigenen Ordner, darin liegen die Vorlagen im Unterordner `template` oder `templates`.
2. Wählen Sie in GT unter **Import Vorlagengruppe** die Gruppe Ihrer Handelsplattform. Fehlt sie, erstellen Sie die Gruppe zuerst.
3. Ziehen Sie die Dateien mit der Endung `.tmpl` auf die Fläche **Vorlage-Dateien hier ablegen**. Markieren Sie dazu die Dateien selbst und nicht den Ordner, und lassen Sie die Dateinamen unverändert.

GT meldet danach, wie viele Vorlagen erstellt und aktualisiert wurden und wie viele unverändert sind. Stimmen Kategorie, Dokumentart, Gültig ab und Sprache mit einer bestehenden Vorlage überein, wird diese überschrieben. Alle übrigen Vorlagen der Gruppe bleiben erhalten, auch wenn es sie im Projekt nicht mehr gibt.
{{% callout warning %}}
Haben Sie eine mitgelieferte Vorlage selbst angepasst, geht Ihre Änderung beim Überschreiben verloren. Exportieren Sie Ihre Importvorlagen deshalb vorher.
{{% /callout %}}

### Transformiere PDF nach Text
Diese Funktion erlaubt die Transformation eines PDF-Dokuments nach Text, damit dies für weitere Funktionen benutzt werden kann.
{{% callout warning %}}
Die Transformation des PDF Dokumentes nach Text erfolgt im **Back-End**. Falls Sie Bedenken bezüglich des Datenschutz Ihrer genutzten GT-Instanz haben, sollten Sie diese Funktion möglicherweise nicht anwenden.
{{% /callout %}}

### Erstellen und bearbeiten Importvorlage
- Erstellen einer **Importvorlage** über das **Kontextmenü**.
- Bearbeiten einer **Importvorlage** über das **Kontextmenü** bei **selektierter Importvorlage**.
- Löschen einer **Importvorlage** über das **Kontextmenü** bei **selektierter Importvorlage**.

### Was GT beim Speichern prüft
GT speichert eine Importvorlage nur, wenn sie funktionieren kann, und nennt sonst den Fehler. Das gilt im Dialog und beim Hochladen. Abgelehnt wird eine Vorlage zum Beispiel, wenn ein Feldname oder eine Konfiguration unbekannt ist, wenn eine Transaktionsart, ein Datumsformat oder ein regulärer Ausdruck ungültig ist, oder wenn in einer PDF-Vorlage ein obligatorisches Feld fehlt: Datum, Transaktionsart, Kontowährung und Totalbetrag. Diese Felder dürfen auch nicht als optional gekennzeichnet sein.

Bereits gespeicherte Vorlagen, die gegen eine dieser Regeln verstossen, aber trotzdem Belege lesen, bleiben im Einsatz. Beim nächsten Bearbeiten müssen Sie den Fehler beheben. Eine PDF-Vorlage, die sich gar nicht ausführen lässt, lässt der Import aus.

### Prüfe Importvorlagen mit PDF als Text
Mit dieser Funktion kann einer mit der Funktion "**Transformiere PDF nach Text**" erstellter Text auf korrekte Erkennung geprüft werden. Dabei gibt es zwei grundsätzlich verschiedene Resultate:
- **Dokument erkannt**: Der Text bzw. das Dokument wurde erkannt, d.h. es konnte eine Importvorlage gefunden werden, dessen obligatorischen Felder mit einem Feldwert besetzt wurden. 
- **Dokument nicht erkannt**: Es gibt eine tabellarische Ansicht mit allen **Importvorlagen** der **Vorlagengruppe**. Dabei erfolgt die Anzeige mit dem letzten erfolgreich erkannten **Feld** pro **Importvorlage**.

Fehlt im Beleg die Stückzahl oder der Totalbetrag, zeigt GT keinen berechneten Betrag an. Ein Text darf höchstens 20 000 Zeichen lang sein.

## Eigenschaften und Tabellenspalten
Die Eigenschaft "PDF/CSV Vorlage" ist mit Abstand das komplizierteste Eingabefeld in GT und wird im Kapitel [Import Transaktion Vorlage](./createimptranstemplate/) ausführlich beschrieben. Die Eigenschaft **Zweck der Vorlage** ist ein freier Text der den Zweck der Vorlage für den **Benutzer** beschreibt. Die anderen vier Eigenschaften müssen einzigartig pro **Vorlagengruppe** sein, da sie den  Schlüssel beim **Import** einer **Importvorlage** bilden. Bei deckungsgleichen Eigenschaftswerten wird die bestehende Vorlage überschrieben andernfalls entsteht eine neue Importvorlage.
- **Kategorie**: Die Kategorie beschreibt den Zweck der Importvorlage am besten für das **System**.
- **Dokumentart**: Diese Angabe definiert, ob es sich um eine Vorlage für CSV- oder PDF-Dokumente handelt.
- **Gültig ab**: Der erste Tag, ab dem die Handelsplattform dieses Dokumentendesign verwendet. Das Datum entscheidet nur, wenn mehrere PDF-Vorlagen zum gleichen Beleg passen: GT nimmt dann die jüngste, die am Tag des Belegs schon gültig ist. Passt nur eine Vorlage, verwendet GT sie unabhängig vom Datum. Ändert die Handelsplattform ihr Design, behalten Sie die alte Vorlage und erstellen eine neue mit dem neuen Datum.
- **Sprache Vorlage:** Es ist die Sprache der Vorlage. Die Importvorlagen arbeitet mit Ankerpunkten und diese fixieren sich oftmals an **statischen Texten** des **Dokumentes**.

## Vorgehen beim Erstellen einer PDF-Importvorlage
Haben Sie einen KI-Assistenten mit GT verbunden, kann er die Vorlage für Sie entwerfen und prüfen, siehe [Importvorlage mit einem Assistenten erstellen]({{% relref "/intro/settings/ai/assistant#importvorlage-mit-einem-assistenten-erstellen" %}}). Von Hand gehen Sie wie folgt vor.

Falls schon **Importvorlagen** in der **Vorlagengruppe** vorhanden sind, sollte zuvor geprüft werden, ob nicht eine bestehende Importvorlage generalisiert werden kann. Oftmals sind PDF Dokumente von Kauf und Verkauf der Instrumente sehr ähnlich und können mit einer einzelnen **Importvorlage** abgehandelt werden. Eine Importvorlage kann interaktiv wie folgt erstellt werden:
1. Zweifache Anmeldung an GT. Die einte (**S1**) Sitzung für die Erstellung der Importvorlage und die zweite (**S2**) für die Überprüfung dieser. Danach in beiden Sitzungen die Ansicht **Import Vorlagengruppe** ansteuern.
2. **S1/S2**: Die entsprechende Vorlagengruppe auswählen oder in einer der Sitzungen die Vorlagengruppe erstellen. In der jeweils anderen Sitzung wird mit einem erneuten ansteuern der **Import Vorlagengruppe** das Laden der eben erstellen Vorlagengruppe erzwungen.
3. **S1**: Das zu verarbeitende **PDF-Dokument** mit der Funktion "**Transformiere PDF nach Text**" in Text umwandeln.
4. **S2**: Die Funktion "**Prüfe Vorlagen mit PDF als Text**" auslösen und das als Text vorliegende Dokument in das Eingabefeld "**PDF Form als Text**" kopieren.
   - Falls Sie die Importvorlage veröffentlichen wollen, sollten zusätzlich bestimmte Textausschnitte im transformierten Text anonymisiert werden. Dazu gehören sicherlich die Anschrift und irgendwelche Nummern oder Text die Ihr Konto und/oder Depot referenzieren.
5. **S1**: Funktion "**Erstellen Importvorlage**" auslösen und das als Text vorliegende Dokument in das Eingabefeld "**PDF/CSV Vorlage**" des Dialoges kopieren.
6. **S1**: Die Eingabefelder **Kategorie** usw. wie oben beschrieben ausfüllen.
7. **S1**: Im Text des Eingabefeldes **PDF/CSV Vorlage** die auszulesenden Werte mit den entsprechenden Felder ersetzen, siehe dazu [Import Transaktion Vorlage](./createimptranstemplate/).
8. **S1**: Importvorlage speichern.
9. **S2**: Schaltfläche "**Prüfe Vorlagen mit PDF als Text**" betätigen. Gemäss dem Resultat muss in S1 die Importvorlage erneut bearbeitet werden, dazu die **Schritte 7-9** wiederholen.
{{< youtube YB8ZcY35tY4 >}}

### Die Importvorlage veröffentlichen
Sie können GT helfen, indem Sie Ihre erstellten Importvorlage über das Projekt GitHub [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) veröffentlichen. Beispielsweise folgen Sie den Instruktionen von ["Send us your PDF or CSV documents with or without import templates"](https://github.com/grafioschtrader/gt-import-transaction-template).
{{< youtube MhRXGeNBe1A >}}
