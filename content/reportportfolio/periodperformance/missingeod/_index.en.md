---
title: "Missing End-of-Day Quotes"
date: 2026-12-19T18:00:00+01:00
draft: false
weight: 5
archetype: "default"
---
An important aspect of the Period Performance Report is the handling of missing quote data. Missing quote data occurs when no historical quotes are available for held securities on a trading day. This can have various causes: The quote provider did not deliver data, technical problems occurred during data retrieval, or the security was actually not traded on that day.

The impact on the report is significant. Missing days are marked red in the period calendar, and performance cannot be calculated on these days. A missing **exchange rate** is treated in exactly the same way: if a security or an account balance cannot be converted into the main currency on a day because the currency pair has no price, that day drops out of the report as well. This is intended, because otherwise a foreign currency amount would enter the evaluation unconverted and pretend a gain or a loss that never existed. On how such gaps arise see [Prices for every calendar day]({{% relref "/watchlistinstrument/instrument/currencypair" %}}#prices-for-every-calendar-day). The system counts consecutive missing days and displays them in the "Missing Days" field. During date selection, days with missing quotes are automatically marked as invalid trading days, so they cannot be selected as start or end dates.

{{% callout warning %}}
Without complete historical quote data, accurate performance calculation is not possible. It is strongly recommended to resolve missing quotes before analysis to obtain meaningful results.
{{% /callout %}}

## Overview and Interaction with Missing Quotes
The report provides a separate view for analyzing and resolving missing quote data. This can be accessed via the menu under "Missing End-of-Day Quotes" and displays two interconnected areas: A year calendar in the upper area and a securities table in the lower area.

The **year calendar** displays all trading days of the selected year in a clear overview. The color coding immediately reveals where problems exist: Green-marked days indicate that all quotes are available. Red-marked days show that at least one instrument lacks a price that can still be loaded. Orange-marked days cannot be valued by the period performance either, but no quote provider will ever deliver the missing price; the tooltip of the day names every affected instrument with the reason. Yellow-marked days are days with missing quotes that have been selected by the user. When you click on a red or orange-marked day, the securities table reacts immediately and displays only the securities that have missing quotes on that specific day.

The **securities table** lists all securities that have missing quotes in the selected period, including those whose price cannot be loaded. In addition to the security name, the number of missing days is also displayed. The interaction also works bidirectionally here: When you click on a security in the table, all days on which this specific security has missing quotes are automatically marked yellow in the calendar. This bidirectional interaction enables quick identification of systematic data gaps and targeted remediation.

The same table also lists the **currency pairs** whose exchange rate is missing on individual days. They appear there under their name such as «USD/CHF», while the ISIN and «Active from» and «Active to or maturity date» stay empty for them, because a currency pair does not have these properties. Their days are marked red in the calendar just like those of the securities, and the selection works in both directions as it does for a security.

If a required currency pair has no price at all instead of missing it on individual days, not a single usable day is left for the period performance. The report then stops with a message naming the affected currency pairs, so that you do not look for the cause among your securities. How a currency pair ends up without any price history is described under [When a currency pair remains without prices]({{% relref "/watchlistinstrument/instrument/currencypair" %}}#when-a-currency-pair-remains-without-prices).

{{% callout tip %}}
The combination of calendar and table allows two analysis approaches: You can either start from a problematic day and see which securities are affected, or you can select a problematic security and see on which days quotes are missing.
{{% /callout %}}

## When no price can be loaded
The calendar marks exactly the days the period performance cannot value: every day the date picker of the period performance blocks is red or orange here, and on every such day the table names at least one instrument. Loading the prices again does not help on an orange day, because the cause lies in the master data or in the booking. The tooltip names one of the following reasons:
- "Held outside the active period of the instrument; no price can be loaded for this day": the instrument is held before "Trading from" or after the **Active until date**. Book the redemption or the sale, or correct the date of the transaction. If the active period itself is wrong, the administration can adjust it.
- "Instrument without market value; no period price covers this day": the instrument belongs to a stock exchange with the setting **No market value**, such as a fixed deposit, and no historical price for period is recorded for this day. Record a price for the missing period on the instrument.
- "The trading calendar of the exchange is not updated up to this day": the trading calendar of the stock exchange does not reach this day yet. The administration resolves this by updating the calendar.

A missing exchange rate is always marked red, because it can be loaded. A day with both loadable and non-loadable prices is red as well.

## Positions held after the end
Every security has an **Active until date**, for a bond usually the last trading day before the redemption. After this date no quote provider delivers a price any more. If you still hold such a security, the period performance cannot value any day from the day after the **Active until date**, and the calendar marks all of these days orange. This typically happens when the redemption of a bond or the sale was not booked.

Below the securities table a second table therefore appears as soon as your client holds at least one such position. Its caption reads "Still held after the end of the instrument. From the day after "Active until date" no day can be valued; the calendar marks these days orange. Book the redemption or the sale." For every securities account and security it shows the columns **Name**, **ISIN**, **Currency**, **Active until date**, **Name portfolio or bank**, **Name securities account** and **Holdings**. The table does not depend on the selected year. If your client holds no such position, it is not shown at all.

When you select a row, the same context menu as in the securities table is available, for example to look at the prices of the security. Only one row in one of the two tables is selected at a time. The problem is resolved once you have booked the redemption or the sale; the row then disappears.

{{% callout info %}}
The administration sees the same positions across all clients under [Trading outside active range]({{% relref "/admindata/adminonly/securityoutsideactiverange" %}}) and can draw your attention to them with a message. Transactions booked before "Trading from" or after the **Active until date** appear there as well.
{{% /callout %}}

## Resolving Missing Quote Data Issues
Several options are available for resolving missing historical quote data. The simplest method is **manually reloading** the quote data. Historical quotes can be retrieved again from the data provider via securities management. Select the affected security and trigger an update of the historical data.

A particularly elegant solution for individual missing days between available quotes is **linear filling of missing quote data**. The system can fill quote gaps through linear interpolation, whereby the missing quote is calculated from the adjacent available quotes. This method is particularly suitable for individual missing days in otherwise complete quote series, for example when the data provider had an outage on a single day.

{{% callout style="info" title="Linear Filling of Quote Gaps" %}}
For detailed instructions on linear filling of missing quote data, see [Linear Filling of Missing Quote Data](/gt-user-manual/en/watchlistinstrument/externaldata/historyquote/pricedata/). This function interpolates missing values based on surrounding quotes and is ideal for individual gaps in the time series.
{{% /callout %}}

If a data provider systematically has gaps, it may make sense to switch to an **alternative data provider**. GT supports various data providers, and often another provider offers better coverage for certain markets or securities. The data provider can be changed in the settings of the respective security.

For a few missing days, especially for exotic securities with poor data coverage, **manual quote entry** is also possible. While this option is time-consuming, it may be the only way to achieve a complete quote history in individual cases.
