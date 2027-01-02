---
title: "ISIN change"
date: 2026-12-28T12:00:00+01:00
lastmod: 2026-12-24T12:00:00+01:00
draft: false
weight: 5
archetype: "default"
---
When a security receives a new ISIN — for example due to a corporate merger, restructuring, or regulatory change — all holdings must be transferred from the old to the new security. GT supports this process as a system-wide action: an administrator creates the ISIN change once, and each affected tenant can apply it to their own holdings.

## Workflow overview
The following diagram shows the typical workflow of an ISIN change — from discovery by the user to application on their own holdings:

{{< mermaid >}}
sequenceDiagram
    participant U as User
    participant S as System (GT)
    participant A as Administrator

    U->>S: Discovers ISIN change<br/>(e.g. via watchlist)
    U->>A: Reports ISIN change<br/>via internal mail
    A->>S: Creates ISIN change<br/>(Security Action)
    S->>S: References existing or creates<br/>new security, counts affected tenants
    S->>S: Looks up a new security at the data providers,<br/>chooses the connectors and loads the prices
    S->>U: Notification<br/>via internal mail
    U->>S: Apply ISIN change
    S-->>U: Preview per securities account: units, amount<br/>and existing transactions
    U->>S: Confirms the preview
    S->>S: Reassigns transactions from action<br/>date onwards to new security
    S->>S: Generates sell (old ISIN)<br/>and buy (new ISIN)
    S-->>U: Status: Applied
{{< /mermaid >}}

## Administrator workflow
The administrator creates an ISIN change in the [Security action]({{% ref "/basedata/securityaction" %}}) view by **right-clicking** in the table → **Create ISIN change**. If another GTNet instance has already recorded the ISIN change, the administrator can also open it in the [Instrument defects]({{% relref "/watchlistinstrument/instrumentdefects#security-action-or-earlier-end" %}}) tab with **Adopt security action**; the dialog is then already filled in. If a data provider or GTNet reports a missing ISIN change on its own, it appears in the work list [Open hints]({{% relref "/basedata/securityaction/hints" %}}).

### Dialog fields
| Field | Required | Description |
|-------|----------|-------------|
| **Old security** | Yes | The existing security whose ISIN is changing. Selected via the search button. If several securities carry the same ISIN in different currencies, the ISIN change applies only to the selected one. |
| **New ISIN** | Yes | The new ISIN that the security will receive. If a security with this ISIN already exists in the currency of the old security, it is referenced; otherwise GT automatically creates a new security. |
| **Action date** | Yes | Date on which the change takes effect. The closing price of this date is used for the generated transactions, see [Price of the pair](#price-of-the-pair). |
| **From quantity** | No | Number of old units. Default value 1. For a pure ISIN change without a stock split, this remains at 1. |
| **To quantity** | No | Number of new units they become. Default value 1. If one old unit becomes ten new ones, enter 10 here. If a reverse split turns five old units into one new unit, enter 5 in **From quantity** and 1 in **To quantity**. |
| **Price of cash settlement** | No | Fill in only when the fund or issuer pays out the fractional units of the new security in cash, for example in a fund merger. Enter the price per unit of the new security in its currency. Leave it empty when fractional units are delivered. See [Fund merger with cash settlement](#fund-merger-with-cash-settlement). |
| **Comment** | No | Optional note about the ISIN change. |

After saving, GT references the existing security or creates a new one with the specified ISIN, counts the affected tenants, and sends them an internal mail notification about the available ISIN change. When GT has to create a new security, it first looks it up at the data providers; saving may therefore take up to a minute.

If no securities account of any tenant holds units of the old security on the action date, GT sets its **Active until date** to the action date. This also applies when the security was traded earlier and sold completely before the action date. Nobody has to apply the ISIN change then, and the old security is no longer requested under an ISIN the data providers no longer know. An earlier **Active until date** is kept. If a securities account still holds units on the action date, the old security stays active, because the tenants transfer their holdings only when they apply the change. Deleting the ISIN change does not restore the previous **Active until date**. The successor takes over an end date of the old security only if it lies in the future or is the maturity of a bond. Otherwise its end stays open.

An ISIN change keeps the trading currency. If the successor trades in another currency, GT refuses to record the change; record a [merger]({{% relref "/basedata/securityaction/merger" %}}) instead. The same applies if only the [trading currency changes and the ISIN stays the same]({{% relref "/basedata/securityaction/merger" %}}#currencychange). A security also has only one successor: if an ISIN change or a merger is already recorded for the old security, GT does not accept a second one. If the new ISIN changes later as well, record the next ISIN change for the new security, see [Several ISIN changes in succession](#several-isin-changes-in-succession).

If a [spin-off]({{% relref "/basedata/securityaction/spinoff" %}}) with a later ex-date is already recorded for the old security, GT refuses the ISIN change, because that spin-off belongs to the new ISIN. Delete the spin-off, record the ISIN change and then record the spin-off for the new security. Tenants that have already applied the spin-off must reverse it first.

### How GT creates the new security
If no security with the new ISIN exists yet, GT runs the same [lookup at the data providers]({{% relref "/watchlistinstrument/instrument/securityderived/security/securitylookup" %}}) that is available via **Provider Lookup** in the edit dialog of a security. It looks up the new ISIN on the stock exchange, in the currency and with the asset class of the old security; its ticker serves as an additional search term. A hit for the ticker counts only if it matches exactly, because a similar ticker belongs to another security. Unlike in the edit dialog, GT chooses the listing and the connectors itself. This is necessary because the URL extensions of many connectors contain the ISIN, and those of the old security would deliver no data or wrong data for the new ISIN.

GT proceeds the same way for each of the four connectors **History connector**, **Intraday connector**, **Dividend connector** and **Split connector**:
- GT keeps the connector of the old security if its trial request for the new ISIN succeeded, and sets the URL extension the lookup determined for the new ISIN.
- Otherwise GT chooses the first connector whose trial request succeeded.
- In both cases a history connector only qualifies if it delivers prices from the action date on, because this date becomes **Trading from** of the new security.
- If no suitable connector is found, the setting of the old security is kept for this connector.

{{< mermaid >}}
graph TD
    A[Connector of the old security] --> B{Trial request with new<br/>URL extension successful?}
    B -->|Yes| C[Keep connector,<br/>set new URL extension]
    B -->|No| D{Other connector with<br/>successful trial request?}
    D -->|Yes| E[Choose the first such connector]
    D -->|No| F[Keep the setting of<br/>the old security]
{{< /mermaid >}}

If the data providers state that the instrument distributes nothing, it receives no dividend connector. If the lookup returns several listings, GT prefers the one on which the history connector of the old security works. Name, **Ticker/symbol**, **Denomination**, **Distribution Frequency**, **Issuer country**, **Stock exchange hyperlink** and **Product hyperlink** come from the data found; if a value is missing, GT takes that of the old security. Currency, asset class, stock exchange and leverage factor always match the old security, and **Trading from** is set to the action date.

If the lookup does not find the new ISIN, for example because the data providers do not carry it yet or the old security has the wrong stock exchange, GT copies the old security. The name then receives the suffix " (new ISIN)", and all four connectors are copied with their URL extensions. Notes and watchlist assignments are never copied.

In both cases GT saves the new security the same way the edit dialog does: the connectors are checked, and historical prices, dividends and splits are loaded in the background. If this check fails, the ISIN change is not saved. In that case, create the new security yourself first; the ISIN change then references it.

{{% callout style="warning" title="Verify connector settings" %}}
The trial requests are a snapshot, and a copy of the old security takes over its settings unchanged. After the ISIN change is created, verify that name, ticker and stock exchange of the new security are correct, that it actually has historical price data and that the connectors deliver correct data, especially if its name ends with " (new ISIN)". Adjust the settings of the new security if necessary.
{{% /callout %}}

{{% callout style="info" title="Performance watchlist" %}}
The new instrument is not automatically added to the watchlist designated as performance. To add it, open the corresponding watchlist and use the **Add existing instrument** search dialog with the **With active holding** checkbox activated.
{{% /callout %}}

### Deleting an ISIN change
The administrator can remove an ISIN change via **right-click** → **Delete ISIN change**. This is only possible when the action is applied at no tenant. Once all tenants have reversed it, it can be deleted.

## User workflow

### Applying an ISIN change
Once an administrator has created an ISIN change, every affected tenant sees the action in their TreeTable with the status **Open**. To apply the change: **right-click** on the corresponding row → **Apply ISIN change...**. If several actions are open, [Apply security actions]({{% ref "/basedata/securityaction" %}}#PENDINGACTIONS) leads you through all of them in the right order.

GT first shows a preview and books nothing yet. At the top are the old and the new security, the action date, the ratio and the **Price of the old security** with its origin, see [Price of the pair](#price-of-the-pair). Below there is one row per securities account concerned with the old **Units**, the **Successor units**, a **Fraction** if there is one, the **Amount** in the currency of the cash account and, under **Later transactions**, the number of transactions that move to the new security. **Existing transactions** shows what GT has recognised as already carried out. The column **Booking** says what happens when you apply the change:

| Booking | Meaning |
|---|---|
| **Book sale and purchase** | GT creates the pair at the same value. |
| **Link own transactions, amounts stay** | You have already recorded sale and purchase yourself. |
| **Take over the earlier pair of the system and price it again** | A pair GT created earlier no longer belongs to any application. |
| **Already carried out, stays unchanged** | The change has already been made in the securities account. |
| **Only move later transactions** | There were no units in the account on the action date, but there are later transactions. |

Compare the units with the statement of your bank and choose **Apply ISIN change** in the dialog. If holdings, prices or transactions have changed since the preview was opened, GT books nothing and reloads the preview. Check it again in that case.

When applying, GT performs the following steps:
1. All existing transactions of the tenant on or after the action date that reference the old security are **reassigned to the new security**. This includes dividends, buy/sell transactions, and any other operations recorded after the ISIN change took effect.
2. GT determines the price of the pair, as a rule the closing price of the old security on the action date, see [Price of the pair](#price-of-the-pair).
3. For each affected securities account, a **sell transaction** for the old security and a **buy transaction** for the new security are generated based on the remaining pre-action-date holdings. Splits that took place after the purchase are taken into account.
4. If split factors are set (From quantity / To quantity not equal to 1:1), the unit count and price on the buy side are adjusted accordingly. If the same split is already recorded for the old security, GT counts it only once, see [ISIN change with a split](#isin-change-with-a-split).
5. If a **Price of cash settlement** is recorded and the conversion yields a fraction, this fraction of the new security is sold at the recorded price. Only whole units remain in the securities account, and the cash settlement is credited to the cash account.
6. The status changes to **Applied**.

#### ISIN change with a split
A reverse split with a new ISIN can appear in GT twice: as the split ratio of the ISIN change and as a split of the old security delivered by a data source. GT recognises the split of the old security as the same event if its ratio matches to within half a percent and its date is at most five days away from the action date. It then converts the units only once. The following table shows what GT books for a holding of 100 old units when five old units become one new unit:

| Split ratio of the ISIN change | Split of the old security | Sale old | Purchase new |
|------|------|------|------|
| 5 to 1 | none | 100 | 20 |
| 5 to 1 | 5 to 1 on the action date | 20 | 20 |
| none | 5 to 1 on the action date | 20 | 20 |
| none | none | 100 | 100 |

In the last row the split is missing altogether, and the new holding is too high. As an administrator, therefore check before saving whether the new ISIN also comes with a split. All other splits are independent of it and are counted in addition: if 100 units were bought and split 1 to 2 years before the ISIN change, GT transfers 200 units.

Once the ISIN change is recorded, this split stays with the old security even if the data source no longer delivers it. If the data source delivers it only later, GT adds it as long as no tenant has applied the ISIN change. It is not attributed to the new security again. As soon as a tenant has applied the ISIN change, the split cannot be changed by hand either until the application is reversed.

#### Several ISIN changes in succession
If the ISIN of a security changes several times, apply the actions in the order of their action dates. The easiest way is [Apply security actions]({{% ref "/basedata/securityaction" %}}#PENDINGACTIONS). GT also shows you the later actions and notifies you about them, even if you still hold only the oldest security. As long as an earlier action is open, the menu item for applying the later one is disabled and names the date of the action that comes first. Reversing works in the opposite order: the latest action first. The same applies when a merger or a spin-off follows the ISIN change.

#### ISIN change already carried out
Before booking, GT checks for every securities account whether the ISIN change has already been carried out there. This is the case when, at most ten days before or after the action date, the whole position of the old security was sold and the new security was bought in the same securities account. The purchased units must match the split ratio; a deviation of less than one unit is accepted, because banks settle fractions in cash. For such a securities account GT books no second pair, and a message states the number of these accounts.

A pair you entered yourself keeps its prices, amounts and comment. GT links it to the application, however, so that the reports treat it like a pair booked by GT, for example the [German tax help](#german-tax-help). A pair with the comment "System-Created" that GT created earlier and that no longer belongs to any application is taken over by the new application. GT prices it again: the sale receives the closing price of its day in the share basis traded at that time, the purchase the same amount. Older program versions had booked such pairs with the split-adjusted price.

#### Price of the pair
The sale and the purchase of a pair receive the same amount, so that the rebooking is value-neutral. GT prices the pair with the first price it finds in this order:
1. The closing price of the old security on the action date.
2. If that is missing and a **Price of cash settlement** is recorded, the exchange value of one old unit: the price of cash settlement times **To quantity** divided by **From quantity**. This requires the old and the new security to have the same currency.
3. If that is missing too, the last closing price of the old security before the action date. This applies only when no quotes follow it, that is when the quotes of the old security end before the action date. That is typical for a fund merger in which trading stops a few days before the exchange.

If GT had to fall back on the second or third stage, the message after applying names the price used and, for the third stage, its date. Check the generated transactions in that case. A pair that is taken over on a date other than the action date always receives the closing price of its own day.

{{% callout style="warning" title="Prerequisite" %}}
If GT finds none of these prices, the action cannot be applied. This happens when the old security has no closing price on the action date but further quotes follow, and no price of cash settlement in its currency is recorded. In that case, add a quote of the old security for the action date. If the change had already been carried out in every securities account, no price is needed.

If a securities account still holds units of the old security when the ISIN change is created and no such price exists, GT warns the administrator right after saving that applying it will fail.
{{% /callout %}}

### Reversing an ISIN change
An already applied ISIN change can be reversed via **right-click** → **Reverse ISIN change**. This deletes all automatically generated sell and buy transactions, including a pair that was taken over and the sale of a fraction. A pair you entered yourself remains and only loses its link. The transactions GT reassigned to the new security when applying the change go back to the old one; transactions you entered directly on the new security stay there. The status changes to **Reversed**. The action can then be applied again.

{{% callout style="warning" title="Check earlier applications" %}}
GT does not recalculate ISIN changes that are already applied. Up to and including version 0.40, GT disregarded splits of the old security. If your old security had a split between a purchase and the action date, or on the action date itself, a remainder may have stayed on the old security or the number of new units may be wrong. Compare the holding with the statement of your bank. If it does not match, reverse the ISIN change and apply it again.
{{% /callout %}}

### German tax help
The [German tax help]({{% relref "/reportportfolio/germantax" %}}) does not treat an applied ISIN change as a sale. The units of the old security pass to the new security with their purchase date and their cost in euro, and no gain arises. Only a later sale of the new security is taxed. If the old or the new security is a fund, the sums of these units stay without an amount, because a fund merger follows its own rules. The help calculates the sale of a fraction settled in cash like any other sale.

If you instead only record the change yourself as a sale of the old and a purchase of the new security, the help counts it as a disposal. The gain arises in the year of the change, and the new units count as bought on that day. Shares bought before 2009 lose their grandfathered status. If you apply the ISIN change afterwards, GT recognises your pair as [already carried out](#isin-change-already-carried-out) and links it to the application. From then on the help calculates it like a pair booked by GT. A cash settlement you booked within the sale is not calculated as the sale of a fraction: the whole units of the new security take over the whole cost.

{{% callout style="warning" title="Carry out an ISIN change through the security action" %}}
If you use the German tax help, always carry out an ISIN change through an ISIN change of the security actions. If the ISIN change does not exist yet, report it to the administrator. If you have already recorded the sale and the purchase yourself, apply the ISIN change anyway. The message afterwards states the number of securities accounts in which GT recognised your pair.
{{% /callout %}}

## Practical examples
Inverse and leveraged ETFs lose value over time due to the daily reset mechanism and so-called volatility decay. When the price falls too far, issuers perform a reverse split to maintain minimum exchange listing prices. In the USA, a reverse split requires a new CUSIP number and thus also a new ISIN, as the security structure changes substantially. Such ISIN changes with a simultaneous split are a typical use case for the GT function.

### Examples: ProShares inverse ETFs
| Name | Reverse split | Effective date | Old ISIN | New ISIN |
|------|---------------|----------------|----------|----------|
| ProShares Short QQQ (PSQ) | 1:5 | 2024-04-10 | US74347B7148 | US74349Y8378 |
| ProShares Short S&P500 (SH) | 1:4 | 2024-11-07 | US74347B4251 | US74349Y7537 |

### Recording in GT
For the **ProShares Short QQQ** example, the administrator would record the ISIN change as follows: select the instrument with ISIN US74347B7148 as the **Old security**, enter US74349Y8378 as the **New ISIN**, and set the **Action date** to 2024-04-10. Since a reverse split occurred simultaneously that turned five old units into one new unit, **From quantity** is set to 5 and **To quantity** to 1. When applied, GT then generates the corresponding sell and buy transactions with adjusted unit counts.

### Fund merger with cash settlement
When a fund is merged into another, investors receive an odd number of new units for every old unit. Often the bank delivers only whole units and pays out the fraction in cash. One example is the Swisscanto Physical Gold ETF (CH0044781232), which was merged into a ZKB Gold ETF in October 2023; one old unit became 3.3529068604 new units.

Since **From quantity** and **To quantity** are whole numbers, the ratio is written without a decimal point: **From quantity** 100000000 and **To quantity** 335290686. The **Action date** is the day the bank carried out the merger. **Price of cash settlement** takes the price at which the bank settled the fraction, 456.06 CHF in the example.

A securities account with 10 old units receives 33.529068604 new units value-neutrally when the change is applied. Right after that GT sells the fraction of 0.529068604 units at 456.06 CHF, and the cash account receives about 241.29 CHF. 33 units remain in the securities account. The gain or loss on the fraction is thereby realized, just as the bank settles it.

In the example the quotes of the old fund end on 18.10.2023, but the bank only exchanged the units on 23.10.2023. So there is no closing price for the action date. Because both funds are kept in Swiss francs, GT prices the pair with the exchange value derived from the price of cash settlement: 456.06 CHF times 3.35290686 gives about 1529.13 CHF per old unit.

{{% callout style="info" title="The price applies to all tenants" %}}
The **Price of cash settlement** belongs to the ISIN change and applies to every tenant who applies it. If your bank's settlement differs, adjust the generated sale of the fraction yourself after applying the change.
{{% /callout %}}

{{% callout style="tip" title="Act early" %}}
ISIN changes caused by reverse splits are often noticed late by users — for example, when historical price data is no longer updated or portfolio reports show implausible values. The longer the change goes unnoticed, the more transactions have been recorded under the old ISIN that would then need to be corrected manually. GT's ISIN change function automatically reassigns all affected transactions to the new security, saving a laborious manual correction process.
{{% /callout %}}
