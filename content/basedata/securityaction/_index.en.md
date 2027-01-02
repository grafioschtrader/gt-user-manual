---
title: "Security action"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 65
archetype: "default"
---
GT supports four types of security action. Use **ISIN changes**, **spin-offs**, **cash-and-stock mergers** and **security transfers** to record changes to your holdings together with the corresponding cash movements.

{{% callout style="info" title="Artificial transactions" %}}
GT can create sale and purchase transactions for the tenant. If you have already booked an event yourself, GT connects your bookings to the action instead of creating its own. This is an exception to the principle that only the user creates transactions. The reports recognize these system bookings: for an ISIN change and a security transfer, the [German tax help]({{% ref "/reportportfolio/germantax" %}}) carries the purchases forward with their purchase date and cost without showing a gain, and for a spin-off it divides the cost instead of calculating a sale. In Switzerland these transactions have no effect on tax calculations.
{{% /callout %}}

{{% callout style="info" title="Transaction limit" %}}
Because ISIN changes, spin-offs, mergers and security transfers create transactions, they are rejected when the client has already reached the [per-client transaction limit](../../transaction/). If the count is still below the limit, the action is carried out in full, even if this slightly exceeds the limit.
{{% /callout %}}

## Overview
You find the security actions under **Base data** in the navigation tree. The view consists of two tables:
+ **Security Action**: System-wide actions created by an administrator. An **ISIN change** is recorded when a security receives a new ISIN, a **spin-off** when the shareholders of a company receive shares of one or more new companies. A spin-off can be expanded and shows one row per target security below it. An administrator records a **Cash-and-stock merger** when a buyer pays cash, shares or both. All affected tenants can apply the action to their holdings.
+ **Client Transfers**: User-initiated transfers of a security from one securities account to another within the same tenant.

In the table **Security Action** you see only the actions that concern your tenant. That is the case when a securities account holds units of the old security or of the parent on the action date, for an ISIN change also when you traded the old security after the action date, and for every action you have already applied. For a merger, the position at the end of the previous day determines eligibility. An administrator sees all actions, because they create and maintain them. In the **View** menu, **Only actions that concern the own tenant** restricts the display to the actions of their own tenant. GT remembers this setting in the browser, so it still applies the next time the view is opened.

An administrator records a new action from the context menu of the table or from the **Edit** menu. No row has to be selected for this. If a row is selected, the dialog opens with its security: with the new security after an ISIN change or merger, with the parent for a spin-off, and with the present security for a group. Another security can be chosen in the dialog.

Above the table an administrator also sees the button **Open hints**. It leads to the securities for which a data provider or another GTNet instance reports a security action that is not recorded yet, see [Open hints]({{% ref "/basedata/securityaction/hints" %}}).

### Several actions of one security
The actions are shown in a **TreeTable**, the newest first. With more than 20 entries GT divides them into pages. Below the table you choose whether a page shows 20, 30, 50 or 100 entries; a group counts as one entry. GT remembers this choice in the browser as well. Over the years a security can have several actions, for example a new ISIN with every reverse split. From two actions on, GT combines them into a group under the original security, which you can expand. A single action stands in the table without a group.

+ The group row shows the present name with the number of actions in brackets, the original and the present ISIN, and the date of the newest action.
+ Its status is **Open** as soon as your tenant still has to apply one of the actions. You can apply only the individual actions in the group.
+ Only ISIN changes connect actions to a group. Spin-offs and mergers stand with the security they start from. Later actions of the target security form an entry of their own.

## Applying open actions one after the other {#PENDINGACTIONS}
If open actions concern you, the button **Apply security actions** with their number is shown above the table. It opens a dialog that leads you through actions that belong together, for example an ISIN change and two later spin-offs of the same company. This saves you from working out the right order yourself. If the actions concern several securities, choose the security at the top.

```mermaid
graph TD
    A["Apply security actions"] --> B["Preview of the next step"]
    B --> C{"Is it right?"}
    C -- yes --> D["Apply"]
    C -- "do not decide yet" --> E["Later: step stays open"]
    D --> F{"Further step?"}
    F -- yes --> B
    F -- no --> G["Everything applied"]
```

The dialog lists all steps by date and shows the preview of the first open one. It is the same as from the context menu of the single action: for the [ISIN change]({{% ref "/basedata/securityaction/securityisinrename" %}}#applying-an-isin-change), the [spin-off]({{% ref "/basedata/securityaction/spinoff" %}}#review-the-preview-and-apply) and the [merger]({{% ref "/basedata/securityaction/merger" %}}#apply-merger). There is no preview of later steps, because their number of units follows from the step before. You can stop after each step. The applied steps stay booked, and the next time the dialog continues at the first open step.

{{% callout style="warning" title="Later is not the same as Skip" %}}
**Later** closes the dialog, and the step stays open. **Skip** in the preview of a spin-off or merger, in contrast, is a decision: GT books nothing for this securities account, and the action then counts as applied. The only way to take this back is to reverse the action.
{{% /callout %}}

Sometimes a step cannot be applied yet, and the dialog states the reason. If GT is reloading the prices of the parent, wait a few minutes and choose **Try again**. If the [history basis]({{% ref "/basedata/securityaction/spinoff" %}}#HISTORYBASIS) of a later spin-off is missing, an administrator has to determine it first.

## Columns of the security actions
| Column | Description |
|--------|-------------|
| **Name** | Name of the action or the affected security. |
| **Action type** | **ISIN change**, **Spin-off** or **Cash-and-stock merger**. |
| **Cost allocation** | Share of the cost basis that passes to the target security (for spin-offs). The row of the spin-off shows the sum over all targets. |
| **German tax treatment** | How the German tax help treats a merger or a spin-off target. |
| **Cash per old unit** | Cash portion of a merger in the old share’s currency, excluding proceeds from fractions. |
| **History basis** | Administrators only: whether the price source adjusted the parent's prices before the ex-date for the spin-off. **Undetermined** calls for a check, see [History basis]({{% ref "/basedata/securityaction/spinoff" %}}#HISTORYBASIS). |
| **Old ISIN** | The previous ISIN of the security; for a spin-off the ISIN of the parent. |
| **New ISIN** | The new ISIN of the security; for a spin-off the ISIN of the target. The row of the spin-off shows the ISINs of all targets shortened. |
| **Action date** | Date on which the action takes effect; for a spin-off the ex-date. For mergers GT uses the first successor closing price from this date through ten days later. If the closing price on the action date is missing for an ISIN change, see [Price of the pair]({{% ref "/basedata/securityaction/securityisinrename" %}}#price-of-the-pair). |
| **From quantity** | Split factor numerator — indicates how many old units are converted (e.g. 1 for a pure ISIN change). For a spin-off the number of parent shares, per target. |
| **To quantity** | Split factor denominator — indicates how many new units result (e.g. 1 for a pure ISIN change, 10 for a 1:10 split). For a spin-off the number of target shares allotted for them. |
| **Affected tenants (when created)** | Number of tenants that were affected when the action was created. The value is not updated afterwards. |
| **Applied** | Number of tenants that have already applied the action. |
| **Status** | Current status of the action for the logged-in user. |

The **Client Transfers** table shows **Name**, **Transfer date**, **Units** and the **Price** used for the generated transactions.

## Status values
+ **Open**: The action concerns your tenant and has not yet been applied to its holdings.
+ **Not affected**: The action does not concern your tenant; there is nothing to apply. Only an administrator who shows all actions sees this status.
+ **Applied**: The action has been applied. For spin-offs and mergers some securities accounts may have been skipped, and for all three kinds own bookings may have been connected.
+ **Reversed**: The action was reversed after application; the generated transactions have been deleted. Own bookings that were connected remain.

## Detail pages
+ [ISIN change]({{% ref "/basedata/securityaction/securityisinrename" %}}): Describes the workflow when a security's ISIN is renamed.
+ [Spin-off]({{% ref "/basedata/securityaction/spinoff" %}}): Describes recording, applying and reversing a spin-off and how the cost basis is divided.
+ [Cash-and-stock merger]({{% ref "/basedata/securityaction/merger" %}}) explains the consideration and the decision for each securities account.
+ [Security transfer]({{% ref "/basedata/securityaction/securitytransfer" %}}): Describes transferring a security between securities accounts.
+ [Open hints]({{% ref "/basedata/securityaction/hints" %}}): Describes the work list of missing security actions for administrators.
