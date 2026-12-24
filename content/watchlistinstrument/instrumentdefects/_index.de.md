---
title: "Instrumentdefekte"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 6
archetype: "default"
---
Datenanbieter verschwinden, ändern ihre Adressen oder sperren automatische Abfragen. Ein Instrument erhält dann keine Kurse, Dividenden oder Splits mehr, ohne dass dies sofort auffällt. Der Reiter **Instrumentdefekte** sammelt solche Instrumente an einer Stelle. Sie erreichen ihn, indem Sie im Navigationsbaum **Watchlist - Korrelationsmatrix / Defekte** wählen und dort den Reiter **Instrumentdefekte** öffnen.

## Welche Defekte GT anzeigt
Die Tabelle zeigt pro Instrument eine Zeile und darunter jeden Defekt des Instruments. Folgende Ursachen gibt es:
- **Konnektor entfernt**: GT hat mit einem Update einen Konnektor entfernt, den das Instrument verwendet hat. Unter **Währung / alter Wert** und **Alte URL-Erweiterung** sehen Sie den bisherigen Konnektor und seine URL-Erweiterung. Mit Version 0.41.0 betrifft dies den entfernten Konnektor von onvista für historische Kurse.
- **Dividendenkonnektor fehlt**: Der Dividendenkalender meldet für das Wertpapier ein Ex-Datum, aber es hat keinen Dividenden Konnektor. Sie erhalten dazu weiterhin auch die bisherige Nachricht.
- **Produktlink defekt**: Der Emittent eines Fonds findet das Produkt unter dem eingetragenen **Produkt Hyperlink** nicht mehr, siehe [Sektorzuordnung des Wertpapiers]({{% relref "/watchlistinstrument/sectorpanel#produktlink-den-der-emittent-nicht-mehr-kennt" %}}).
- **Retry-Grenze erreicht**: Ein Konnektor ist so oft gescheitert, dass GT ihn für dieses Instrument nicht mehr abfragt. Die Spalte **Wiederholungen** zeigt den Zähler.
- **Konnektor nicht verfügbar**: Das Instrument verweist auf einen Konnektor, den diese Installation nicht anbietet, etwa weil er ausgeschaltet ist oder einen API-Schlüssel braucht.
- **Kurse veraltet**: Der historische Konnektor meldet keinen Fehler, hat aber seit mehr als 30 Tagen keinen neuen Kurs geliefert. Der Administrator ändert diese Frist mit der globalen Einstellung `gt.defect.stale.days`; der Wert 0 schaltet die Ursache aus. Für nicht investierbare Indizes gilt die dreifache Frist, weil manche nur monatlich einen Wert haben.

Die ersten drei Ursachen hält GT fest, sobald ein Update oder ein Hintergrundjob sie feststellt. **Retry-Grenze erreicht**, **Konnektor nicht verfügbar** und **Kurse veraltet** ermittelt GT bei jedem Öffnen des Reiters aus dem aktuellen Zustand des Instruments. Pro Instrument und Feld erscheint immer nur ein Defekt. Bei den Kursdaten zeigt **Zuletzt erfolgreich**, bis wann das Feld noch funktioniert hat: beim historischen Konnektor das Datum des neuesten Kurses, den ein Konnektor geladen hat, beim Intraday Konnektor der Tag der letzten Aktualisierung. Aufgefüllte, berechnete oder von Hand erfasste Kurse zählen nicht.

Sie sehen alle defekten öffentlichen Instrumente und die privaten Wertpapiere Ihres eigenen Mandanten. Instrumente, die als [Instrument ohne Kursdaten]({{% relref "/basedata/bankruptsecurity" %}}) erfasst sind, und Wertpapiere, deren Handel vor heute endete, erscheinen nicht.

Die Tabelle ist breiter als die meisten Fenster und lässt sich waagrecht scrollen. Im Menü **Ansicht** öffnen Sie den Dialog **Spalten anzeigen**. Darin blenden Sie jede Spalte ausser **Instrument / Feld** ein oder aus und legen mit **Links fixierte Spalten** fest, ob bis zu vier der vordersten Spalten beim Scrollen stehen bleiben, siehe [Fixierte Kopfzeile und fixierte Spalten]({{% relref "/intro/userinterface/user_setting_ui_controls" %}}#fixierte-kopfzeile-und-fixierte-spalten).

## Defekt beheben
Markieren Sie das Instrument oder einen seiner Defekte und wählen Sie im Kontextmenü **Bearbeiten**. Es öffnet sich der gewohnte Bearbeitungsdialog des Wertpapiers bzw. des Währungspaars. Ersetzen Sie dort den Konnektor, korrigieren Sie die URL-Erweiterung oder den Produkt Hyperlink und speichern Sie. GT setzt dabei den Wiederholungszähler des geänderten Felds zurück. In der Tabelle erscheint danach ein Häkchen unter **Gelöst**, und beim nächsten **Aktualisieren** verschwindet der behobene Defekt.

Ob und bis wann Kurse vorliegen, zeigen **Tagesendkurse als Tabelle** und **Tagesendkurse als Liniengrafik** im unteren Bereich, wie in der Watchlist. Um einen Ersatz zu finden, öffnen Sie aus dem Kontextmenü des markierten Instruments **Hyperlink Handelsplatz**, **Produkt Hyperlink**, **Innertag Daten-Hyperlink** oder **Historische Daten-Hyperlink**. Die beiden Daten-Hyperlinks zeigen, wie der eingestellte Konnektor die Kurse beim Datenanbieter abfragt, gleich wie in der Watchlist. Ein Eintrag ohne Link ist ausgegraut.

Ein Instrument, das jemand anders erstellt hat, können Sie je nach Ihren Rechten nicht direkt ändern. Der Dialog sendet dann einen Änderungsvorschlag an den Ersteller, und GT meldet «Änderungsvorschlag an den Ersteller des Instruments gesendet». Der Defekt bleibt bestehen, bis der Ersteller den Vorschlag annimmt.

Einen festgehaltenen Defekt können Sie mit **Defekt verwerfen** entfernen, ohne das Instrument zu ändern, sofern Sie das Instrument bearbeiten dürfen. Das ist sinnvoll, wenn ein Wertpapier keinen Dividendenkonnektor braucht. Die drei ermittelten Ursachen lassen sich nicht verwerfen, weil sie beim nächsten Öffnen wieder erscheinen würden.

## Unbenutztes Wertpapier löschen
Oft lohnt sich die Reparatur nicht, weil niemand das Wertpapier mehr verwendet. Es steht nur noch in einigen Watchlists, manchmal auch in denen anderer Mandanten, und lässt sich deshalb in keiner einzelnen Watchlist löschen. Ein solches Wertpapier können Sie hier mit **Löschen Instrument...** aus dem Kontextmenü entfernen. Der Eintrag erscheint nur, wenn Sie das Wertpapier bearbeiten dürfen und ausser Watchlists nichts darauf verweist: keine Transaktionen, Wertpapiertransfers oder Daueraufträge, keine ISIN-Änderung, Abspaltung oder Fusion, kein algorithmisches Trading und keine Korrelationsmatrix, kein abgeleitetes Instrument, kein risikofreier Zinssatz, keine Benchmark eines Portfolios, Mandanten oder einer Indikatorspalte, keine Sektordaten eines anderen Wertpapiers und keine Steuerdaten. Währungspaare lassen sich hier nicht löschen.

Nach der üblichen Löschbestätigung fragt GT ein zweites Mal nach, wenn das Wertpapier in Watchlists steht. Die Meldung nennt die Zahl dieser Watchlists und wie viele davon anderen Mandanten gehören, etwa «Das Instrument ist in 3 Watchlist(s) enthalten, davon 1 anderer Mandanten. Beim Löschen wird es aus all diesen Watchlists entfernt. Fortfahren?». Erst nach dieser Bestätigung entfernt GT das Wertpapier aus allen Watchlists, auch aus denen anderer Mandanten, und löscht es zusammen mit seinen Kursen, Dividenden und Splits. Die Zeile verschwindet aus der Tabelle. Hat inzwischen jemand das Wertpapier verwendet, lehnt GT das Löschen ab.

## Handelsplätze mit aktuellen Kursen
Oft fehlen die Kurse, weil ein Wertpapier an seinem Handelsplatz nicht mehr gehandelt wird, an einem anderen aber schon. Klappen Sie dazu einen Defekt des historischen Konnektors oder des Intraday Konnektors auf. GT fragt dann die Consorsbank und onvista, an welchen Handelsplätzen das Wertpapier in seiner Währung Kurse hat. Das geht bei jedem öffentlichen Wertpapier mit gültiger ISIN, auch ohne GTNet und ohne KI. Die beiden Anbieter erhalten nur die ISIN.

| Spalte | Bedeutung |
|---|---|
| **Handelsplatz laut Anbieter** | Name des Handelsplatzes bei der Consorsbank oder bei onvista |
| **Handelsplatz in GT** | Der entsprechende Handelsplatz in GT. Das Feld ist leer, wenn GT ihn nicht zuordnen kann. |
| **Aktuell** | Häkchen beim Handelsplatz, der beim Wertpapier eingetragen ist |
| **Hat noch Kurse** | Häkchen, wenn der letzte Kurs höchstens 30 Tage alt ist |
| **Letzter Kurs am**, **Kurs** | Tag und Höhe des letzten Kurses |
| **Stück in 4 Wochen** | Gehandelte Stückzahl der letzten vier Wochen, soweit der Anbieter sie nennt |

Ein Beispiel ist die Aktie von Osram (DE000LED4000): In Stuttgart stammt der letzte Kurs vom 30.06.2021, in Hamburg gibt es weiterhin Kurse.

Markieren Sie einen Handelsplatz und wählen Sie im Kontextmenü **Übernehmen**. GT probiert die Konnektoren für diesen Handelsplatz aus und öffnet den Bearbeitungsdialog des Wertpapiers mit dem Handelsplatz, den Konnektoren und den URL-Erweiterungen. Das kann einige Sekunden dauern. Liefert kein Konnektor aktuelle historische Kurse, meldet GT dies, und Sie wählen den Konnektor im Dialog selbst. Erst das Speichern ändert das Wertpapier. Danach lädt GT die historischen Kurse vom neuen Handelsplatz.

Der Eintrag ist ausgegraut beim aktuellen Handelsplatz, bei einem ohne aktuelle Kurse und bei einem ohne **Handelsplatz in GT**.

## Korrekturvorschläge aus dem GTNet
Ist Ihre Installation Teil des [GTNet]({{% relref "/admindata/gtnet" %}}) und bietet mindestens eine andere Instanz **Wertpapier-Metadaten** an, lässt sich ein Defekt eines öffentlichen Wertpapiers aufklappen. Das Wertpapier braucht dazu eine Währung sowie eine ISIN oder ein Tickersymbol. Beim ersten Aufklappen fragt GT die anderen Instanzen, mit welchem Konnektor und welcher URL-Erweiterung sie dasselbe Wertpapier laden bzw. welchen Produkt Hyperlink sie verwenden. Die Antwort gilt für alle Defekte dieses Wertpapiers, sodass ein zweiter Defekt keine weitere Anfrage auslöst.

```mermaid
graph TD
    A["Defekt aufklappen"] --> B["Andere GTNet-Instanzen nach dem Wertpapier fragen"]
    B --> C{"Gleiche Währung und gleiche ISIN?"}
    C -- nein --> X["Treffer verwerfen"]
    C -- ja --> D{"Konnektor hier eingeschaltet und für das Wertpapier zulässig?"}
    D -- nein --> X
    D -- ja --> E{"Anders als der defekte Wert und dort nicht an der Retry-Grenze?"}
    E -- nein --> X
    E -- ja --> F["Als Vorschlag mit Quelle anzeigen"]
```

Die Tabelle in der aufgeklappten Zeile zeigt unter **Art der Korrektur**, ob ein Vorschlag einen **Konnektor**, einen **Produkt Hyperlink**, eine **Wertpapieraktion** oder ein früheres **Aktiv bis Datum** betrifft. Daneben stehen die **Quelle**, also die Instanzen, die den Vorschlag verwenden, sowie **Konnektor** und **URL-Erweiterung** bzw. **Produkt Hyperlink**. Verwenden mehrere Instanzen denselben Wert, erscheint er nur einmal mit allen Quellen. Findet sich nichts Brauchbares, steht dort «Keine Korrektur gefunden».

Markieren Sie einen Vorschlag und wählen Sie im Kontextmenü **Übernehmen**. GT öffnet den Bearbeitungsdialog des Wertpapiers mit dem vorgeschlagenen Wert. Prüfen Sie ihn und speichern Sie wie gewohnt. Erst das Speichern ändert das Wertpapier, mit denselben Prüfungen und Rechten wie bei einer Eingabe von Hand.

### Wertpapieraktion oder früheres Ende
Manche Defekte lassen sich mit keinem anderen Konnektor beheben, weil der Emittent das Wertpapier ersetzt hat: Seine ISIN hat geändert, der Fonds ist in einem anderen aufgegangen, ein Teil wurde abgespalten, oder die Firma wurde übernommen. Hat eine andere Instanz dafür eine [ISIN-Änderung]({{% relref "/basedata/securityaction/securityisinrename" %}}), eine Abspaltung oder eine [Fusion mit Barkomponente]({{% relref "/basedata/securityaction/merger" %}}) erfasst, erscheint diese als Vorschlag der Art **Wertpapieraktion**. Die Spalte **Beschreibung** nennt die Art der Aktion, die alte und die neue ISIN bzw. bei einer Abspaltung die gelieferten Wertpapiere und ein Verhältnis, das nicht 1:1 ist. Bei einer Fusion nennt sie den Nachfolger mit seinem Verhältnis, den Barbetrag je alte Aktie mit der Währung der alten Aktie oder beides, etwa «Fusion mit Barkomponente: US83088V1026 → US79466L3024 USD (1250:97) + 26.79 USD». **Datum** zeigt das Aktionsdatum. Eine Aktion, die in Ihrer Installation bereits erfasst ist, schlägt GT nicht vor. Weil ein Wertpapier höchstens eine Fusion hat, schlägt GT keine Fusion mehr vor, sobald Ihre Installation für das Wertpapier eine erfasst hat, auch wenn das Datum abweicht. Eine andere Instanz gibt eine Aktion nur weiter, wenn keines der beteiligten Wertpapiere privat ist.

Hat keine Instanz eine Wertpapieraktion erfasst, das Wertpapier dort aber schon früher beendet, schlägt GT dieses frühere **Aktiv bis Datum** vor. Das geschieht nur, wenn das Datum vor heute und vor dem eigenen **Aktiv bis Datum** liegt.

Beide Arten betreffen das Wertpapier als Ganzes und erscheinen deshalb beim Aufklappen jedes seiner Defekte, zusammen mit den Vorschlägen für das jeweilige Feld.

| Art der Korrektur | Menüeintrag | Wer | Wirkung |
|---|---|---|---|
| **Wertpapieraktion** | **Wertpapieraktion übernehmen** | nur ein Administrator | Öffnet den Dialog **ISIN-Änderung erstellen**, **Abspaltung erfassen** bzw. **Fusion erfassen**, ausgefüllt mit Ihrem Wertpapier, dem Aktionsdatum, dem Verhältnis und der neuen ISIN bzw. den gelieferten Wertpapieren. Bei einer Fusion kommen die Währung des Nachfolgers, der **Barbetrag je alte Aktie** und der **Preis Barausgleich** dazu. Die **Deutsche Steuerbehandlung der Fusion** reist nicht mit, weil jede Installation sie selbst festlegt: Sie steht bei einem Nachfolger auf **Ungeklärt** und bleibt bei einer reinen Barabfindung leer. Der **Kommentar** lautet «GTNet:» mit den Quellen. Kommentare anderer Instanzen werden nicht übermittelt. |
| **Aktiv bis Datum** | **Übernehmen** | wer das Wertpapier bearbeiten darf | Öffnet den Bearbeitungsdialog des Wertpapiers mit dem vorgeschlagenen **Aktiv bis Datum**. Ohne dieses Recht entsteht wie bei den anderen Vorschlägen ein Änderungsvorschlag an den Ersteller. |

Andere Benutzer sehen einen Vorschlag der Art **Wertpapieraktion**, können ihn aber nicht übernehmen, weil nur ein Administrator Wertpapieraktionen erfasst. Melden Sie ihn in diesem Fall Ihrem Administrator. In beiden Fällen ändert erst das Speichern etwas, mit denselben Prüfungen wie bei einer Eingabe von Hand. Danach liest GT die Defekte des Wertpapiers neu und fragt das GTNet erneut, sodass eine übernommene Aktion nicht mehr vorgeschlagen wird. Endet das Wertpapier dadurch vor heute, verschwindet es beim nächsten **Aktualisieren** aus der Tabelle.

Private Wertpapiere verlassen Ihre Installation nie: Für sie fragt GT keine andere Instanz.

## Ende eines abgelösten Wertpapiers
Hat Ihre Installation für ein öffentliches Wertpapier eine ISIN-Änderung oder eine Fusion erfasst, nützt ihm kein anderer Konnektor mehr. Ein Administrator kann einen seiner Defekte deshalb auch ohne GTNet aufklappen und erhält als einzigen Vorschlag ein passendes **Aktiv bis Datum** mit der **Quelle** «Diese Installation». Das vorgeschlagene Datum ist der Tag der Wertpapieraktion oder, falls später, der Tag des letzten gelieferten Kurses oder der letzten Transaktion. GT schlägt nur ein Datum vor heute vor. **Übernehmen** öffnet den Bearbeitungsdialog, und erst das Speichern beendet das Wertpapier.

Der Vorschlag erscheint nur, wenn kein Mandant das Wertpapier mehr hält und keiner es noch erhält, weil er eine frühere Wertpapieraktion derselben Kette nicht angewendet hat. Solange jemand es braucht, unterdrückt GT auch ein früheres Ende, das eine andere Instanz vorschlägt.

## Ursache mit KI abklären
Bleibt offen, warum ein Wertpapier keine Kurse mehr hat, kann ein Administrator ein Sprachmodell im Web danach suchen lassen. Mögliche Gründe sind eine Dekotierung, ein aufgelöster Fonds, eine vorzeitig zurückbezahlte Anleihe, eine Insolvenz oder ein ausgesetzter Handel. Die Suche kostet Geld und gibt Angaben an Dritte weiter. GT startet sie deshalb nie von selbst.

Markieren Sie das Wertpapier und wählen Sie im Kontextmenü **Ursache mit KI abklären...**. Der Eintrag erscheint nur bei einem öffentlichen Wertpapier mit gültiger ISIN, dessen Defekt einen Konnektor betrifft. Er fehlt, wenn ein Nachfolger bereits erfasst ist oder ein offener Hinweis auf eine Wertpapieraktion besteht; dafür gibt es [Mit KI recherchieren]({{% relref "/basedata/securityaction/hints#mit-ki-recherchieren" %}}). Vor dem Start zeigt GT, was der Lauf höchstens kostet, wer ihn bezahlt und welche Angaben die Installation verlassen. Fehlt ein Schlüssel, nennt GT stattdessen den Grund. Die nötigen Schlüssel, die Höchstzahlen und die übermittelten Angaben sind dieselben wie bei **Mit KI recherchieren**, und beide teilen sich die Websuchen pro Tag. Zusätzlich erhält das Sprachmodell die [Handelsplätze mit dem Tag ihres letzten Kurses](#handelsplätze-mit-aktuellen-kursen). So kann es gezielt nach dem Grund suchen, warum der Handel an einem Platz endete. Eine Dekotierung, nach deren Datum das Wertpapier an einem anderen Handelsplatz noch Kurse hat, zeigt GT nicht als Ende des Wertpapiers.

Die Abklärung läuft im Hintergrund und dauert einige Minuten, siehe [Aufgabe 61]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB61" %}}). Die Spalte **KI-Abklärung**, die nur ein Administrator sieht, zeigt ihren Stand und danach das Ergebnis. Sie aktualisiert sich selbst.

```mermaid
graph TD
    A["Ursache mit KI abklären"] --> B{"Was belegen die Quellen?"}
    B -- "Nachfolger oder Abspaltung" --> C["Hinweis auf eine Wertpapieraktion"]
    B -- "Ende des Wertpapiers" --> D{"Braucht es noch ein Mandant?"}
    D -- nein --> E["Ende übernehmen"]
    D -- ja --> F["Als Instrument ohne Kursdaten eintragen"]
    B -- "Insolvenz oder Handel ausgesetzt" --> F
    B -- "Handelslinie entfallen" --> G["Wertpapier bearbeiten"]
    B -- "Wird weiter gehandelt" --> H["Konnektor ersetzen"]
    B -- nichts --> I["Unklar"]
```

Vor der ersten Websuche schaut GT auf der Website nach, zu der der **Produkt Hyperlink** des Wertpapiers führt, auch wenn die Produktseite selbst nicht mehr besteht. Viele Emittenten veröffentlichen dort noch nach Jahren ihre Mitteilungen zu Fusionen und Auflösungen. Ein eingetragener **Produkt Hyperlink** verbessert das Ergebnis deshalb, selbst wenn er veraltet ist. Erklärt die erste Suche nichts, sucht GT ein zweites Mal nur mit dem Namen. Die angezeigten Höchstzahlen gelten für beide Suchen zusammen.

### Das Ergebnis prüfen
Klappen Sie einen Defekt des Wertpapiers auf. GT nennt jedes Ereignis mit seinem Datum und der Art des Datums sowie die Quellen mit Herausgeber, Titel und Link. Darunter stehen die Textstellen zu **Wertpapier**, **Datum** und **Ereignis**, die GT selbst aus der Seite kopiert hat. Ein Ereignis, das keine Quelle belegt, lässt GT weg und nennt nur die Anzahl. Nennt die Quelle das Wertpapier nur mit Ticker oder Name, weist GT darauf hin; prüfen Sie dann besonders, ob dieses Wertpapier gemeint ist. Der Name darf dabei leicht abweichen, etwa wenn ein Fonds den Anbieter gewechselt hat und dessen Name vorne fehlt. Bei einer entfallenen Handelslinie zeigt GT den Handelsplatz laut Quelle neben jenem des Wertpapiers.

Unter **Gelesene Seiten** sehen Sie alle Adressen, die GT gelesen hat. Blieb eine spätere Abklärung ohne Klärung, bleibt das frühere Ergebnis stehen, und GT erwähnt die spätere darunter. **Abklärung verwerfen** entfernt das Ergebnis, die Defekte bleiben.

### Ein Ereignis übernehmen
Je nach Ereignis bietet GT eine Schaltfläche an, die den passenden Dialog ausgefüllt öffnet. Erst Ihr Speichern ändert etwas.

| Schaltfläche | Wann | Wirkung |
|---|---|---|
| **Ende ... übernehmen** | Das Wertpapier ist dekotiert, aufgelöst oder zurückbezahlt, und kein Mandant braucht es mehr. | Öffnet den Bearbeitungsdialog mit dem **Aktiv bis Datum**. Gibt es nach dem Ereignis noch Kurse oder Transaktionen, liegt das Ende entsprechend später. |
| **Als Instrument ohne Kursdaten eintragen** | Ein Mandant hält das Wertpapier noch, oder es ist insolvent oder vom Handel ausgesetzt. | Öffnet den Dialog [Instrument ohne Kursdaten]({{% relref "/basedata/bankruptsecurity" %}}) mit dem Wertpapier, den Daten und einem Kommentar aus Ereignis und Quelle. **Kein Handel seit** bleibt bei einer Insolvenz leer, weil sie den Handel nicht beendet. |
| **Wertpapier bearbeiten** | Nur eine Handelslinie ist entfallen. | Öffnet den Bearbeitungsdialog, damit Sie den Handelsplatz oder den Konnektor ändern. |

Keine Schaltfläche gibt es bei einem Datum in der Zukunft und bei einem ungefähren Datum, ausser bei einer entfallenen Handelslinie. Sie fehlt auch bei einem Ereignis, nach dem das Wertpapier laut einer Quelle weiter gehandelt wird, sofern es keine Insolvenz ist.

Belegt eine Quelle einen Nachfolger oder eine Abspaltung, legt GT einen Hinweis unter [Offene Hinweise]({{% relref "/basedata/securityaction/hints" %}}) an, dort mit der Herkunft **KI-Abklärung eines Defekts**. Die Wertpapieraktion erfassen Sie wie bei jedem anderen Hinweis.

Mitteilungen zu Fusionen nennen den Nachfolger oft nur mit seinem Namen. Der Hinweis zeigt dann diesen Namen anstelle der ISIN und meldet, dass ein Wert fehlt. Auch das Verhältnis fehlt häufig, weil es erst am Tag der Fusion berechnet wird. Ergänzen Sie beides vor dem Erfassen aus einer anderen Quelle, etwa aus der Abrechnung Ihrer Bank.

## Einschränkungen
- Ein Instrument, für das noch nie ein Konnektor einen Kurs geliefert hat, gilt nicht als veraltet.
- Ein selten gehandeltes Wertpapier kann vorübergehend mit **Kurse veraltet** erscheinen. Der Defekt verschwindet mit dem nächsten Kurs. Ein Wertpapier, das keine Kurse mehr erhält, tragen Sie als **Instrument ohne Kursdaten** ein. Für ein Währungspaar bleibt nur ein anderer Konnektor.
- Nach einem Wechsel des Konnektors bleibt **Kurse veraltet** sichtbar, bis neue Kurse geladen sind.
- **Zuletzt erfolgreich** kann auch ein Kurs sein, der über das GTNet kam.
- Veraltete Innertageskurse erkennt GT nur an der Retry-Grenze.
- Die Consorsbank und onvista kennen vor allem Wertpapiere, die in Deutschland gehandelt werden. Fehlt ein Handelsplatz in der Liste, kann das Wertpapier dort trotzdem gehandelt werden.
- Einige Handelsplätze wie Tradegate oder gettex kann GT keinem eigenen Handelsplatz zuordnen. Sie erscheinen in der Liste, lassen sich aber nicht übernehmen.
- Die Abklärung mit KI findet nur, was öffentlich, ohne Anmeldung und als Webseite, Text oder PDF lesbar ist. Seiten, die ihren Inhalt erst im Browser nachladen, liest sie nicht.
- Auf der Website des Emittenten liest GT nur wenige Seiten. Websites, die ihre Dokumente erst im Browser auflisten, etwa jene grosser ETF-Anbieter, liefern dabei nichts.
- Ein belegtes Ereignis zeigt, was die Quelle sagt, nicht, ob es stimmt. Eine Verneinung wie «wird nicht dekotiert» und eine verrutschte Zeile in einer PDF-Tabelle erkennt GT nicht. Lesen Sie deshalb das Zitat und die Seite.
- GT bucht keine Position aus. Einen Liquidationserlös oder eine Rückzahlung erfasst jeder Mandant selbst. Ein Wertpapier, das Sie als **Instrument ohne Kursdaten** eingetragen haben, weil es jemand hielt, beenden Sie nach dem Ausbuchen von Hand.
- Von Hand lässt sich auch ein Wertpapier beenden, das noch jemand hält. GT meldet es danach den betroffenen Mandanten.
- Nach einer Handelsaussetzung handelt eine Simulation das Wertpapier erst wieder, wenn der Eintrag unter **Instrument ohne Kursdaten** gelöscht ist.
- Konnektoren, die vor Version 0.41.0 entfernt wurden, etwa ariva oder stock-world, erzeugen keinen Defekt.
- Ein Defekt **Retry-Grenze erreicht** erscheint erst, wenn der Zähler die Grenze erreicht. Bei historischen Kursen kann das je nach `gt.history.retry` mehrere Tage dauern.
- Ein Wertpapier, dessen Kurse inzwischen über das GTNet kommen, bleibt mit **Retry-Grenze erreicht** sichtbar, bis jemand den Konnektor ersetzt oder leert.
- Ein **Produktlink defekt** erscheint erst nach zwei erfolglosen Abfragen beim Emittenten, die im Abstand der regelmässigen Aktualisierung der Sektordaten erfolgen.
- Für Währungspaare gibt es keine Vorschläge aus dem GTNet, weil die GTNet-Wertpapiersuche nur Wertpapiere kennt. Ihre festgehaltenen Defekte sind auch nicht im persönlichen Datenexport enthalten.
- GT fragt das GTNet erst beim Aufklappen eines Defekts. Die Tabelle zeigt deshalb nicht im Voraus, für welche Wertpapiere eine andere Instanz eine Wertpapieraktion erfasst hat. Einem Administrator zeigt dies die Arbeitsliste [Offene Hinweise]({{% relref "/basedata/securityaction/hints" %}}). Ohne GTNet erfasst der Administrator die Wertpapieraktion von Hand.
- Eine Kette von ISIN-Änderungen wird Schritt für Schritt angeboten: Nach dem Übernehmen der ersten kann der Nachfolger die nächste zeigen.
- Eine andere Instanz mit einer Version vor 0.41.0 liefert keine Wertpapieraktionen. Sie liefert zudem für Intraday, Dividende und Split desselben Konnektors die URL-Erweiterung der historischen Kurse. Ein solcher Vorschlag wird beim Speichern von der Prüfung des Konnektors abgelehnt.
