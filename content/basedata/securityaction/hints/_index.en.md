---
title: "Open hints"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
When a security receives a new ISIN, GT keeps the old one until an administrator records the security action. Until then dividends, splits and often prices are missing. GT therefore collects hints to missing security actions and presents them to the administrator as a work list. A hint never turns into a security action by itself: the administrator checks the details and saves them.

## Where a hint comes from
+ **Dividend load** and **Split load**: the data provider DivvyDiary permanently redirects a request for the old ISIN to a new one. It states neither date nor ratio and may skip an intermediate step.
+ **GTNet**: another GTNet instance has recorded a security action that is missing here. It also supplies date, ratio and successor.
+ **Recorded reverse split**: GT has recorded a reverse split that has probably replaced the ISIN, see [Suspicion after a reverse split](#suspicion-after-a-reverse-split).
+ **Nasdaq notice**: Nasdaq has announced a reverse split with a new CUSIP, see [Notices of Nasdaq](#notices-of-nasdaq). This source is off by default.

If GTNet does not know the terms either, a language model can search the web for them on request, see [Research with AI](#research-with-ai).

GT keeps at most one hint per security. It always belongs to the security from which the next missing step starts. Private securities and securities without a valid ISIN get no hint.

### Suspicion after a reverse split
In most countries a share receives a new ISIN in a reverse split. The data provider, however, only delivers the split to GT. GT therefore looks daily for public securities that meet all of these conditions:
+ The latest reverse split was at least seven days ago, and GT already had the security before it. A security that was added later already has its present ISIN.
+ Neither an ISIN change nor a merger is recorded.
+ The security is still active or has transactions.

Before GT creates the hint, it asks Consorsbank and onvista for the ISIN. If they name a price more than three days after the split, the ISIN is still in use and no hint is created. If onvista names another ISIN, it is shown under **Reported ISIN**.

The hint is a suspicion and not a proof. It therefore stays **Open** until a source names the step or you record it. **Complete by hand** already enters the date and the ratio of the split. Add the new ISIN after you have checked it in a notice of the issuer or the exchange. GT does not count the recorded split a second time. If the ISIN has not changed, dismiss the hint; it stays dismissed until another reverse split follows.

Example: TUI merged ten shares into one on 2023-02-24. If the security in GT still has the ISIN DE000TUAG000, the hint shows DE000TUAG505 as the reported ISIN.

### Notices of Nasdaq
Before every reverse split of a security traded there, Nasdaq publishes a notice with ticker, ratio, date and new CUSIP. GT reads it without a language model and calculates the new ISIN from the CUSIP. This happens in two ways:
+ **Daily**: if an administrator sets the global setting `gt.security.action.nasdaq.notices` to 1, [task 62]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB62" %}}) reads the current notices every day, which are roughly those of the last two weeks. If one of them concerns an active public security at a trading venue in the USA, a hint is created, usually before the split. The ticker and the issuer number, which is the first six characters of the CUSIP, must match.
+ **In a research**: for such securities, [Research with AI](#research-with-ai) first searches for earlier notices of Nasdaq.

{{% callout style="warning" title="Terms of use" %}}
Without written consent Nasdaq only allows personal, non-commercial use of its website. Check the terms before you turn on the daily load.
{{% /callout %}}

A notice states only the new CUSIP. GT takes the old one from the previous notice or from the security. If a notice in between is missing, this conclusion would be wrong. GT therefore compares the notices with the recorded splits: if there is another reverse split between two notices, it does not propose this step and shows a gap. Without a recorded split, GT connects two notices only if their CUSIPs directly follow each other.

Example: 22nd Century Group (XXII) carried out eight reverse splits from July 2023 to December 2026 and received a new ISIN each time. If the search does not find the notice of June 2025, GT offers the three steps before it and none after it until the gap is closed.

## The work list
Above the TreeTable of the [Security action]({{% relref "/basedata/securityaction" %}}) an administrator sees the button **Open hints** with the number of open hints. It switches to the list, and **Security Action** leads back. For each security the list shows the **Old ISIN**, the **Reported ISIN**, the sources under **Reported by**, the first and the last report, the number of **Reports**, the **State**, under **Recording** the progress of a [recording in the background](#recording-several-security-actions-at-once) and, under **Research**, the progress or the result of the [Research with AI](#research-with-ai). Closed hints are included with **Show closed hints as well** in the **View** menu.

If a security in the [Instrument defects]({{% relref "/watchlistinstrument/instrumentdefects" %}}) has a hint, the administrator opens it there with **Show hint to a missing security action**.

| State | Meaning |
|---|---|
| **Open** | All that is known is that something is missing. |
| **Ready to record** | The next step is complete and can be taken over. |
| **Needs a decision** | Details are missing, contradict each other, do not explain the reported ISIN or [differ from the recorded action](#RECORDEDDIFFERENTLY). |
| **Blocked by the spin-off of ...** | A spin-off that is already recorded prevents the next ISIN change, see [Blocked by a spin-off](#blocked-by-a-spin-off). |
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
+ **Show plan** appears in this place when an action that is already recorded contradicts the hint, see [Following the plan](#following-the-plan).
+ **Ask GTNet peers** immediately asks the other instances about this security and its known successors.
+ **Research with AI** lets a language model search the web for the missing steps.
+ **Record several security actions...** records many hints in one go, see [Recording several security actions at once](#recording-several-security-actions-at-once).
+ **Dismiss hint** requires a reason. If the data provider reports the same ISIN again later, the hint stays dismissed. A different reported ISIN or a step not known before reopens it, and so does **Reopen hint**.

If the hint changed while the dialog was open, GT refuses to save and reloads the hint. Your entries are kept.

### Split with an unchanged ISIN
If the next step is a split that keeps the ISIN, GT first shows the known steps, the open questions and the sources. If the terms differ, choose the correct **Variant**. **Open split tab** then opens the dialog of the security on the tab with the splits, where the proposed split is already entered. It is stored only when you save the security on the first tab. If GT does not know the date or the ratio, the tab contains only the stored splits and you add the missing one yourself.

Once the split is stored, the step counts as recorded. GT then offers a further known step. Other variants of the same day are settled with it. If somebody else changed the splits in the meantime, GT refuses to save the splits. In this case close the dialog and open the hint again.

### Several steps in succession
A fund with the ISIN US74347G2912 changed to US74347G1849 on 07.11.2024 at a ratio of 5 to 1 and to US74350X2071 on 19.11.2026 at a ratio of 2 to 1. The data provider reports only the last ISIN. GT offers the change of 2024 first and asks after saving whether to open the second one. A single ISIN change at a ratio of 10 to 1 would be wrong for units bought between the two dates. With [Record several security actions](#recording-several-security-actions-at-once) you settle both in one run.

### Recording several security actions at once
When you connect your installation to another GTNet instance for the first time, many hints can arrive at once. **Record several security actions...** opens a dialog with all ISIN changes, mergers and spin-offs whose details are complete and free of contradictions. The menu entry is greyed out as long as no hint is **Ready to record**. Splits are still recorded one by one.

If several actions of a security follow one another, each has a row of its own. The row shows the values GT records and, under **Reported by**, who states them. Some columns help you to judge the consequences:

| Column | Meaning |
|---|---|
| **New securities and ratio** | The successor or the targets with their ratio, for a spin-off also with the cost allocation and the selection of the **German tax treatment** |
| **Holders the day before** | Number of tenants that held the old security on the day before the action |
| **Tenants concerned** | Only for an ISIN change: number of tenants that have to apply it. It can be higher, because later transactions count as well. |
| **Note** | States when the numbers are provisional because GT does not know the security of the step yet, or when the old security ends although prices were still delivered afterwards. |

Nothing is ticked at first. Tick the rows you want and choose **Record selected**. The order is preserved: if you tick a later step, GT selects the earlier ones as well. If you clear an earlier one, the later ones are cleared too. A spin-off can only be ticked once every target has a tax treatment. If all sources state the same one, it is already entered; it is a proposal you can change.

GT records the steps one after the other in the background, see [task 82]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB82" %}}). The column **Recording** shows **waiting**, **running** or **failed** with the reason, and the list refreshes itself. Before each step GT compares the details with those you saw in the dialog. If they differ by then or a step fails, GT stops at this security. The earlier steps stay recorded, and the next time GT continues there. Other securities are not affected. Every tenant concerned receives a single message per run, even if several steps were recorded.

{{% callout style="warning" title="Your check" %}}
GT only checks whether the details are complete and do not contradict each other, not whether they are correct. A recorded security action applies to all tenants.
{{% /callout %}}

### Recorded action differs from the reports {#RECORDEDDIFFERENTLY}
Other GTNet instances can also show that something is recorded wrongly on yours. GT therefore asks about securities that are already replaced as well. If an instance states a different successor, a different ratio, a different cash amount or a date more than five days apart for the same ISIN change or merger, a hint appears with the state **Needs a decision** and the question "The action recorded in GT differs from what the sources report." The same applies to a spin-off that is recorded differently and to a split that differs.

Open the comparison **Recorded and reported terms** with **Show plan** and check in a notice of the issuer who is right. If your action is right, choose **Dismiss hint**. The same reports do not create it again. If it is wrong, follow the [plan](#following-the-plan).

### Blocked by a spin-off
If a spin-off is recorded for the old security that is dated after the next ISIN change, it belongs to the new ISIN. GT cannot record the ISIN change then. The list names the date of the spin-off in the **State**, and the explanation for the selected hint is shown below the list. Here too, **Show plan** tells you how to solve the problem.

General Electric is an example: on 02.08.2021 the ISIN changed from US3696041033 to US3696043013 in a reverse split at a ratio of 8 to 1. The spin-offs of GE HealthCare on 04.01.2023 and of GE Vernova on 02.04.2024 therefore belong to US3696043013 and not to the old ISIN.

### Following the plan
A wrongly recorded action cannot simply be changed once tenants have applied it. **Show plan** lists the necessary steps in the right order, says who carries them out and ticks off what is done. GT carries out none of these steps by itself. The plan states only numbers, no tenants.

```mermaid
graph TD
    A["Clients: reverse the applied actions"] --> B["Administrator: delete the wrong actions"]
    B --> C["Administrator: record the right actions"]
    C --> D["GT: determine the price basis<br/>of the spin-offs"]
    D --> E["Clients: apply the recorded actions"]
```

1. **Reverse the applied actions**: only the tenants themselves can do this. The plan shows how many are still concerned and counts simulations separately. Inform the tenants. If later bookings prevent a reversal, the plan states the number of these cases; the tenant concerned sees the reason.
2. **Delete the wrong actions** in the table of security actions as soon as no tenant has them applied any more. For spin-offs, note the cost allocation, its source and the German tax treatment first.
3. **Record the right actions** afterwards. The hint changes to **Ready to record** if its details are complete, and you record all steps [in one run](#recording-several-security-actions-at-once). If no source knows the spin-offs, record them by hand for the new security.
4. **Determine the price basis of the spin-offs** is done by GT in the background. If it does not succeed, **Administrator** is shown there, and you set the [history basis]({{% relref "/basedata/securityaction/spinoff" %}}#HISTORYBASIS) yourself.
5. **Apply the recorded actions**: the tenants do this with [Apply security actions]({{% relref "/basedata/securityaction" %}}#PENDINGACTIONS).

After the deletion the contradiction is settled, and the hint behaves like any other again. The column **Applied** in the table of security actions then shows how many tenants have applied an action. If a stored split differs, the plan additionally names **Correct the stored split of the security**; this is done in the dialog of the security.

## Research with AI
On request a language model searches the web for the missing steps. If a security without a hint has no prices, [Research cause with AI]({{% relref "/watchlistinstrument/instrumentdefects#research-cause-with-ai" %}}) looks for the reason; if a source proves a security action, a hint appears here. This costs money and passes details on to third parties. GT therefore never starts a research by itself, and before the start it shows the most it can cost, who pays for it and which details leave the installation. Where else GT asks a language model is shown under [AI and language models]({{% relref "/intro/settings/ai" %}}).

With **Do not show this message again** every further research starts directly after the choice in the context menu. This applies only to this browser and separately from **Research cause with AI**. The message appears again when you delete the site data of GT in the browser.

Two keys are needed. If one is missing, the menu entry is disabled and GT states the reason below the list.
- Your tenant needs an active provider under [Settings > Language-model keys]({{% relref "/intro/settings/ai/providerkeys" %}}). Its keys pay for the calls of the language model. A language-model key under **Connector-API-Key** is not enough; it is only a fallback for rule proposals of user-defined fields.
- The installation needs a key for **Brave Search**, which an administrator adds under [Connector-API-Key]({{% relref "/admindata/connectorapikey" %}}). It pays for the web searches.

For a security at a trading venue in the USA, GT first searches for the [notices of Nasdaq](#notices-of-nasdaq). If they state the next missing step, GT does not ask a language model, and the research costs only this one web search. The result is then headed **in the Nasdaq notices, without a language model**.

Otherwise a research makes at most three further web searches, reads at most six pages for them and asks the language model at most three times. If a provider fails, GT tries the next one of your tenant, which can raise the number of calls. By default 60 web searches per user and day are allowed; the administrator changes this value under [Limit information class]({{% relref "/admindata/entitylimit" %}}) at **Web searches for security actions per day**.

The research runs in the background and takes a few minutes, see [task 60]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB60" %}}). The column **Research** shows its progress and then the result: **Security action found**, **No security action** or **Unclear**. The list refreshes itself meanwhile. If the column is empty, there is no result. If the research fails, the reason is shown there and GT stores nothing; the result of an earlier research stays in front of it. It also ends if somebody dismisses the hint in the meantime or the data provider reports another ISIN.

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
If your installation takes part in [GTNet]({{% relref "/admindata/gtnet" %}}), it asks for missing security actions once a week, see [task 59]({{% relref "/admindata/taskdatachangemonitor/taskdescription/gtnet#JOB59" %}}). The query contains the ISINs of the open hints and of all active public securities that occur in a watchlist or a transaction, and the earlier ISINs of these securities.

{{% callout style="warning" title="Disclosure" %}}
Every peer that is asked thereby learns which public securities are of interest to you. Quantities, tenants, users and private securities are never transmitted. A peer needs no agreement for these queries. If you no longer want to ask a peer, set the **Priority** of the security metadata in its exchange settings to 0. The operator of the installation switches off the weekly query with `gt.security.action.peer.cron=-` in the settings of the server.
{{% /callout %}}

Conversely, your installation answers such queries if your own entry accepts requests for **Security Metadata**. It passes on only actions in which no private security is involved. For a spin-off it also passes on the German tax treatment and the cost allocation for the German tax; the recipient receives them as a proposal. The **Comment** of a security action, the source of the cost allocation and the German tax treatment of a merger do not leave your installation.

## Limitations
- No split can be recorded for securities without splits, for example bonds, or for securities at a trading venue without market prices. GT states this as an open question and does not show **Open split tab**.
- If a split with a different ratio is already stored on that day, GT reports the difference and does not offer the step. If necessary, correct the stored split in the dialog of the security.
- When recording in one run, the series ends before a split that keeps the ISIN, before a step in the future and before a step with an open question. GT offers later steps as soon as this one is settled.
- A step that takes effect in the future can be recorded only from that day on.
- After recording, a new hint can appear for the successor if further steps are known for it that were not selected or arrive only later.
- The language model proposes at most three steps per research. For a longer chain, start another one at the successor after recording them.
- If a source does not name the trading currency of the successor of a merger or spin-off, it stays empty and you add it. The same applies to the cost allocation of a spin-off.
- Peers running a version before 0.41.0 do not answer these queries.
- Among the data providers only DivvyDiary triggers a hint. For securities with other connectors GT depends on GTNet, except after a reverse split.
- Of the notices of Nasdaq, GT reads only those about an ordinary reverse split. If it coincides with a business combination or a new ticker, no hint results from it.
- If the reverse split is missing in GT, it does not lead to a hint either. If you corrected the ISIN directly in the security, an unnecessary hint can appear. GT leaves out Japanese securities, because their ISIN stays the same in a share consolidation.
