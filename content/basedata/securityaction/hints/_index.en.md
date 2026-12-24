---
title: "Open hints"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
When a security receives a new ISIN, GT keeps the old one until an administrator records the security action. Until then dividends, splits and often prices are missing. GT therefore collects hints to missing security actions and presents them to the administrator as a work list. A hint never turns into a security action by itself: the administrator checks the details and saves them.

## Where a hint comes from
+ **Dividend load** and **Split load**: the data provider DivvyDiary permanently redirects a request for the old ISIN to a new one. It states neither date nor ratio and may skip an intermediate step.
+ **GTNet**: another GTNet instance has recorded a security action that is missing here. It also supplies date, ratio and successor.

If GTNet does not know the terms either, a language model can search the web for them on request, see [Research with AI](#research-with-ai).

GT keeps at most one hint per security. It always belongs to the security from which the next missing step starts. Private securities and securities without a valid ISIN get no hint.

## The work list
Above the TreeTable of the [Security action]({{% relref "/basedata/securityaction" %}}) an administrator sees the button **Open hints** with the number of open hints. It switches to the list, and **Security Action** leads back. For each security the list shows the **Old ISIN**, the **Reported ISIN**, the sources under **Reported by**, the first and the last report, the number of **Reports**, the **State** and, under **Research**, a research that is waiting, running or has failed. Closed hints are included with **Show closed hints as well** in the **View** menu.

If a security in the [Instrument defects]({{% relref "/watchlistinstrument/instrumentdefects" %}}) has a hint, the administrator opens it there with **Show hint to a missing security action**.

| State | Meaning |
|---|---|
| **Open** | All that is known is that something is missing. |
| **Ready to record** | The next step is complete and can be taken over. |
| **Needs a decision** | Details are missing, contradict each other or do not explain the reported ISIN. |
| **Recorded** | Nothing is missing for this security any more. Whether a tenant has applied the action is still shown in the TreeTable of the security actions. |
| **Dismissed** | An administrator dismissed the hint and gave a reason. |
| **Obsolete** | The security has another ISIN by now. |

GT determines the state itself. It also changes when somebody records, changes or deletes a security action in another way.

## Working on a hint
```mermaid
graph TD
    A["Redirect or details from GTNet"] --> B{"Next step complete?"}
    B -- yes --> C["Record next step"]
    B -- no --> D["Ask GTNet peers"]
    D --> B
    B -- "still no" --> R["Research with AI"]
    R --> B
    B -- "no proof" --> E["Complete by hand"]
    C --> F["Check and save"]
    E --> F
    F --> G{"Further step known?"}
    G -- yes --> C
    G -- no --> H["Recorded"]
```

The context menu of a hint offers these entries:
+ **Record next step** opens the dialog of the security action with all known details. Below the form are the known steps with their origin and the open questions. If the sources state different terms, choose the correct **Variant** there. The dialog lists the values you change compared with the proposal.
+ **Complete by hand** takes its place as long as the hint is not ready. GT deliberately does not enter the reported ISIN as the new ISIN, because further steps may lie in between.
+ **Ask GTNet peers** immediately asks the other instances about this security and its known successors.
+ **Research with AI** lets a language model search the web for the missing steps.
+ **Dismiss hint** requires a reason. If the data provider reports the same ISIN again later, the hint stays dismissed. A different reported ISIN or a step not known before reopens it, and so does **Reopen hint**.

If the hint changed while the dialog was open, GT refuses to save and reloads the hint. Your entries are kept.

### Split with an unchanged ISIN
If the next step is a split that keeps the ISIN, GT first shows the known steps, the open questions and the sources. If the terms differ, choose the correct **Variant**. **Open split tab** then opens the dialog of the security on the tab with the splits, where the proposed split is already entered. It is stored only when you save the security on the first tab. If GT does not know the date or the ratio, the tab contains only the stored splits and you add the missing one yourself.

Once the split is stored, the step counts as recorded. GT then offers a further known step. Other variants of the same day are settled with it. If somebody else changed the splits in the meantime, GT refuses to save the splits. In this case close the dialog and open the hint again.

### Several steps in succession
A fund with the ISIN US74347G2912 changed to US74347G1849 on 07.11.2024 at a ratio of 5 to 1 and to US74350X2071 on 19.11.2026 at a ratio of 2 to 1. The data provider reports only the last ISIN. GT offers the change of 2024 first and asks after saving whether to open the second one. A single ISIN change at a ratio of 10 to 1 would be wrong for units bought between the two dates.

## Research with AI
On request a language model searches the web for the missing steps. If a security without a hint has no prices, [Research cause with AI]({{% relref "/watchlistinstrument/instrumentdefects#research-cause-with-ai" %}}) looks for the reason; if a source proves a security action, a hint appears here. This costs money and passes details on to third parties. GT therefore never starts a research by itself, and before every start it shows the most it can cost, who pays for it and which details leave the installation.

Two keys are needed. If one is missing, the menu entry is disabled and GT states the reason below the list.
- Your tenant needs an active provider under [Settings > Language-model keys]({{% relref "/intro/settings" %}}). Its keys pay for the calls of the language model. A language-model key under **Connector-API-Key** is not enough; it is only a fallback for rule proposals of user-defined fields.
- The installation needs a key for **Brave Search**, which an administrator adds under [Connector-API-Key]({{% relref "/admindata/connectorapikey" %}}). It pays for the web searches.

A research makes at most three web searches, reads at most six pages and asks the language model at most three times. If a provider fails, GT tries the next one of your tenant, which can raise the number of calls. By default 60 web searches per user and day are allowed; the administrator changes this value under [Limit information class]({{% relref "/admindata/entitylimit" %}}) at **Web searches for security actions per day**.

The research runs in the background and takes a few minutes, see [task 60]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB60" %}}). The list shows its progress and refreshes itself meanwhile. If it fails, the reason is in the column **Research** and GT stores nothing. It also ends if somebody dismisses the hint in the meantime or the data provider reports another ISIN.

### Checking the result
In the dialog of the security action and in the view of a split, what the research has found is shown below the known steps. For each step GT names at most two sources with publisher, title and link, and the passages on **Security**, **Date** and **Terms**. GT has copied these passages from the page itself. It leaves out a step whose details do not occur there, and one that neither starts at the instrument of the hint nor leads to the reported ISIN.

For a new ISIN, the old and the new identifier must stand together in the source, because a notice often lists many securities. They may stand further apart only on a page that names no other security and whose new identifier is the reported ISIN. The share behind a depositary receipt (ADR) does not count as another security. The ratio can come from the second source if it names the same security and the same date. The first source then shows no **Terms**.

{{% callout style="warning" title="Your check" %}}
GT cannot tell whether a page comes from the issuer, a depositary bank or an exchange, or only repeats their notice. Nor can it check the direction of a ratio. Therefore open the source and compare publisher, date and the sentence on the ratio before you save. A recorded security action applies to all tenants.
{{% /callout %}}

The research can also find that the pages explain the hint without a security action, or that they do not settle the question. The hint then stays open until you dismiss it yourself. A further research replaces the sources of the earlier one. If it settled nothing, the earlier sources are kept. **Discard research** removes the result and all steps that rest on it alone. Details from GTNet are always kept.

### Which details leave the installation
The search service receives ISIN, CUSIP, ticker and name of the security. The language model additionally receives the recorded security actions of this instrument and the text of the pages found. Holdings, transactions, tenants and comments are never transmitted.

## What other GTNet instances learn
If your installation takes part in [GTNet]({{% relref "/admindata/gtnet" %}}), it asks for missing security actions once a week, see [task 59]({{% relref "/admindata/taskdatachangemonitor/taskdescription/gtnet#JOB59" %}}). The query contains the ISINs of the open hints and of all active public securities that occur in a watchlist or a transaction.

{{% callout style="warning" title="Disclosure" %}}
Every peer that is asked thereby learns which public securities are of interest to you. Quantities, tenants, users and private securities are never transmitted. A peer needs no agreement for these queries. If you no longer want to ask a peer, set the **Priority** of the security metadata in its exchange settings to 0. The operator of the installation switches off the weekly query with `gt.security.action.peer.cron=-` in the settings of the server.
{{% /callout %}}

Conversely, your installation answers such queries if your own entry accepts requests for **Security Metadata**. It passes on only actions in which no private security is involved. The **Comment** of a security action and its German tax treatment do not leave your installation.

## Limitations
- No split can be recorded for securities without splits, for example bonds, or for securities at a trading venue without market prices. GT states this as an open question and does not show **Open split tab**.
- If a split with a different ratio is already stored on that day, GT reports the difference and does not offer the step. If necessary, correct the stored split in the dialog of the security.
- A step that takes effect in the future can be recorded only from that day on.
- A research proposes at most three steps. For a longer chain, start another one at the successor after recording them.
- If a source does not name the trading currency of the successor of a merger or spin-off, it stays empty and you add it. The same applies to the cost allocation of a spin-off.
- Peers running a version before 0.41.0 do not answer these queries.
- Among the data providers only DivvyDiary triggers a hint. For securities with other connectors GT depends on GTNet.
