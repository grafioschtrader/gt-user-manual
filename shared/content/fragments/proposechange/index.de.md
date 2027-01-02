---
title: "proposechange"
date: 2026-12-29T12:00:00+01:00
headless: true
---
## Datenänderungswunsch
Das Zusammenspiel von **geteilten Daten**, dem **Besitzer einer Entität** und **Benutzerrechte** können dazu führen, dass Sie einen **Datenänderungswunsch** kreieren oder einen erhalten.
+ Die Benutzer der Gruppe **Limits** oder **ohne Limits** kreieren einen **Datenänderungswunsch** falls diese eine **geteilte Entität** bearbeiteten und speichern. Sie erhalten einen **Datenänderungswunsch** falls jemand der Gruppe **Limits** oder **ohne Limits** einer seiner erstellten **geteilten Entität** verändern möchte.
+ Ein Benutzer der mit **privilegierten oder administrativen Benutzerrechten** kreiert nie einen **Datenänderungswunsch**. Jedoch erhalten diese alle **Datenänderungswünsche**, auch wenn die betroffene **Entität** ursprünglich von einem anderen Benutzer erstellt wurde.

Ein **Datenänderungswunsch** ändert meistens eine bestehende **Entität**. Er kann aber auch eine **neue Entität** betreffen, wenn diese zur Entität eines anderen Benutzers gehört. Die neue Entität existiert erst, nachdem der Wunsch angenommen wurde. Die letzte Spalte **Art** in den beiden Tabellen der Datenänderungswünsche zeigt, ob es sich um eine **Änderung** oder um einen **neuen Datensatz** handelt.
{{% product gt %}}
Das ist bei **Importvorlagen** der Fall, die zur Vorlagengruppe eines anderen Benutzers gehören.
{{% /product %}}

Wechselt der Besitzer einer Entität, gehen die offenen Datenänderungswünsche an den neuen Besitzer.

{{% product gt %}}
Im folgenden Video sehen wir dies in einem Praxisbeispiel:
{{% /product %}}
{{< product gt >}}
{{< youtube zNXjOknUZjo >}}
{{< /product >}}

### Einschränkungen Datenänderungswunsch
Für bestimmte Entitäten werden gewisse Datenänderungswünsche nicht unterstützt.
