---
title: "Cash-and-stock merger"
date: 2026-12-16T12:00:00+01:00
draft: false
weight: 15
archetype: "default"
---
In a takeover you may receive cash, shares of the buyer or both for each old share. Use **Security Action** under **Base data** for all three cases. For a fund merger use [ISIN change]({{% relref "/basedata/securityaction/securityisinrename" %}}).

## Example with Slack and Salesforce
On 21 July 2021 Salesforce (US79466L3024) acquired Slack Technologies (US83088V1026). Each Slack share entitled its holder to USD 26.79 and 0.0776 Salesforce shares. If you held 100 Slack shares at the end of the previous day, you were entitled to USD 2,679 and 7.76 Salesforce shares. If your bank settled the fraction in cash, seven shares remained in your account. The proceeds from selling the other 0.76 shares were added to the cash portion.

## Create merger
As an administrator, select **Create merger** from the context menu of **System actions**. Use the search to select the **Acquired security** and enter the **Action date**. You can record one merger per acquired security.

| Consideration | What to enter |
|---|---|
| Cash only | Enter **Cash per old unit** and leave **New ISIN** empty. The successor fields remain disabled. |
| Shares only | Enter **New ISIN**, **Successor currency** and the exchange ratio. Leave the cash amount empty. |
| Cash and shares | Enter the successor details and the cash amount per old share. |

The cash amount is in the currency of the old share. If the buyer pays in a different currency, convert the amount and document the conversion in the note. This action does not support a choice between cash and shares or withholding tax on the cash portion.

For Slack, enter 0.0776 in **Ratio as a decimal**. GT fills in 1250 for **From quantity** and 97 for **To quantity**. You can also enter the two whole numbers directly. This preserves the exact ratio when six decimal places are insufficient.

**Price of cash settlement** is the price of one whole successor share in its trading currency. Leave it empty if the bank credits fractional shares to the account. See [German tax help]({{% relref "/reportportfolio/germantax" %}}#merger) for **German tax treatment of the merger**.

If your installation is part of [GTNet]({{% relref "/admindata/gtnet" %}}), you do not always have to gather a merger yourself. If another instance recorded it for a public security, the [instrument defects]({{% relref "/watchlistinstrument/instrumentdefects" %}}#security-action-or-earlier-end) offer it as a suggestion as soon as the security has a defect. **Adopt security action** opens this dialog already filled in. You decide the German tax treatment yourself.

GT looks up the successor by ISIN and currency and tries to create it from provider data if necessary. GT uses the first available closing price from the action date up to and including ten days later. If no price is available, load the successor’s price history before applying the merger.

Use **Edit merger** to correct the terms. The action type and the acquired security remain fixed. While any tenant has applied the merger, you can change only the German tax treatment and the note.

## Apply merger
Select the merger under **System actions** and choose **Apply merger**. Compare the preview with your bank statement. The entitlement is based on your position at the end of the previous day. Booking amounts are in the currency of the cash account. Check the proposed **Decision** for each securities account.

| Decision | Effect |
|---|---|
| **Book** | GT sells the old shares, buys any successor shares and sells the fraction at the settlement price if specified. The cash account receives the cash portion and any proceeds from the fraction. |
| **Connect own bookings** | This choice appears only if GT identified your sale and, where applicable, your purchase of successor shares. Your amounts, prices and notes stay unchanged. |
| **Skip** | GT leaves the account unchanged. Check your existing transactions if GT recognized only part of the merger or found another sale. |

A sale of the old security on or after the action date prevents a second automatic booking in that account. Correct any purchase of the old security on or after that date before applying the merger. If prices or holdings have changed since the preview opened, review the refreshed preview and confirm again.

## Reverse merger
Select **Reverse merger** and confirm. GT removes your tenant’s system bookings and disconnects your own bookings, which remain in place. If a later sale needs the shares you received or another security action depends on the merger, resolve that dependency first.
