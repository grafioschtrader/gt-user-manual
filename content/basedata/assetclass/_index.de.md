---
title: "Anlageklasse"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 5
aliases: ["/basedata/instrumentbased/assetclass/", "/basedata/instrumentbased/"]
archetype: "default"
---
Die **Selektion** einer **Anlageklasse** hat bei der Erfassung eines **Instrument** erheblichen Einfluss auf dessen Eigenschaften. Zudem hat sie Einfluss auf das Reporting und die Art der Transaktion die auf ein Instrument angewendet werden können.
+ Solbald ein **Instrument** die Anlageklasse referenziert, kann nur noch die Eigenschaft "Unter Anlageklasse" geändert werden.
+ Eine durch ein **Instrument** referenziert Anlageklasse kann nicht gelöscht werden.

## Erstellen und bearbeiten Anlageklasse
Ein **Anlageklasse** wird im **Hauptbereich** in der **Ansicht Anlageklasse** erstellt, bearbeitet und gelöscht. Diese **Ansicht** erreichen Sie im **Navigationsbereich** auf dem statischen Element "Anlageklasse".
+ **Erstellen** einer **Anlageklasse** über das **Kontextmenü**.
+ **Bearbeiten** einer **Anlageklasse** über das **Kontextmenü** bei **selektierter Anlageklasse**.
+ **Löschen** einer **Anlageklasse** über das **Kontextmenü** bei **selektierter Anlageklasse**.

### Eigenschaften und Tabellenspalten
Wie oben erwähnt sind die Eigenschaften eingeschränkt veränderbar. Die Eigenschaften und die Tabellenspalten sind übereinstimmend und bedürfen daher keiner differenzierten Beschreibung.

#### Anlageklasse
Die Eigenschaft **Anlageklasse** beeinflusst die Auswahl an **Finanzinstrument**, folgende Kombinationen sind möglich:

|Anlageklasse|Direktanlage|ETF|Investment-Fonds|Pensionsfonds|CFD|Forex|Emittentenrisiko Produkt ETC/ETN usw.|Index nicht investierbar|
|----|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|**Aktien**| {{< svg "eq.svg" svg-icon-size >}} | {{< svg "etf_i.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} |{{< svg "f.svg" svg-icon-size >}} | {{< svg "cfd_i.svg" svg-icon-size >}} |   | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
|**Anleihen**| {{< svg "bo.svg" svg-icon-size >}} | {{< svg "etf_i.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} |   |   | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
|**Commodites**| {{< svg "co.svg" svg-icon-size >}} | {{< svg "etf_c.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} |  | {{< svg "cfd_c.svg" svg-icon-size >}} |   | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
|**Geldmarkt**| {{< svg "m.svg" svg-icon-size >}} |  {{< svg "etf_i.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} |   |   |   |  | |
|**Immobilien**|  | {{< svg "etf_i.svg" svg-icon-size >}} | {{< svg "fr.svg" svg-icon-size >}} |   |  |  | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
|**Kreditderivate**|  | {{< svg "etf_i.svg" svg-icon-size >}}  | {{< svg "f.svg" svg-icon-size >}} |  |  |   | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
|**Multi asset**|  | {{< svg "etf_i.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}}  |   |   | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
|**Währungspaar**|   | {{< svg "etf_crypto.svg" svg-icon-size >}}  |   |   |   | {{< svg "fx.svg" svg-icon-size >}} | {{< svg "ir.svg" svg-icon-size >}} | |
|**Wandelanleihe**| {{< svg "cb.svg" svg-icon-size >}} | {{< svg "etf_i.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} |   |   |  | {{< svg "i.svg" svg-icon-size >}} |

#### Unter Anlageklasse

GT gliedert die mitgelieferten Anlageklassen vorwiegend nach Ländern und Regionen. Die geografische Angabe steht in der Unter Anlageklasse, etwa bei «Aktien USA». Sie können die Bezeichnungen auf Deutsch und Englisch frei wählen. Verwenden Sie für dieselbe Gruppe eine einheitliche Bezeichnung, denn der [Depotbericht]({{% relref "/reportportfolio/securityaccountreport" %}}) fasst mit **Unter Anlageklasse gruppiert** Ihre Positionen danach zusammen.

Das Land einer Aktie oder die Anlageregion eines Fonds ist meist eindeutig und ändert sich selten. Behalten Sie deshalb das mitgelieferte Schema auch bei neuen Einträgen bei. Fehlt Ihnen ein Land oder eine Region, erfassen Sie eine weitere Anlageklasse nach demselben Muster, zum Beispiel «Aktien Polen» und auf Englisch «Stocks Poland». Füllen Sie immer beide Sprachen aus.

##### Austausch von Wertpapieren über GTNet
Die einheitliche Gliederung ist besonders wichtig, wenn Sie Wertpapiere über GTNet beziehen oder anderen anbieten. Jede Instanz führt ihre eigenen Anlageklassen. Der Gegenpart sendet deshalb nur die Angaben **Anlageklasse**, **Finanzinstrument** und **Unter Anlageklasse**, und GT sucht dazu unter Ihren Anlageklassen die passende. Anlageklasse und Finanzinstrument müssen übereinstimmen. Die Unter Anlageklasse vergleicht GT als Text auf Deutsch und Englisch:
- Ist die Bezeichnung auf beiden Instanzen in mindestens einer Sprache gleich, ist die Zuordnung eindeutig. Gross- und Kleinschreibung sowie zusätzliche Leerzeichen spielen keine Rolle. Mit dem mitgelieferten Schema ist das der Normalfall.
- Gibt es sie bei Ihnen nicht, nimmt GT als Vorschlag die Anlageklasse mit der ähnlichsten Bezeichnung. Ähnlich geschrieben heisst aber nicht gleichbedeutend: Ohne «Aktien Kanada» kann eine kanadische Aktie unter «Aktien Irland» landen.
- Ist keine Bezeichnung ähnlich genug, nimmt GT eine andere Anlageklasse mit derselben Anlageklasse und demselben Finanzinstrument. Das Land oder die Region stimmt dann höchstens zufällig.

Gliedert eine der beiden Instanzen nach Sektoren, ist eine richtige Zuordnung nicht möglich. Aus «Aktien Gesundheit» lässt sich kein Land ableiten und aus «Aktien USA» kein Sektor. Das betrifft nicht nur Sie: Auch wer Wertpapiere von Ihrer Instanz übernimmt, erhält Ihre Bezeichnungen.

{{% callout style="warning" title="Anlageklasse nach der Übernahme prüfen" %}}
Der [GTNet Wertpapierimport]({{% relref "/basedata/gtnetsecurityimport" %}}) meldet die Import-Lücke **Anlageklasse**, sobald es die Bezeichnung des Gegenparts bei Ihnen nicht gibt. Das gilt auch, wenn GT eine ähnliche gefunden und zugewiesen hat. Die Lücke nennt die Angaben des Gegenparts, sodass Sie diese mit der zugewiesenen Anlageklasse vergleichen können. Übernehmen Sie ein einzelnes Wertpapier mit **GTNet-Suche**, erscheint kein solcher Hinweis. Kontrollieren Sie dort die Anlageklasse immer vor dem Speichern. Fehlt die richtige, erfassen Sie diese zuerst und weisen Sie sie danach dem Wertpapier zu. Das geht auch dann noch, wenn bereits Transaktionen vorhanden sind, sofern Anlageklasse und Finanzinstrument gleich bleiben.
{{% /callout %}}

##### Auswertung nach Sektoren
Behalten Sie die geografische Gliederung bei, auch wenn Sie Ihr Vermögen nach Sektoren auswerten möchten. Dafür gibt es die [Sektorallokation]({{% relref "/reportportfolio/sectorallocation" %}}). Sie verwendet die Unter Anlageklasse nicht und kann einen Fonds auf mehrere Sektoren aufteilen. Mit der Unter Anlageklasse geht das nicht, weil jedes Instrument zu genau einer Anlageklasse gehört. Ein ETF auf den S&P 500 enthält zum Beispiel Unternehmen aus allen elf Wirtschaftssektoren, stünde aber als Ganzes unter einer einzigen Bezeichnung.

Auch im GTNet brauchen Sie die Unter Anlageklasse nicht für Sektoren. Sektoren von Aktien und die Zusammensetzung von Fonds sind dort eine [eigene Datenart]({{% relref "/admindata/gtnet#sektor--und-durchblickdaten" %}}), die nicht von den Anlageklassen der beteiligten Instanzen abhängt. Ein Administrator muss sie zuerst freigeben und mit einem Gegenpart vereinbaren.

Eine spätere Umstellung auf Sektoren wäre zudem sehr aufwendig. Umbenennen genügt nicht, denn unter «Aktien USA» stehen Unternehmen aus verschiedenen Sektoren. Sie müssten neue Anlageklassen für die Sektoren erfassen, jedes betroffene Instrument einzeln neu zuordnen und danach die bisherigen Anlageklassen löschen. Alle Benutzer Ihrer Installation verwenden dieselben Anlageklassen und wären von der Umstellung ebenfalls betroffen.

#### Finanzinstrument
Wie oben dargestellt, ist die Auswahl des Finanzinstruments abhängig von der Selektion der Anlageklasse.
- **CFD** und **Forex**: Ein solches Instrument wird mit **Margin** gehandelt. Eine Position wird geöffnet bzw. geschlossen und mit dem Schlissen wird der **Gewinn/Verlust** kontorelevant. Weiter Informationen zu diesem Thema bei [Wertpapiertransaktion](../../transaction/security)
- **Emittentenrisiko Produkt ETC/ETN usw.**: Falls für das **Instrument** keinem anderen **Finanzinstrument** zugeordnet werden kann, so wird dieses verwendet. Zu dieser Instrumenten gehören **ETC**, **ETN** und **Strukturierte Produkte (Zertifikate)** usw., das Emittentenrisiko ist ihre Gemeinsamkeit.
