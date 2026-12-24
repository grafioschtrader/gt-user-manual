---
title: "Security action"
date: 2026-12-21T12:00:00+01:00
draft: false
weight: 65
archetype: "default"
---
GT supports four types of security action. Use **ISIN changes**, **spin-offs**, **cash-and-stock mergers** and **security transfers** to record changes to your holdings together with the corresponding cash movements.

{{% callout style="info" title="Artificial transactions" %}}
GT can create sale and purchase transactions for the tenant. For a merger you can also connect your own bookings. This is an exception to the principle that only the user creates transactions. The reports recognize these system bookings: for an ISIN change and a security transfer, the [German tax help]({{% ref "/reportportfolio/germantax" %}}) carries the purchases forward with their purchase date and cost without showing a gain, and for a spin-off it divides the cost instead of calculating a sale. In Switzerland these transactions have no effect on tax calculations.
{{% /callout %}}

{{% callout style="info" title="Transaction limit" %}}
Because ISIN changes, spin-offs, mergers and security transfers create transactions, they are rejected when the client has already reached the [per-client transaction limit](../../transaction/). If the count is still below the limit, the action is carried out in full, even if this slightly exceeds the limit.
{{% /callout %}}

## Overview
Security actions are displayed as a **TreeTable** under **Base data** in the navigation tree. The tree has two root nodes:
+ **System actions**: System-wide actions created by an administrator. An **ISIN change** is recorded when a security receives a new ISIN, a **spin-off** when the shareholders of a company receive shares of one or more new companies. A spin-off can be expanded and shows one row per target security below it. An administrator records a **Cash-and-stock merger** when a buyer pays cash, shares or both. All affected tenants can apply the action to their holdings.
+ **Client Transfers**: User-initiated transfers of a security from one securities account to another within the same tenant.

Under **System actions** you see only the actions that concern your tenant. That is the case when a securities account holds units of the old security or of the parent on the action date, for an ISIN change also when you traded the old security after the action date, and for every action you have already applied. For a merger, the position at the end of the previous day determines eligibility. An administrator sees all system actions, because they create and maintain them. In the **View** menu, **Only actions that concern the own tenant** restricts the display to the actions of their own tenant.

Above the TreeTable an administrator also sees the button **Open hints**. It leads to the securities for which a data provider or another GTNet instance reports a security action that is not recorded yet, see [Open hints]({{% ref "/basedata/securityaction/hints" %}}).

## TreeTable columns
| Column | Description |
|--------|-------------|
| **Name** | Name of the action or the affected security. |
| **Action type** | **ISIN change**, **Spin-off** or **Cash-and-stock merger** (for system actions). |
| **Cost allocation** | Share of the cost basis that passes to the target security (for spin-offs). The row of the spin-off shows the sum over all targets. |
| **German tax treatment** | How the German tax help treats a merger or a spin-off target. |
| **Cash per old unit** | Cash portion of a merger in the old share’s currency, excluding proceeds from fractions. |
| **History basis** | Administrators only: whether the price source adjusted the parent's prices before the ex-date for the spin-off. **Undetermined** calls for a check, see [History basis]({{% ref "/basedata/securityaction/spinoff" %}}#HISTORYBASIS). |
| **Old ISIN** | The previous ISIN of the security; for a spin-off the ISIN of the parent. |
| **New ISIN** | The new ISIN of the security; for a spin-off the ISIN of the target. The row of the spin-off shows the ISINs of all targets shortened. |
| **Action date** | Date on which the action takes effect; for a spin-off the ex-date. For mergers GT uses the first successor closing price from this date through ten days later. If the closing price on the action date is missing for an ISIN change, see [Price of the pair]({{% ref "/basedata/securityaction/securityisinrename" %}}#price-of-the-pair). |
| **From quantity** | Split factor numerator — indicates how many old units are converted (e.g. 1 for a pure ISIN change). For a spin-off the number of parent shares, per target. |
| **To quantity** | Split factor denominator — indicates how many new units result (e.g. 1 for a pure ISIN change, 10 for a 1:10 split). For a spin-off the number of target shares allotted for them. |
| **Affected tenants (when created)** | Number of tenants that were affected when the action was created (for system actions). The value is not updated afterwards. |
| **Applied** | Number of tenants that have already applied the action. |
| **Status** | Current status of the action for the logged-in user. |
| **Units** | Number of transferred units (for transfers). |
| **Price** | Price used for the generated transactions. |

## Status values
+ **Open**: The action concerns your tenant and has not yet been applied to its holdings.
+ **Not affected**: The action does not concern your tenant; there is nothing to apply. Only an administrator who shows all system actions sees this status.
+ **Applied**: The action has been applied. For a merger, some accounts may have been skipped or existing bookings connected.
+ **Reversed**: The action was reversed after application; the generated transactions have been deleted.

## Detail pages
+ [ISIN change]({{% ref "/basedata/securityaction/securityisinrename" %}}): Describes the workflow when a security's ISIN is renamed.
+ [Spin-off]({{% ref "/basedata/securityaction/spinoff" %}}): Describes recording, applying and reversing a spin-off and how the cost basis is divided.
+ [Cash-and-stock merger]({{% ref "/basedata/securityaction/merger" %}}) explains the consideration and the decision for each securities account.
+ [Security transfer]({{% ref "/basedata/securityaction/securitytransfer" %}}): Describes transferring a security between securities accounts.
+ [Open hints]({{% ref "/basedata/securityaction/hints" %}}): Describes the work list of missing security actions for administrators.
