---
title: "Trading outside active range"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 70
aliases: ["/admindata/securityoutsideactiverange/"]
archetype: "default"
---
Every security has an active range from **Trading from** to **Active until date**. Only for these days do the quote providers deliver prices. If a transaction lies before or after this range, or a client still holds the security after the **Active until date**, the [period performance]({{% relref "/reportportfolio/periodperformance" %}}) lacks prices that cannot be loaded. The client sees these days marked orange in the view [Missing End-of-Day Quotes]({{% relref "/reportportfolio/periodperformance/missingeod" %}}). The view **Trading outside active range** lists these cases across all clients. You find it under **Administrative data** in the entry **Admin only** as the tab **Trading outside active range**. Only administrators see it.

Only the transactions and holdings of ordinary clients are considered. Simulation environments do not count, because they merely repeat the data of their client. A security disappears from the list as soon as its active range covers all transactions and no holding remains open after the end.

## Securities
The upper table shows one row per security with **Name**, **ISIN**, **Currency**, **Trading from** and **Active until date**. **First outside** and **Last outside** give the earliest and the latest transaction date outside the range, that is the days the range would have to include. **Before start** and **After end** count the transactions of all clients before and after the range, **Open after end** the holdings still open after the end, and **Clients** the number of clients concerned.

**Max. days outside** is the largest number of days a transaction lies before **Trading from** or after the **Active until date**. The table is sorted by this column in descending order. A redemption booked one or two days after the last trading day gives a small value and is the normal case for bonds held as a direct investment. A value of several weeks, on the other hand, points to a wrong active range or a wrong transaction date. If a security only has holdings open after the end, the column stays empty.

In addition, the cells of **Trading from** and **Active until date** are tinted the redder, the further a transaction lies before or after that date. This shows at once at which end of the range the problem lies. One or two days give a pale red; from about two months on the cell is fully red.

## Transactions and open positions
When you select a security, the lower table shows its transactions outside the range and its holdings open after the end. The column **Kind** distinguishes **Transaction before start**, **Transaction after end** and **Open after end**. It also shows **Client name**, **Nickname** with the nicknames of the users with write access a message would reach, **Transaction date**, **Transaction type**, **Units**, **Price**, **Name portfolio or bank** and **Name securities account**. For an open holding, **Units** shows the quantity still held.

## Context menu
The context menu of both tables refers to the selected security:
- **Edit Security…** opens the usual dialog of the security, for example to widen the active range after loading the missing prices from another data provider. After saving, the list is reloaded.
- **Extend active until date…** only appears when the security has transactions after the end. See below.
- **Send notice to all clients…** writes to all clients concerned. **Send notice to this client…** appears when a row is selected in the lower table and writes only to its client.
- These are followed by the price views of the security, which open in the lower display area, as well as **Stock exchange hyperlink** and **Product hyperlink**. These pages let you look up, for example, the last trading day or the redemption. A link without a stored address is greyed out.

Which measure fits depends on the kind of deviation:
```mermaid
graph TD
    A[Security in the list] --> B{Kind of deviation}
    B -->|Transaction a few days after the end, e.g. redemption| C[Extend active until date]
    B -->|Prices available from another data provider| D[Edit security: change data provider and widen the range]
    B -->|Transaction date probably wrong| E[Send notice to the client]
    B -->|Holding still open after the end| F[Send notice to the client: book redemption or sale]
```

### Extend active until date
For a bond held as a direct investment, the price data often ends on the last trading day, while the redemption and the last interest are booked one or two days later. Prices are then missing for these days. The dialog **Extend active until date** resolves this case in one step: it moves the **Active until date** of the security and adds the missing prices up to the new date. Both values are proposed and can be overwritten:
- **New active until date** is the date of the latest transaction after the current end. It may lie neither before the current end nor after today.
- **Close of the added prices** is the price of the latest sale after the end, which for a bond is the redemption. Without such a sale, 100 is proposed for a bond, otherwise the last close.

After **Send**, every trading day of the stock exchange after the last existing price and after the former end, up to the new date, receives a price with this close. A message gives the number of added prices. The period performance of the clients concerned picks up the new prices by itself at its next update.

{{% callout info %}}
The dialog does not fill a gap before the former **Active until date**. Such a gap is an ordinary missing price and stays visible in the view [Missing End-of-Day Quotes]({{% relref "/reportportfolio/periodperformance/missingeod" %}}), where it can be resolved, for example, by linear filling. The dialog is not available for securities without a market value, such as a fixed-term deposit, or for derived instruments, because their prices cannot be completed with a fixed close.
{{% /callout %}}

### Notice to clients
Some cases can only be resolved by the client, for example a wrongly entered transaction date or a redemption that was not booked. The dialog **Notice about missing price data** lists the clients with the nicknames of their users under **Recipients** and shows the text the first of them will receive. The text is fixed: it names the security with its active range, lists the client's transactions and open holdings concerned and describes what to do. Under **Comment** you can add a remark of your own of at most 1000 characters, which appears under its own heading.

Every user with write access receives the message in their own language, according to their setting for forwarding personal messages from the administration. A message gives the number of messages sent and, if applicable, the clients that could not be reached. If a client has meanwhile resolved the problem, the whole dispatch is rejected before any message goes out.
