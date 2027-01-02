---
title: "DEGIRO account statement"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 27
archetype: "default"
---
GT reads the **account statement** of DEGIRO (`Account.csv`) as DEGIRO delivers it. It creates purchases, sales, dividends with taxes, fees, interest, deposits, withdrawals and currency exchanges. The account statement contains every booking, so no second file is needed. Do not edit or sort the file, and do not save it again with a spreadsheet program before uploading it, because GT checks it against the running balances.
## Requirements
- **Template**: The [import template set]({{% relref "/basedata/imptranstemplate" %}}) "DEGIRO" must contain the import template "Kontoauszug (Account.csv)". A new installation does not include it. It is available in the project [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) and applies to account statements in German.
- **Trading platform plan**: The securities account must be linked to a trading platform plan that uses the template set "DEGIRO".
- **Cash accounts**: The portfolio needs a cash account for **every currency** of the statement. For a customer from Switzerland these are usually USD and EUR in addition to CHF.
- **Start with the account opening**: The first export begins when the account was opened. Otherwise the opening balance and the holdings are missing, and sales cannot be booked.
- **Overdraft**: DEGIRO charges fees in EUR before the exchange into EUR is booked, and exchanges dividends that GT creates only in the second pass. Therefore allow the foreign currency accounts to be overdrawn during the import by entering a **Borrowing rate** of 0. Clear the field afterwards.
## Procedure
The first import takes **two passes**. DEGIRO states neither the number of units nor the ex-date of a dividend. GT determines the units from the holdings of the securities account, which are correct only once the earlier purchases and sales are booked.
{{< mermaid >}}
graph TD
    A[Upload the account statement] --> B[Create and assign missing securities]
    B --> C[First pass: trades and cash bookings]
    C --> D[Record corporate actions yourself and delete the position]
    D --> E[Second pass: dividends are transactional now]
    E --> F[Compare the balances with the account statement]
{{< /mermaid >}}
In both passes, select the positions that are **transactional** and run **Create transactions**. After the first pass, GT determines the open dividends again. A dividend stays open as long as an earlier purchase, sale or corporate action of the same security is open in the import set.
### Dividends that stay open
GT knows the ex-date if the dividend is recorded for the security together with its payment date. Otherwise GT uses the holdings only if they did not change in the 45 days before the value date. If you traded during that time, the dividend stays open and you record the transaction yourself. The credited amount is also kept when the dividend was paid in a currency other than that of the security.
### Corporate actions
The import does not book splits, spin-offs, takeovers and cash settlements but reports them as an import position with a reason. Record the action in GT, including the amount shown on the position, and then **delete** the position. Until then, later dividends of this security stay open. A sale after a split can be booked only once the split is recorded.
### What GT combines
Fees and interest are added up to one booking per day and currency. Partial executions of an order result in one transaction. Cancelled and rebooked dividends are offset against each other. Transfers to the cash account at flatex Bank are left out, because the balance of the statement already includes this money. GT books the daily price changes of the former money market fund as interest.
## Positions with an error
GT reports what it cannot assign with certainty and does not guess. The amount of such a position is missing in the account until you record it yourself.
- **Unknown booking text**: The import template does not know the text. One more **bookingText** line in the [import template for CSV]({{% relref "/basedata/imptranstemplate/createimptranstemplate/csv" %}}) is enough, then upload the file again.
- **Order cannot be evaluated**: The number of units times the price does not equal the booked amount. This applies to options, futures and bonds quoted in percent, which the import does not support.
- **Dividend or tax cannot be assigned**: This is usually the correction of a withholding tax whose dividend is part of an earlier export. Adjust the tax of the booked dividend.
- **The balance changes by an amount that no booking explains**: Statements up to 2020 contain single jumps of a few cents.
- **Offsetting booking is missing**: The second line of a currency exchange or of a transfer to flatex Bank is missing, or several exchanges of the same minute cannot be told apart.

If most balances of the file do not match the bookings, the whole file is rejected. A file is always imported completely or not at all.
## Importing further exports
Periods may overlap if **whole days** are exported. Positions that are already booked appear with **Has maybe transaction** and are not booked again. GT also takes two deposits or transfers of the same amount on the same day for the same booking. Release the second one with **Skip the maybe transaction**. If DEGIRO later corrected the tax of a dividend that is already booked, the recalculated dividend may be marked in the same way. In this case adjust the tax of the booked dividend. Do not book the transaction export of DEGIRO (`Transactions.csv`) for the same period in addition.

A long account statement may exceed the limit for import positions, by default 2000 per import set, or the limit for the lines of a CSV file. In this case export shorter periods and import the oldest one first.
## Differences from the balance of the statement
DEGIRO calculates more precisely than the statement shows. GT books the printed amounts, and over the years the account deviates by a few cents. GT assigns a correction of the withholding tax, which DEGIRO often books a year later, to the dividend if both are in the same file. Until the day of the correction the balance then deviates by this amount.
{{% callout note %}}
The structure of account statements from 2021 on, with a cash account at flatex Bank, is so far known only from PDF documents. For such statements, check the positions with an error and the final balance with particular care.
{{% /callout %}}
