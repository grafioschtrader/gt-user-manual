---
title: "Exchange over GTNet"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 70
archetype: "default"
---
When a data provider changes its website, its connector stops delivering prices on every instance. With [GTNet]({{% relref "/admindata/gtnet" %}}) it is enough for an administrator to correct the connector on one instance: the others take over the correction without waiting for a new version of GT. A connector somebody has newly built reaches other instances in the same way.
What is exchanged is the definition, that is how the prices are retrieved from the provider. The prices themselves have their own exchange. Whether your instance passes them on is still decided by the option **Prices may be sent via GTNet** in the [connector definition](../connectordefinition/).
{{< mermaid >}}
flowchart LR
    A["Administrator of A offers the connector"] --> B["Administrator of B sees the offers"]
    B --> C{"Connector present on B?"}
    C -->|No| D["Take over, then activate"]
    C -->|Yes, different| E["Look at the differences and update"]
{{< /mermaid >}}
## Requirements
All steps are reserved for the administrator, because a definition determines which addresses the server calls. The menu items appear only when GTNet is switched on for the instance. The kind of data **Generic connectors** is closed at first. To offer connectors, open it in your own GTNet entry. The two instances then agree the exchange through a data request, as described under [GTNet]({{% relref "/admindata/gtnet" %}}#generic-connectors). An agreement for prices is not enough.
## Offering a connector
Select the connector and then **Offer definition over GTNet...** in the context menu. The dialog shows what the counterparts receive: the content of the definition and as examples at most one public security and one currency pair, with which the connector can be tried. Name, description, API key and token configuration never leave your instance.
Only endpoints that have already delivered data are sent. The dialog names the others; they follow as soon as they have delivered data.
{{% callout style="warning" title="Personal keys in the definition" %}}
A personal key may have been written directly into an HTTP header or a URL template instead of using `{apiKey}` there. GT highlights fixed values that look like one and asks for an additional confirmation. The highlighting does not find every secret. Therefore look through the whole definition before you offer it.
{{% /callout %}}
The field **Definition over GTNet** in the detail display of the connector shows the current state:
- **own**: The definition comes from this instance and is not offered.
- **offered**: The counterparts with an agreement can retrieve it.
- **from a peer**: It was taken over from another instance and is not passed on. An administrator can offer it only after changing its content.

**Withdraw definition from GTNet** ends the offer. It also ends when somebody without administrator rights changes its content, for example an endpoint that has not been used yet. GT points this out. While an offered connector is deactivated, it is not sent. Definitions that have already been taken over stay on the other instances.
## Taking over a connector
**Generic connectors from GTNet...** in the context menu asks all counterparts with an agreement and lists their offers. When several counterparts offer exactly the same definition, they form one row. The column **State** compares each offer with your connector of the same short ID:
- **new**: You do not have this connector yet. You can take it over.
- **identical**: Your connector is the same. There is nothing to do, except to activate it if it is inactive.
- **different**: Your connector differs. You can update it.
- **does not fit together**: Together with your remaining endpoints the offer would not make a valid connector.
- **short ID taken**: The short ID belongs to another provider on your instance, or an API key is still stored under it. Delete that key first, otherwise it would go to the address of the offered connector.
- **not comparable**: Your own connector uses settings that are not exchanged.
- **unusable**: The offer breaks a rule for connectors. The reason is shown below.

When a security from the [GTNet security import]({{% relref "/basedata/gtnetsecurityimport" %}}) lacks a connector, you also reach the offer for exactly this connector from the import gap.

Select a row to see the definition. With **Try connector** GT calls the provider with the example of a counterpart and judges the answer before anything is saved. For a new connector you enter a display name and the descriptions; GT proposes both. **Take over connector** saves it inactive. Then activate it and enter its API key if it needs one.
{{% callout style="info" title="Terms of use" %}}
Whether the terms of use of a provider allow its prices to be retrieved is for every instance to decide. For a connector that was taken over, passing on its prices over GTNet is switched off at first, even when the counterpart passes them on.
{{% /callout %}}
## Updating your own connector
For a different offer, GT shows every setting with your own and the offered value. This does not tell which side is newer. The number of your instruments that are no longer loaded after failures gives a hint: if your connector has stopped delivering, the offer is probably the correction.
**Update own connector** takes over the offered settings, headers and endpoints. Name, description and the setting for passing on prices stay, and so do endpoints the counterpart does not offer. If the connector is activated, GT resets the retry counters of its instruments, so that the next run also loads those that had given up.
{{% callout style="warning" title="No undo" %}}
An update cannot be undone. If you are unsure, note down the own values shown beforehand. Prices that are already stored are not corrected, and the URL extensions of the instruments are not converted. If they no longer match the new pattern, the dialog gives their number.
{{% /callout %}}
## Limits
- A connector with a [token configuration](../tokenconfiguration/) or with endpoints on several hosts cannot be exchanged.
- A connector with an API key cannot be tried before it is saved.
- When a provider moves to another domain, no update is possible. This needs a new connector or a new version of GT.
- Nothing happens by itself: an administrator confirms every takeover and every update.
