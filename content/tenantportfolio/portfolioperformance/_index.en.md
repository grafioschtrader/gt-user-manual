---
title: "Import from Portfolio Performance"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 45
archetype: "default"
---
{{% callout style="warning" icon="fa fa-wrench" title="Experimental – not tested against real portfolios" %}}
The import from Portfolio Performance, Ghostfolio and Parqet was generated completely by AI agents and has not yet been tested against real portfolios. The Grafioschtrader developers do not maintain real portfolios in these external trackers and want to keep the effort for importing data from other portfolio trackers as low as possible. Finalising this feature and resolving real-world edge cases therefore depends on community contributions via a GitHub Pull Request or a GitHub Issue providing anonymised export data.
{{% /callout %}}
Transfer cash accounts, securities accounts, transactions and watchlists from Portfolio Performance (PP) to Grafioschtrader. The same workflow also reads the exports of [Ghostfolio](#ghostfolio-import) and [Parqet](#parqet-import). **Every import creates new portfolios.** Importing the same file twice duplicates portfolios and transactions.

The import is meant for users who keep their investments in PP and want to move to GT with their complete transaction history, or analyse their data in GT as well. Instead of entering every account, securities account and transaction by hand, GT takes them over in one pass. Every transaction goes through the same checks as a [transaction](../../transaction/) entered by hand. After the import the transactions are indistinguishable from any other and can be edited or deleted like them.

## Where to find the import
The import is in the context menu of the top element **Portfolios** in the navigation tree. This element also shows the name and currency of your client. The entry **Import from Portfolio Performance, Ghostfolio or Parqet** follows **Create Portfolio** there, because like that command the import creates new [portfolios](../portfolio/) and never writes into an existing portfolio. If your client already has the maximum number of portfolios, GT shows a message and does not open the dialog.

After you select the file, GT opens the import view in the main area. There you go through the steps below. Only the last step saves portfolios and transactions. After the import the new portfolios appear in the navigation tree under **Portfolios**.

{{< mermaid >}}
graph LR
    F[Select file] --> A[Analyse file]
    A --> Z[Review the mapping]
    Z -->|merge portfolios,<br/>map a security| A
    Z --> P[Run import check]
    P -->|errors| Z
    P -->|successful| I[Import into new portfolios]
{{< /mermaid >}}

## Ghostfolio import
{{% callout style="warning" icon="fa fa-wrench" title="Not tested against real portfolios" %}}
The Ghostfolio import was also generated completely by AI agents and has not been tested against real portfolios. Finalising it requires a GitHub Pull Request or a GitHub Issue providing anonymised export data.
{{% /callout %}}
In Ghostfolio, choose **My Ghostfolio → Export Data**. Upload the JSON file using **Import from Portfolio Performance, Ghostfolio or Parqet**, leave the password blank and click **Analyse file**. GT cannot read Ghostfolio CSV files. Analyses and import checks for all formats share a daily allowance.

### Check dates and mappings
Review the **Time zone** shown in the analysis. GT interprets dates entered in the Ghostfolio browser dialog using the time zone of the browser that uploads the file. Timestamps at exactly midnight UTC keep their UTC date. If you change time zones, run the check again. Purchases, sales and dividends on 1 January, on 25 December or before 3 January 2000 block the import. Correct the dates listed in the analysis in Ghostfolio and export again.

GT proposes a portfolio for each account. Use the platform name to decide which portfolios to merge. Select a trading platform plan for each securities account. Activities without an account appear under **Unassigned** in the base currency. Check the data source and symbol for securities without an ISIN. GT cannot hold cryptocurrencies directly in a securities account. You can map one to an exchange-traded product or choose **Exclude security** from the context menu. This leaves out all its activities. Choose **Include security** to reverse the decision. In a PP file you must map every security with transactions.

### Reconcile cash balances
Ghostfolio provides balances on specific dates. Deposits, withdrawals and transfers are missing. When a purchase would overdraw an account, GT deposits the shortfall first. At the end of each balance date GT deposits or withdraws the difference from the reported balance. For example, if you have EUR 20 and a purchase costs EUR 101, GT deposits EUR 81 before the purchase. If Ghostfolio reports EUR 15 that evening, GT adds a EUR 15 correction deposit.

Choose **Run import check** and review the closing balance and amounts per account, especially after excluding a security. These additional transactions count as deposits and withdrawals in reports. Between balance dates the cash balance may differ from Ghostfolio. A negative reported balance results in an overdraft facility at 0% interest. GT converts foreign amounts at its own closing rate for the transaction date, which may differ from the rate used by Ghostfolio.

GT records dividend fees as fees. Any withholding tax included in them is missing from tax reports. GT skips liabilities, drafts, future activities, tags and the countries, sectors and holdings of custom profiles. Accounts and activities tagged “Exclude from Analysis” are included in GT reports.

**Import into new portfolios** creates new portfolios each time. Import the same file only once.

## Parqet import
{{% callout style="warning" icon="fa fa-wrench" title="Not tested against real portfolios" %}}
The Parqet import was also generated completely by AI agents and was implemented without a real Parqet export. Finalising it requires a GitHub Pull Request or a GitHub Issue providing anonymised export data.
{{% /callout %}}
In Parqet, export the activities of a portfolio as a CSV file (**Activities → Export as CSV**). Parqet offers this export on its paid plans only. One file holds the activities of a single Parqet portfolio and becomes one new portfolio in GT. Upload the file using **Import from Portfolio Performance, Ghostfolio or Parqet**, leave the password blank and click **Analyse file**. Only this export is read, neither a holdings overview nor other CSV formats of Parqet.

### Map accounts and securities
Each broker in the file becomes a securities account and each cash holding a cash account, named after its nickname or name. Choose a **Trading platform plan** for each securities account. Parqet does not record which account pays for a purchase. GT therefore settles a security transaction in the cash holding of the same broker and currency, otherwise in the only cash holding in that currency. If neither exists, GT creates an account named after the securities account and the currency, for example "DKB EUR". You cannot choose a different settlement account.

Parqet often omits the trading currency of a security, for example when it reports the dividends of a US share in euros. GT then offers every security with the same ISIN, whatever its currency. GT books the amounts in the currency of the export. It derives the price in the security's currency from Parqet's exchange rate or, when that is missing, from its own closing rate on the transaction date. GT cannot hold cryptocurrencies, commodities and custom assets directly in a securities account. Map them to a GT security, such as an exchange-traded product, or choose **Exclude security**. If the analysis reports prices in percent of the nominal value, choose **Nominal amount ÷ 100** for a bond.

### Differences from Parqet
Parqet exports no account balances. When a transaction would overdraw an account, GT deposits the shortfall first. These deposits count as deposits in reports, and the import check shows their total per account. GT books tax credits as fee credits, so they are missing from tax reports. A fee on interest is netted into the interest amount. GT books interest on a bond as a dividend of the security.

Deliveries into and out of a securities account increase the reported deposits and withdrawals by their value. A delivery without value in Parqet is valued at GT's closing price on that day or the last closing price within the ten days before. GT calculates realized gains with the cost basis method of the client, so they may differ from Parqet.

GT does not import unknown activity types or activities after today; the analysis counts them. Purchases, sales, dividends and deliveries on a day outside the GT trading calendar, such as 1 January or 25 December, or before 3 January 2000 block the import. Correct the dates listed in the analysis in Parqet and export again.

The following sections cover PP files.

## Prerequisites
Check the following points before the import. The analysis reports every missing point without saving anything.
- You have a binary PP file, unencrypted, as ZIP or protected with a password. The file contains transactions.
- GT has at least one [trading platform plan](../../basedata/tradingplatformplan/). Every new securities account needs one. Without any plan the analysis cannot propose securities accounts and reports an error.
- Every security that occurs in a transaction exists in GT with the same ISIN and currency, or you create it during the mapping. To create it you need its stock exchange and asset class. An index you cannot invest in directly and a margin instrument such as a CFD cannot be mapped.
- Your client has enough room in the number of portfolios, cash accounts, securities accounts and transactions. By default a client may hold 5,000 transactions. A cash transfer, a delivery or a securities transfer results in more than one transaction in GT.
- No transaction falls into the period your client has locked with [Closed until](../client/#properties).
- You have not yet used up the daily allowance for analyses and import checks (see the next section).

## Check the file
Save a binary `.portfolio` file in PP. If you have an XML file, open it in PP and save it in binary format first. In the context menu of **Portfolios**, choose **Import from Portfolio Performance, Ghostfolio or Parqet**. Select the file, enter its password if encrypted and click **Analyse file**. Analysis creates no portfolios or transactions. A file without transactions cannot be imported.

By default, you can run **five analyses and import checks in total per day**. Failed attempts count too. GT analyses the file again when you merge portfolios or change a security mapping. The initial analysis, one change to a security mapping and an import check therefore use three requests. The final import uses no additional request. The allowance resets at midnight UTC. An administrator can adjust it.

## Review the mapping
GT groups securities accounts with their reference accounts and the cash accounts used for purchases and sales. You can rename the proposed portfolios, change their currency and combine groups with **Merge into**. Leave the cost method blank to follow the tenant setting. Review withholding tax settings after import because new portfolios have no withholding tax assignment.

Choose a **Trading platform plan** for each securities account. For deliveries and transfers, select a **Settlement account** if PP provides none. If several cash accounts share a currency, use **Assign cash accounts by currency** to choose which account shows the securities result. Without an assignment the report may attribute the result to the first account.

Check each security’s ISIN and currency. Open the row’s context menu to find or create a security. Creating a security saves it immediately. The WKN is only a search aid. For splits, check whether PP has already adjusted the number of shares. GT compares purchase, sale and delivery prices with historical prices. It excludes dividends and securities transfers from the comparison. For a 20-for-1 split, one share bought before the split corresponds to 20 adjusted shares. Record missing splits separately in GT. For bonds, choose whether to keep the units or divide the nominal value by 100. Accrued interest remains part of the price.

## Check and import
Choose **Run import check**. Review the messages and correct any errors. Changing the mapping requires another check. The check rolls back transactions, portfolios, accounts, watchlists and prices. Newly created shared currency pairs remain available. **Import into new portfolios** appears after a successful check.

The check and the import continue on the server in the background, even when they take several minutes. The page shows **Bookings processed** with a progress bar and then the result. Keep the page open until then. Each client runs only one check or import at a time. If GT reports that the server is busy with other imports, try again after a few minutes. If the connection breaks, the page keeps asking for the status by itself. GT never sends an import a second time. If the server no longer knows the result, for example after a restart, check under portfolios whether the import was saved before you start it again.

GT creates one watchlist per PP watchlist. Multiple entries mapped to the same security appear once. Unmapped members are skipped. Transactions always require a mapping.

GT adds missing historical prices for securities whose prices you may edit. The security must have no historical price provider, must not be derived and must trade on an exchange that supports market values. GT uses positive prices for past weekdays within the active period, adjusts for splits and keeps existing quotes. Each security that receives one or more new prices counts as one edit towards your daily limit for securities. Other users may see the added prices.

## Differences from Portfolio Performance
Standalone taxes appear as fees and are absent from tax reports. Deposits or withdrawals offset the cash flows for deliveries and securities transfers, affecting reported deposits and withdrawals. A transfer preserves the acquisition cost. The holding period in the receiving account starts on the transfer date. You cannot undo the individual transactions as a single transfer.

GT rejects transactions before 3 January 2000 and in closed periods. Purchases, sales, dividends, deliveries and securities transfers require a trading day in the GT calendar. This also applies to cryptocurrencies. A Bitcoin delivery on a Saturday can therefore block the import. GT preserves the original booking date. An exchange rate that differs by 8% or more from the available GT closing rate blocks the import. GT converts GBX, GBp, ZAX and ZAc to their major currency units.

Investment plans, taxonomies, dashboards, settings, bookmarks, extra attributes, price providers and exchange rate series from PP are omitted.
