# Gemeinsame Seiten von gt-user-manual und gl-user-manual

Graflandlord baut auf denselben Bibliotheken auf wie Grafioschtrader (`grafiosch-base`, `grafiosch-server-base` und
`frontend/src/app/lib`). Was diese Bibliotheken anzeigen, wird hier einmal beschrieben und von beiden Handbüchern
verwendet. Das gt-user-manual bindet `shared/` über `[[module.mounts]]` in `hugo.toml` ein, das gl-user-manual über das
Git-Submodul `base/`. Die allgemeinen Stilregeln aus dem `CLAUDE.md` des gt-user-manual gelten unverändert
(schweizerische Schreibweise, UI-Texte aus den Ressourcen-Dateien, Datum im Front Matter, Titel nie ändern).

## Was hierher gehört

- `content/`: Seiten zu Bibliothekskomponenten, an genau dem Pfad, den die Hilfe-Schaltfläche der Bibliothek öffnet
  (`frontend/src/app/lib/help/help.ids.ts`). Ein Pfad wird nie verschoben, sonst führt die Hilfe ins Leere. Das
  gt-user-manual zeigt einzelne dieser Seiten an einem anderen Ort (`admindata/user`, `admindata/entitylimit`,
  `admindata/connectorapikey` unter `admindata/adminonly`; `intro/settings/aiassistant` unter
  `intro/settings/ai/assistant/connection`). Dafür sorgen Mount und Alias in seiner `hugo.toml` und die Zuordnung in
  `layouts/shortcodes/relref.html`; Datei und `relref` verwenden hier weiterhin den Pfad der Bibliothek.
- `content/fragments/`: kopflose Textblöcke, die eine Produktseite mit `{{< include "/fragments/<name>" >}}` einbindet.
- `layouts/shortcodes/`: `app`, `product`, `optref`.

Die Abschnittsseiten der obersten Ebene (`intro`, `dashboard`, `basedata`, `admindata`, `tenantportfolio`, `glossar`
usw.) gehören immer dem Produkt. Eine Seite eines Produkts am selben Pfad wie eine gemeinsame Seite ersetzt diese
(der Produkt-Mount steht zuerst). Das ist nur eine Übergangslösung; bleibt eine Seite überschrieben, gehört sie in
beide Produkte zurück.

Neue oder geänderte Seite: Beschreibt sie eine Komponente aus `frontend/src/app/lib` oder Funktionen aus
`grafiosch-*`, gehört sie hierher, sonst nach `content/` des Produkts. Machen produktspezifische Passagen etwa einen
Drittel einer Seite aus, wird sie aufgeteilt: der allgemeine Teil als gemeinsame Seite oder Fragment, der Rest als
Produktseite.

## Produktname

`{{< app >}}` ergibt den vollen Namen (`Grafioschtrader` bzw. `Graflandlord`), `{{< app short >}}` die Abkürzung
(`GT` bzw. `GL`). Funktioniert auch in Mermaid-Blöcken. **Nie in einer Überschrift**: Ein Shortcode in einer
Überschrift macht deren Anker unbrauchbar (`#...-hahahugoshortcode...`). Eine Überschrift, die das Produkt nennen
muss, steht in einer GT- bzw. GL-Passage.

## Produktspezifische Passagen

`{{% product gt %}}…{{% /product %}}` erscheint nur im Handbuch, dessen `params.product` passt; mehrere Produkte als
ein Argument in Anführungszeichen: `{{% product "gt,gl" %}}`. Eine Alternative für ein anderes Produkt steht direkt
daneben: `{{% product gt %}}Portfolios{{% /product %}}{{% product gl %}}Daten{{% /product %}}`.

Drei Formen, je nach Inhalt:

| Inhalt der Passage | Form |
|---|---|
| Markdown: Text, Listen, Tabellen, Überschriften, Links, Bilder, Code | `{{% product gt %}}…{{% /product %}}` |
| `callout`, `youtube`, `{{< mermaid >}}`, `include` | `{{< product gt >}}…{{< /product >}}`, sonst nichts darin |
| Passage innerhalb eines `callout` | `{{< product gt >}}…{{< /product >}}` |

Grund: Die Prozent-Form schickt ihren Inhalt nochmals durch Goldmark, und weil `unsafe` aus ist, verwirft Goldmark
das HTML eines verschachtelten Shortcodes (Warnung `Raw HTML omitted`). Ein `callout` rendert sein Markdown selbst.
Eine Passage, die Text und ein Callout enthält, wird in aufeinanderfolgende Passagen geteilt.

Weitere Regeln:

- Inline-Passagen enthalten am Rand keine Leerzeichen, Hugo schneidet sie ab. Das Leerzeichen steht ausserhalb:
  `Text {{% product gt %}}Zusatz{{% /product %}} weiter`.
- Eine Tabellenzeile kann nicht in eine Passage gelegt werden: Die leere Zeile im anderen Produkt beendet die Tabelle.
- Ganze Listeneinträge nur für ein Produkt stehen am Ende der Liste, in einer Passage direkt an der Zeile des letzten
  gemeinsamen Eintrags: `{{% product gt %}}- Eintrag A` … `- Eintrag B{{% /product %}}`. Mitten in der Liste macht die
  leere Zeile im anderen Produkt aus der Liste eine lockere Liste mit Absätzen. Ein Zusatz zu einem Eintrag steht
  inline, mit dem Satzzeichen am Rand: `…Limiten{{% product gt %}}, zudem …{{% /product %}}.`
- Bereiche, Menüpunkte und Begriffe, die es nur in Grafioschtrader gibt (Portfolio, Wertpapier, Handelskalender,
  Steuerdaten, Kursdaten; GTNet, solange Graflandlord es nicht anbietet), stehen auch im deutschen und englischen Text in einer GT-Passage, wo nötig mit
  GL-Alternative. Die französische Datei zeigt, was im gl-user-manual stehen bleibt.
- YouTube-Videos zeigen die Oberfläche von Grafioschtrader und stehen immer in einer GT-Passage.

## Links

- Zu einer gemeinsamen Seite oder einer Seite, die jedes Handbuch hat (Abschnittsseiten der obersten Ebene,
  `tenantportfolio/client`, `admindata/taskdatachangemonitor/taskdescription`, `glossar`): nur `relref`. Ein fehlendes
  Ziel ist `REF_NOT_FOUND` und bricht den Build ab.
- Zu einer Seite, die nur einzelne Handbücher haben: `{{% optref "/admindata/taxdata" "Steuerdaten" %}}`, mit Anker
  `{{% optref "/pfad#anker" "Text" %}}`. Ergibt einen Link, wo die Seite existiert, sonst den Text. Immer die
  Prozent-Form, denn `optref` gibt Markdown aus und überlebt so auch eine `{{% product %}}`-Passage.
- **Auch in einer GT-Passage nie `relref` auf eine GT-Seite**: Hugo wertet Shortcodes in einer ausgeblendeten Passage
  trotzdem aus, im gl-user-manual bricht ein solches `relref` den Build ab. Dort steht `optref`.
- Keine relativen Markdown-Links (`](../...)`, `](./...)`).
- Ein Anker zeigt auf eine Überschrift einer gemeinsamen Seite oder auf eine ID, die jede Produktseite unter diesem Pfad
  definiert (`#JOBnn` der Bibliotheks-Aufgabentypen, die aus dem Fragment `taskjobs-users` kommen). Eine solche ID wird
  in jeder Sprache ausdrücklich geschrieben (`{#JOB15}`, `{#hauptadmin}`), nicht aus der übersetzten Überschrift
  abgeleitet.
- Eine Produktseite verweist auf eine Überschrift aus einem Fragment mit `relref` und Anker, nicht mit `](#anker)`:
  Relearns Link-Prüfung kennt die Überschriften eines eingebundenen Fragments nicht.

## Fragmente

Ein Fragment ist ein Leaf-Bundle `content/fragments/<name>/index.de.md` (und `.en.md`, `.fr.md`) mit `headless: true`.
`content/fragments/_index.*.md` trägt `build: { render: never, list: never }`, der Abschnitt erzeugt also keine Seite.
Eingebunden wird nur mit der Spitzklammer-Form `{{< include "/fragments/<name>" >}}`. Überschriften eines Fragments
erscheinen nicht im Inhaltsverzeichnis der einbindenden Seite.

Vorhandene Fragmente: `dashboard-frame` (Aufbau, Anordnung bearbeiten, Aktualisieren), `dashboard-messages`
(Ungelesene Nachrichten, Offene Datenänderungsanträge), `messagesystem`, `proposechange` (Datenänderungswunsch),
`taskjobs-users` (Aufgabentypen 15, 16, 29).

## Texte aus der Anwendung

UI-Texte einer gemeinsamen Seite stammen aus `backend/grafiosch-base/src/main/resources/i18n/messages*.properties`.
Ein Text, den es nur in `grafioschtrader-common` gibt, gehört in eine GT-Passage. Eigenschaften werden mit dem
Bibliothekspräfix genannt (`g.main.user.admin.mail`, `g.task.data.days.preserve`); die alten `gt.`-Namen nur in
GT-Passagen. Eigenschaften von Grafioschtrader (`gt.ai.*`, `gt.mcp.use`) stehen in GT-Passagen.

## Sprachen

Jede gemeinsame Seite und jedes Fragment gibt es als `.de.md`, `.en.md` und `.fr.md` mit gespiegeltem Front Matter.
Deutsch führt: eine Änderung am deutschen Text wird im selben Commit ins Englische und Französische übertragen. Nur das
gl-user-manual rendert Französisch (im gt-user-manual ist `fr` in `disableLanguages`). In der französischen Datei gibt
es nur `gl`-Passagen; GT-Passagen werden dort weggelassen, nicht übersetzt. Französische UI-Texte stammen aus
`messages_fr.properties` der Bibliothek.

## Bilder und Icons

Kein `svg`-Shortcode auf gemeinsamen Seiten (er liest mit `readFile` am Mount vorbei und liefert bei fehlender Datei
stillschweigend nichts). Ein Bildschirmfoto von Grafioschtrader steht in einer GT-Passage.

## Prüfen

- `hugo` im gt-user-manual muss mit Exit-Code 0 durchlaufen; `params.link.errorlevel = "error"` macht jeden kaputten
  Link zum Fehler. Warnungen `Raw HTML omitted` deuten auf eine falsche `product`-Form.
- Französisch und GL-Passagen werden mit einem Build des gl-user-manual geprüft.
