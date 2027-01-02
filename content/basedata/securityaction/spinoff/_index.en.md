---
title: "Spin-off"
date: 2026-12-28T12:00:00+01:00
lastmod: 2026-12-01T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
In a spin-off, shareholders of the parent company receive shares in one or more new companies. The number of parent shares stays the same. Part of their cost basis passes to the spun-off securities, called **target securities** in GT.

The following diagram shows the tasks of the administrator and the user, from recording the spin-off to applying it to your own securities accounts:

{{< mermaid >}}
sequenceDiagram
    participant A as Administrator
    participant S as System (GT)
    participant U as User

    A->>S: Record spin-off: parent, ex-date and<br/>one to ten targets with their ratio
    opt Propose allocations from closes
        S-->>A: Common price day, closing prices<br/>and estimated percentages
    end
    A->>S: Saves the cost allocations with their source<br/>and the German tax treatment
    opt Target not yet in GT
        S->>S: Looks it up at the data providers<br/>and saves it as a new security
    end
    S->>S: Counts the tenants holding the parent before the ex-date
    S->>S: Background task: read splits, decide history basis,<br/>reload the parent's price history
    S->>U: Notification by internal mail
    U->>S: Apply spin-off
    S-->>U: Preview per account and target: units,<br/>prices, amounts and existing transactions
    U->>S: Chooses Book, Connect own bookings<br/>or Skip per account and enters any withheld tax
    S->>S: Creates parent sale and repurchase and one purchase<br/>per target for each booked account
    S-->>U: Status: Applied
    opt Correction
        A->>S: Edit spin-off: new cost allocation
        S->>S: Reports calculate with the new percentages,<br/>the bookings stay unchanged
    end
{{< /mermaid >}}

## Record the spin-off
An administrator opens **Base data → Security action** and chooses **Record spin-off** from the context menu of the table. They select the parent and enter the ex-date. If a company spins off several companies on the same day, they all belong in the same spin-off, as in the [Vivendi example](#example-vivendi).

The table **Target securities** has one row per new company, up to ten. **Add a target from the instruments** takes over a security GT already knows. **Add a target by ISIN and trading currency** is meant for a security that is still missing: GT looks it up at the data providers when the spin-off is saved, starting from the parent's stock exchange, and creates it with name, ticker and connectors. If the lookup finds no listing, GT refuses to save. After saving, check the stock exchange and connectors of the newly created securities, especially when a target trades on a different exchange than the parent.

For each target the administrator enters the following:
- **From quantity** and **To quantity** give the ratio in the share basis of the ex-date. For a 4-to-1 spin-off, an account holding 100 parent shares receives 25 shares of the target.
- **Cost allocation** is the published share of the cost basis that passes to the target.
- **Allocation source** documents where this share comes from, for example Form 8937 of the US tax authority IRS or a notice of the company. The field takes free text of up to 255 characters. GT does not calculate with it, but it makes the share traceable later.
- **German tax treatment** and, if needed, a different **German tax cost allocation** determine how the German tax help calculates, see [Reports](#reports).

Below the table GT shows what is **Remaining with the parent** and what is **Remaining for German tax**. The cost allocations of all targets together must stay below 100 %, so that the parent keeps a cost basis. The same applies to the German shares of the targets with **Cost split** or **Undetermined**. A target with **Taxable distribution** or **Cost basis 0** uses up none of the parent's German tax cost.

If no published shares exist, **Propose allocations from closes** estimates all of them at once. GT searches the ten days from the ex-date for the first day on which the parent and all targets have a close and the required exchange rates exist. The share of a target is the value of its allotment divided by the value of the parent including all allotments on that day. The proposal is possible only for targets that are already saved. How GT handles a provider split and the parent's price history is described in [Provider split and price history of the parent](#HISTORYBASIS).

## Provider split and price history of the parent {#HISTORYBASIS}
Many data providers, such as Yahoo and EOD Historical Data, report a spin-off as a split of the parent on the ex-date and scale the parent's prices before the ex-date down by that factor. For General Electric, Yahoo reports a split of 1000 to 1281 on 2023-01-04 (GE HealthCare) and one of 1000 to 1253 on 2024-04-02 (GE Vernova). Stored as a split, the factor would multiply every share bought before the ex-date. 300 shares would become 384.3, and together with the bookings of the spin-off the value of the new shares would be counted twice.

For a parent with a recorded spin-off, GT therefore does not take over the split the connector delivers exactly on the ex-date. Splits on other days and splits entered by hand remain. GT stores the prices before the ex-date as they were traded on those days: if the price source scaled them down for the spin-off, GT multiplies them back by the history factor when loading them. The adjustment for real splits is kept. Without a recorded spin-off the provider's split remains, and GT treats the event approximately like a split. Deleting a spin-off restores that state together with the delivered price history.

### History basis
Whether a price history is scaled down for a spin-off depends on the price source and on the individual event, not on whether prices and splits come from the same connector. onvista, for example, delivers Pfizer adjusted for the Viatris spin-off, but Mercedes-Benz unadjusted for Daimler Truck. Yahoo adjusted the prices of Mercedes-Benz without reporting a split. EOD Historical Data adjusts only the close, while open, high and low stay as traded there. GT therefore keeps a **History basis** for each spin-off: **Unadjusted**, **Adjusted** with a **History factor**, or **Undetermined**. It applies to the price source of the parent for which it was decided.

GT decides the history basis every time before it reloads the parent's price history in full. If an administrator has set the history basis and it has not yet been applied, that setting applies. If the stored prices before the ex-date are known to be unadjusted, GT compares them with the newly delivered prices before and after the ex-date; the ratio gives the history factor exactly. The stored prices are known to be unadjusted when they were loaded before the ex-date was reached, or when they were already stored under a decided history basis. If no comparison is possible, an administrator's setting that has already been applied remains. Otherwise GT examines the price step on the ex-date in the delivered prices. The step decides only when it is clear: the rejected reading would have to imply a market move of at least 10 % and three times the other one. GT takes over a history factor in this case only if the split was reported by the same price source. In all other cases the history basis stays **Undetermined**, and GT stores the prices as the source delivers them.

{{< mermaid >}}
graph TD
    A[Full reload of the price history] --> B{History basis set by the<br/>administrator, not yet applied?}
    B -->|Yes| Z1[Administrator's setting]
    B -->|No| C{Stored prices before the<br/>ex-date known to be unadjusted?}
    C -->|Yes, comparison possible| Z2[History factor from comparing<br/>stored and delivered prices]
    C -->|No| D{Applied setting<br/>of the administrator?}
    D -->|Yes| Z1
    D -->|No| E{Clear price step<br/>on the ex-date?}
    E -->|Prices show the drop| Z3[Unadjusted]
    E -->|Prices scaled down,<br/>split from the same source| Z4[Adjusted with the<br/>factor of the split]
    E -->|not clear| Z5[Undetermined:<br/>prices as delivered]
{{< /mermaid >}}

If a price source reports the split before it has adjusted its price history, the delivered prices are still unadjusted. GT recognizes this and multiplies nothing. At the next full reload, the comparison with the stored prices finds the factor of the series adjusted in the meantime.

### What happens after recording
After a spin-off is recorded or deleted and after every change of the history basis, GT queues [background task 81]({{% relref "/admindata/taskdatachangemonitor/taskdescription/splitdividend/#JOB81" %}}). It reads the splits, decides the history basis, reloads the parent's price history and then rebuilds its holdings. While the task is waiting or running, GT refuses the preview and the application with a message. Try again after a few minutes.

The bookings of a spin-off use closing prices from its ex-date onward. These can be scaled down for a later spin-off of the same parent or of a target. GT therefore refuses the preview, the application and the proposal of allocations as long as such a later spin-off has the history basis **Undetermined**. An undetermined history basis of the spin-off itself blocks nothing. It can, however, leave the parent's prices before the ex-date too low, and the performance per security then shows a gain across the ex-date of about the value of the new shares.

### Check and set the history basis
The column **History basis** in the table of security actions shows the administrator where clarification is needed. In the **Edit spin-off** dialog, the button **Provider splits and history basis** shows the splits the split connector reports within ten days of the ex-date, the **Provider split factor** with its **Spin-off part of the provider factor**, the current history basis with its **History source of the decision**, and the **Price step of the stored history** and the **Price step of the delivered history**. A price step is shown with the market move it implies if the prices are adjusted or unadjusted. If the cost allocation was proposed from closes beforehand, the **Factor implied by the closes** appears as well. The same button is available when recording, as soon as parent and ex-date are chosen.

Under **History basis** the administrator chooses **Automatic**, **Unadjusted**, or **Adjusted** with the **History factor** by which the price source divided the prices before the ex-date. The factor of another connector's split can differ from the factor of the price source. Saving reloads the parent's price history, and the note of the spin-off records the change. A history basis that has been set applies only to the price source it was set for. If the parent's price source changes, GT decides again by itself. **Automatic** hands the decision back to GT.

### Example General Electric
General Electric takes prices and splits from Yahoo. The table shows the closing prices as Yahoo delivers them today and as GT stores them with the history factors 1.281 and 1.253:

| Date | Close from Yahoo | History factor | Stored close |
|------|-----------------:|----------------|-------------:|
| 2023-01-03 | 52.94 | 1.281 × 1.253 | 84.98 |
| 2023-01-04 | 56.03 | 1.253 | 70.20 |
| 2024-04-01 | 139.95 | 1.253 | 175.36 |
| 2024-04-02 | 136.47 | 1 | 136.47 |

If the price history was loaded before both ex-dates, comparing the stored with the delivered prices gives both factors exactly. If it was loaded only afterwards, the price step decides. A securities account with 300 shares bought on 2022-12-01 receives 100 shares of GE HealthCare and 75 shares of GE Vernova and keeps its 300 shares of General Electric.

### Real split on the ex-date
If a real split falls on the ex-date, the provider delivers both events as a single figure. Enter the real split by hand for the parent in that case. GT divides the provider's factor by this split and uses only the remainder as the history factor of the spin-off. With a split of 1 to 2, a securities account holding 100 shares is thus entitled to the new shares for 200 shares. The dialog shows the provider split factor next to the factor implied by the closes, so such a combined figure stands out. Do not enter a split by hand for the spin-off itself, because GT never drops a split entered by hand.

## Review the preview and apply
A spin-off affects your holdings only once you apply it for your tenant. Every user can do this for their own tenant; no administrator rights are needed. In the table of security actions, right-click the row of the spin-off and choose **Apply spin-off...**. If the spin-off is already applied in your tenant, the menu offers **Reverse spin-off** and **Withheld tax of the spin-off...** instead.

When it opens, the dialog loads the preview by itself; you do not have to trigger anything. From top to bottom it shows:

- **Action date** and **Parent closing price**: the ex-date and the parent's close on that day.
- The table of targets with ratio, close, price date, exchange rate to the parent's currency, cost allocation and German treatment.
- One row per securities account that holds the parent on the ex-date, with **Securities account**, **Parent units**, **Currency Cashaccount**, the exchange rate **Parent → cash currency** and the amounts of **Spin-off parent sale** and **Spin-off parent repurchase**. The column **Existing transactions** lists own transactions of the parent around the ex-date, such as a sale with repurchase recorded by hand. If GT has recognised your own bookings of the spin-off completely, they are at the top there under **Transactions to link**. In the column **Decision** you choose **Book**, **Connect own bookings** or **Skip**.
- Expanded, the account row shows for each target the units, fraction, exchange rate, amount and, under **Own booking**, whether GT found an own booking of this target near the ex-date (**Recorded**) or not (**Missing**). In the same row you enter a withheld tax, see below.
- At the bottom the button **Apply spin-off**.

If no securities account of your tenant holds the parent on the ex-date, the dialog reports "No holdings of the affected security found". Then check that the purchase is recorded before the ex-date. If the parent has no close on the ex-date, it reports "No closing price found for the action date".

Make a decision for each securities account. It applies to all targets of the account together, because booking only some of them would distort the parent's cost basis.

| Decision | When GT proposes it | Effect |
|---|---|---|
| **Book** | There are no own bookings. | GT creates the bookings of the spin-off and divides the cost basis. |
| **Connect own bookings** | Exactly one matching purchase is recorded for every target. | GT assigns your bookings to the spin-off. Units, amounts and notes stay unchanged. |
| **Skip** | Only a part is recorded, several purchases match, or the units match only roughly. | GT books nothing and leaves your bookings as they are. |

If you choose **Book** despite own bookings, GT asks for confirmation, because the spin-off would otherwise count twice. Delete your own bookings first. **Skip** is a decision as well: the spin-off then counts as applied. If you do not want to decide yet, close the dialog.

### Connecting own bookings {#LINKOWNBOOKINGS}
If you have already recorded the spin-off yourself, you do not have to delete anything. For each target GT recognises a purchase on the ex-date or in the ten days after it whose units match the entitlement. If your bank did not book a fraction, the whole part counts as well: with an entitlement of 10.25 units, purchases of 10.25 and of 10 units match. If you also sold and repurchased the whole position of the parent on one day, these two bookings belong to it too.

{{% callout style="warning" title="The cost basis is not divided" %}}
Connected bookings remain ordinary purchases and sales. No share of the parent's cost basis passes to the targets, and the [German tax help]({{% ref "/reportportfolio/germantax" %}}) calculates with the amounts you have recorded. If you want the cost basis divided, delete your own bookings and choose **Book**.
{{% /callout %}}

With **Apply spin-off** GT carries out your decisions and reports how many accounts were booked and how many skipped. For each booked account GT creates, in one step, a sale and repurchase of the parent and one purchase per target. GT converts a target in another currency into the cash account currency with the exchange rate. Together the bookings leave the cash account balance unchanged, except for any withheld tax. Record the sale of any fractional shares separately when it appears on your statement. If holdings or prices have changed since the preview was opened, for example through the daily price update, GT books nothing and reloads the preview by itself. Your decisions and entered taxes are kept. Check the preview and choose **Apply spin-off** again.

### Withheld tax
If the bank withheld tax on a target with the treatment **Taxable distribution**, enter the amount in the expanded row under **Tax (every kind)**, in the currency of the cash account. GT records it with the purchase of this target and charges it to the cash account. Like the withholding tax of a dividend, it reduces the income of the position and is not part of the cost basis. To change the amount later, use **Withheld tax of the spin-off** on the applied spin-off, for example to set it to 0 after a refund.

## Cost basis and corrections
GT divides the cost basis by the recorded percentages. All targets receive their share of the same parent cost basis immediately before the ex-date; the order of the rows does not matter. With FIFO or LIFO, each new lot inherits the date of its original purchase. With average cost, GT divides the part of the selected holdings' pooled cost attributable to the account. The spin-off itself realizes no gain.

An administrator can correct a spin-off through **Edit spin-off**. As long as no tenant has applied it, they may add or remove targets and change ratios. Afterwards only cost allocation, source, German treatment, German cost allocation, note and history basis can be changed. Parent and ex-date always stay the same. Changing them requires deleting the spin-off and recording it again, which is possible only when it is applied at no tenant. A spin-off that every tenant has reversed can be deleted. The note of the spin-off records every change with the ISIN of the target concerned. The recorded prices stay on the bookings. Reports use the corrected cost basis, including when they recalculate gains on sales from earlier years.

## Reverse the spin-off
**Reverse spin-off** removes all associated system transactions of the securities account, including the purchases of all targets and any recorded tax. Own bookings you have connected remain and only lose the connection. You can connect them again afterwards. A later booking of a target in the same account, including the sale of fractional shares, and another applied security action for a target prevent this. The message names the date and the security you have to reverse first. You can then correct the original bookings and apply the spin-off again.

## Reports
In the [Position chart]({{% ref "/watchlistinstrument/positionchart" %}}) the number of parent shares stays the same across the ex-date. Invested capital passes to the targets at its historical cost, each receiving the part that matches its share. This applies in the main currency as well and creates no realized result. For a target this cost counts as its purchase. The market value of the new shares leaves the parent as one single outflow, also in [Performance by security]({{% ref "/reportportfolio/securityperiodperformance" %}}). The parent's price drop on the ex-date therefore does not appear as a loss.

The [German tax help]({{% ref "/reportportfolio/germantax" %}}) follows the **German tax treatment** the administrator records for each target. With **Cost split**, the allocated share of each purchase's euro cost passes to the target and the purchase date stays. Holdings bought before 2009 therefore keep that status for the target as well. If the share relevant for German tax differs from the published one, the administrator enters it under **German tax cost allocation**. With **Taxable distribution**, the market value of the new shares counts as a dividend, recorded withheld tax appears as its tax, and the target counts as bought on the ex-date. With **Cost basis 0**, the parent keeps its whole tax cost, the new shares count as bought on the ex-date for 0 EUR, and their sale is fully taxable. Some German banks book a foreign spin-off this way. The tax help points this out with a notice; the economic cost allocation stays unaffected. If tax is recorded on a target that is not taxed as a distribution, for example after a change of the treatment, the tax help points this out as well. As long as the treatment is **Undetermined**, the tax help calculates as for a cost split but shows later sales of both securities without an amount. Compare the treatment with your bank statement.

A simulation takes over the spin-off with the portfolio. The cost basis of all securities involved is the same in the simulation as in the tenant it was created from. The copied spin-off cannot be reversed in the simulation.

## Example Vivendi
On 2024-12-16 Vivendi spun off three companies at the same time. For each Vivendi share, shareholders received one share each of Canal+, Havas and Louis Hachette Group and kept their Vivendi share. Canal+ trades on the London Stock Exchange in pounds, Havas on Euronext Amsterdam and Louis Hachette Group on Euronext Growth Paris in euros. Vivendi calls Canal+ and Louis Hachette Group partial demergers and Havas a distribution in kind.

The administrator records one single spin-off with the parent Vivendi, the ex-date 2024-12-16 and three rows in the table **Target securities**. Vivendi announced the opening prices of the new shares on 2024-12-16 as their cost basis, for Canal+ converted at the European Central Bank's exchange rate of 2024-12-13. Together with Vivendi's own opening price of 2.40 EUR they give the cost allocations:

| Target | From quantity | To quantity | Opening price | Cost allocation | German tax treatment |
|--------|--------------:|------------:|--------------:|----------------:|----------------------|
| Canal+ | 1 | 1 | 2.90 GBP = 3.49 EUR | 39.26 % | Cost split |
| Havas | 1 | 1 | 1.80 EUR | 20.25 % | Taxable distribution |
| Louis Hachette Group | 1 | 1 | 1.20 EUR | 13.50 % | Cost split |

The share of Canal+ is 3.49 / (2.40 + 3.49 + 1.80 + 1.20) = 39.26 %. Below the table GT shows **Remaining with the parent** 26.99 %. Because Havas as a distribution uses up no German tax cost, **Remaining for German tax** is 47.24 %. A reference to Vivendi's notice of 2024-12-16 with the opening prices is suitable as **Allocation source**. The German treatment follows Vivendi's distinction. German banks did not treat the allotments uniformly, so compare the treatment with your statement.

{{% callout info %}}
Havas consolidated its shares 10 to 1 in November 2025 and changed its ISIN in the process. The former ISIN NL0015002AH0 was last traded on 2025-11-17; from 2025-11-18 Havas is listed on Euronext Amsterdam under NL0015002K83. The data providers find Havas only under the new ISIN, so a lookup with NL0015002AH0 finds no listing. Create Havas beforehand as a security with the ISIN NL0015002K83, active from 2024-12-16, and take it over with **Add a target from the instruments**. GT takes over the consolidation as a split from the split connector; from 2025-11-18 the 350 Havas shares become 35 by calculation.
{{% /callout %}}

Yahoo delivers Vivendi's prices before the ex-date scaled down without reporting a split, for example a close of 1.82 EUR for 2024-12-13. If the price history was loaded only after the ex-date, the history basis therefore stays **Undetermined**. The administrator then sets **Adjusted** with the history factor obtained by dividing the close traded on the exchange on 2024-12-13 by Yahoo's close, see the section **Check and set the history basis**.

A securities account holding 350 Vivendi shares bought before the ex-date receives 350 shares each of Canal+, Havas and Louis Hachette Group and keeps its 350 Vivendi shares. GT books five transactions: sale and repurchase of Vivendi and one purchase of each of the three targets, the purchase of Canal+ converted from pounds into the cash account currency. If the bank withheld tax on the Havas shares, enter the amount in the expanded row for Havas. Afterwards Vivendi carries 26.99 % of the previous cost basis, Canal+ 39.26 %, Havas 20.25 % and Louis Hachette Group 13.50 %, all with the original purchase date. In the German tax help, Canal+ and Louis Hachette Group take over 39.26 % and 13.50 % of the euro cost with the purchase date, Vivendi keeps 47.24 %, and Havas counts as a dividend at its market value on the ex-date.

## Why these bookings?
A spin-off moves cost from the parent to the targets without any cash flowing. GT has no transaction type of its own for this. Such a type would have to be understood by every part of the application: the check of units, the holdings and cash balances, the import and export of transactions, the transaction list and every report. Instead, GT books ordinary transactions per securities account, a sale and a repurchase of the parent and one purchase per target, that together leave the cash balance unchanged. Everything that calculates with purchases and sales therefore stays correct without any change.

The bookings are valued at market values of the ex-date. The parent is sold at its price before the spin-off, which is the ex-date close plus the value of the new shares of all targets, and bought back at the ex-date close. Exactly the market value of the new shares thus leaves the parent and arrives at the targets. The cost basis is divided by the recorded percentages only when a report is calculated. The calculations recognize the bookings by their role and do not treat them as a sale and purchases. That is why nothing has to be rebooked when an administrator corrects the percentage or you change the cost basis method.

An example with one target: an account holds 100 parent shares with a cost basis of 5800. The ratio is 4 to 1, the cost allocation 20 %, and the ex-date closes are 64 for the parent and 48 for the child. The sale price of 76 is the close of 64 plus a quarter of 48. The three bookings cancel out on the cash account while 20 % of the cost basis moves to the child:

{{< mermaid >}}
graph LR
    M1["Parent before the ex-date<br/>100 shares, cost 5800"] -->|"Sale 100 × 76 = +7600"| K["Cash account<br/>balance unchanged"]
    K -->|"Repurchase 100 × 64 = −6400"| M2["Parent after the ex-date<br/>100 shares, cost 4640"]
    K -->|"Purchase 25 × 48 = −1200"| T["Child security<br/>25 shares, cost 1160"]
    M1 -.->|"20 % of the cost, purchase dates kept"| T
{{< /mermaid >}}

The price of this approach: the bookings appear in the transaction list. They cannot be changed or deleted individually; only **Reverse spin-off** removes them together. GT also rejects a change to an earlier parent booking that would alter the units on the ex-date. In that case reverse the spin-off, correct the booking and apply the spin-off again.

## Limitations
- A spin-off has at most ten targets. Only one spin-off per parent and ex-date is possible.
- The decision applies to all targets of a securities account together. A single target can neither be booked nor connected on its own.
- Allocations can be proposed from closes only for saved targets.
- The preview does not show how the parent's cost basis in the account changes. You see the effect in the reports after booking.
- Withheld tax is possible only for a target with the treatment **Taxable distribution** and at most up to the amount of its purchase.
- A split-up, in which the parent dissolves into several successors, and an exchange of parent shares for new shares are not spin-offs in the sense of this action.
- A securities account holding a short position in the parent receives no new shares.
- If a target has no closing price on the ex-date, GT uses the first close of the following ten days. On the days without a price, its value is missing from the portfolio's daily values.
- As long as the history basis of a spin-off is **Undetermined**, GT stores the parent's prices before the ex-date as the price source delivers them. A spin-off whose new shares make up less than about 10 % of the parent's value is decided only by the comparison with stored prices or by the administrator.
- GT takes over a provider split that does not fall exactly on the ex-date as a split. The **Edit spin-off** dialog lists the splits around the ex-date.
- A real split on the ex-date must be entered by hand. If it is missing, it is also missing from the entitled number of shares.
- Prices from the archive that are added after a change of the price source keep the history basis under which they were archived.
- GT does not take over prices another GTNet participant delivers for a parent before the latest ex-date, because their history basis is unknown. Only the connector fills those days.
- The trading volume before the ex-date stays as the price source delivers it. With EOD Historical Data and Alpha Vantage the close keeps its dividend adjustment; GT removes only the history factor of the spin-off.
- A correction of the cost allocation applies retroactively, also to realized gains and to the tax help of earlier years.
- Record the cash payment for fractional shares yourself as a sale.
