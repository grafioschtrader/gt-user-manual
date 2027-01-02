---
title: "Architecture of GT - Holding table"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 15
archetype: "default"
---
In principle, a relational database should not contain any redundancies. However, redundancies are sometimes necessary to ensure sufficient performance.

## How GT calculates most reports
GT calculates most reports from the transactions and the historical or current price data. Each transaction is used for the calculation. If a transaction contains a foreign currency, this must of course also be taken into account. This procedure is currently also sufficiently performant for several thousand transactions.

## The problem of changing transactions or exchange rate data
In GT, transactions or exchange rate data can be changed at any time. For example, a transaction can be deleted, added or changed in the past in GT. This is not the case with a trading platform, which is why it handles its invalid transactions with a reversal. Why GT does without it is explained under [No reversal bookings]({{% ref "/transaction#no-reversal-bookings" %}}). The approach of the trading platform has the advantage that it can easily calculate a total for a portfolio at any time in the past. This means that calculations can be carried out with a summation and the transactions from this point in time. Of course, such calculations could also be implemented in GT on the basis of such summations. However, such summations are rather invalid in GT, as the transactions can be changed at any time before this summation.

## Period yield report and redundant data
The Period Return report calculates the value of the portfolio over a given period on a daily basis. The calculation would take too long if only the transaction and price data of the instruments and currencies were available. For this reason, there are 3 database tables with redundant data that speed up the calculation. The data in these tables must of course also be updated according to changes in transactions, splits, etc. Typical for these tables are two fields that define a period. For example, a simple SQL query can be used to determine the stock of an instrument at any point in time for a client. When designing these tables, the focus was on optimizing the SQL queries for the Period Income report.

## Daily total value
A fourth table stores for every trading day the total value of each client and each portfolio, i.e. securities plus the balance of the cash accounts plus the result of closed margin positions. It is calculated from the three position tables with the same query as the Period performance report and is therefore redundant as well. When a transaction, a position or a price changes, the values from the affected day on are considered outdated and are recalculated by the background task [55]({{% ref "/admindata/taskdatachangemonitor/taskdescription#JOB55" %}}). This table is not part of the export of your own data; after an import it is rebuilt completely.

The Period performance report and its PDF report read their daily values from this table for ranges of more than a year. Only the days that may be outdated are calculated on request: the days from the oldest change of a transaction or position on, the days from the oldest price that was added or corrected since the last run of task 55, and the days before the first stored day. A correction therefore shows up in the report at once and not only after the next run of the task. A changed price of a price period is the exception: it carries no change time, so it is only taken into account once the affected days are recalculated. Shorter ranges are calculated completely on request, because that is quicker for them.
