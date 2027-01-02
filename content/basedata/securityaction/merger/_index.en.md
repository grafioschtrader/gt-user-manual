---
title: "Cash-and-stock merger"
date: 2026-12-25T12:00:00+01:00
draft: false
weight: 15
archetype: "default"
---
In a takeover you may receive cash, shares of the buyer or both for each old share. Use **Security Action** under **Base data** for all three cases. For a fund merger use [ISIN change]({{% relref "/basedata/securityaction/securityisinrename" %}}).

## Example with Slack and Salesforce
On 21 July 2021 Salesforce (US79466L3024) acquired Slack Technologies (US83088V1026). Each Slack share entitled its holder to USD 26.79 and 0.0776 Salesforce shares. If you held 100 Slack shares at the end of the previous day, you were entitled to USD 2,679 and 7.76 Salesforce shares. If your bank settled the fraction in cash, seven shares remained in your account. The proceeds from selling the other 0.76 shares were added to the cash portion.

## Create merger
As an administrator, select **Create merger** from the context menu of the table **Security Action**. Use the search to select the **Acquired security** and enter the **Action date**. You can record one merger per acquired security.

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
Select the merger in the table **Security Action** and choose **Apply merger**. Compare the preview with your bank statement. The entitlement is based on your position at the end of the previous day. Booking amounts are in the currency of the cash account. Check the proposed **Decision** for each securities account.

| Decision | Effect |
|---|---|
| **Book** | GT sells the old shares, buys any successor shares and sells the fraction at the settlement price if specified. The cash account receives the cash portion and any proceeds from the fraction. |
| **Connect own bookings** | This choice appears only if GT identified your sale and, where applicable, your purchase of successor shares. Your amounts, prices and notes stay unchanged. |
| **Skip** | GT leaves the account unchanged. Check your existing transactions if GT recognized only part of the merger or found another sale. |

A sale of the old security on or after the action date prevents a second automatic booking in that account. Correct any purchase of the old security on or after that date before applying the merger. If prices or holdings have changed since the preview opened, review the refreshed preview and confirm again.

## Change of the trading currency with the same ISIN {#currencychange}
An exchange can change the trading currency of a security while the ISIN stays the same. Your units remain unchanged and no money is paid. In GT, however, a security has exactly one currency. The new trading currency therefore needs a security of its own with the same ISIN, and you transfer the holding with a merger. The [ISIN change]({{% relref "/basedata/securityaction/securityisinrename" %}}) is not suitable because it keeps the trading currency.

One example is the Xtrackers MSCI Europe UCITS ETF 1C (LU0274209237). On 7 December 2023, SIX Swiss Exchange changed its trading from EUR to CHF. 100 units in EUR became 100 units in CHF.

| Field | What to enter |
|---|---|
| **Acquired security** | The security in the previous trading currency, EUR in the example |
| **Action date** | The first trading day in the new currency, 7 December 2023 in the example |
| **New ISIN** | The same ISIN as before |
| **Successor currency** | The new trading currency, CHF in the example |
| **From quantity** and **To quantity** | 1 each |
| **Cash per old unit** and **Price of cash settlement** | Leave empty |

When you apply the merger, GT books a sale in the old currency and a purchase in the new currency at the same value, converted at the exchange rate of the action date. The cash account stays unchanged. The cost basis of the new security starts with this purchase. The gain or loss accrued until then appears in the [realized gains]({{% relref "/reportportfolio/realizedgains" %}}) as a **System booking**, although nothing was sold on the market.

{{% notice style="warning" %}}
Do not change the currency of the existing security. Its earlier prices and transactions would then be read in the wrong currency. Also check the prices around the change: a data provider may deliver the prices of both currencies in the same price series. Delete the prices of the old security from the action date onwards, and let the new security start on that day.
{{% /notice %}}

## Reverse merger
Select **Reverse merger** and confirm. GT removes your tenant’s system bookings and disconnects your own bookings, which remain in place. If a later sale needs the shares you received or another security action depends on the merger, resolve that dependency first.
