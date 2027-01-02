---
title: "Market map"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 40
archetype: "default"
---
The **Market map** tab shows the stocks of a watchlist as a treemap. Each rectangle stands for one stock. Its **area** is the **market capitalisation** of the company, its **colour** the **percentage price change** over the selected period: red for a loss, green for a gain, grey for an unchanged stock. You see at a glance which large stocks moved your watchlist on the last trading day or over a longer time.

## Layout of the map
**Group by** above the map selects how the stocks are combined. The selection applies to all watchlists, is stored in the browser and restored the next time. Both views show the same stocks with the same prices.
- **Asset class** groups by the **sub category of the asset class**, which for stocks is the country or region, for example "Stocks USA" or "Stocks Switzerland". This is the default.
- **Sector** groups by the economic sector of the company, for example "Health care". This shows whether a whole industry is rising or falling.

**Period** selects the time over which the price change applies: **1 day**, **5 days**, **1 month**, **3 months**, **6 months** or **1 year**. The default is **1 day**. This selection also applies to all watchlists and is stored in the browser. The area is today's market capitalisation for every period, only the colour changes.

The groups are ordered by their total market capitalisation, the stocks within a group by area. The colour of a group is the price change of its stocks, weighted by their market capitalisation at the start of the period. A stock that rose strongly therefore does not gain weight merely by its own rise. A click on a group zooms into it, the path bar above the map leads back.
For one day the colour scale runs from −3 % over 0 % to +3 %. It widens with the period: ±5 % for 5 days, ±10 % for one month, ±20 % for 3 months, ±30 % for 6 months and ±50 % for one year. The same colour therefore stands for a different price change depending on the period. Larger changes take the end colour, so a single outlier does not wash out the other rectangles. The price change is also printed on every rectangle, so the colour is never the only carrier of the information. When a company logo is available in the catalog or explicitly assigned for a stock, the market map displays it on the rectangle as well, see [Security and derived instrument](../../instrument/securityderived/#logo).
Hovering over a rectangle shows the market capitalisation in the tenant's **main currency**, the price change and the time of the price. A right click on the rectangle of a stock opens the price history menu, see [End of day prices as line graph](../../eodchart). The **Refresh** button loads the current prices of the watchlist and redraws the map.

## Where the values come from
The area is the number of shares multiplied by the current price, converted into the main currency at the newest closing rate of the currency pair. The number of shares comes from the [fundamental data]({{% relref "/watchlistinstrument/watchlist/indicator#fundamental-data" %}}). If it is missing, GT falls back to the market capitalisation supplied by Yahoo. The price change is the change in the currency of the listing; exchange rate effects are not included.
For a period of more than one day GT compares the current price with the closing price at the start of the period. If there was no trading on that day, the last closing price before it applies, provided it is at most ten days older. **5 days** are five trading days, which is one calendar week.
With the period **1 day** the colour shows outside trading hours the change of the last session of the respective exchange. A price change that lies more than one hour behind the reference time counts as outdated, and the stock is not drawn. The reference time is the newest price among the stocks of the watchlist, but no later than the close of the respective exchange. For the longer periods the price may lie up to four days back. Outdated are, for example, a stock that is hardly traded or a data source that has been failing for several sessions. If all stocks of an exchange with after-hours trading are missing after the close, check the **Regular close** field of the stock exchange, see [Two closing times]({{% relref "/basedata/stockexchange#two-closing-times" %}}).

## What is not shown
Only **stocks held as direct investments** are considered. ETFs, funds, bonds and currency pairs have no market capitalisation; GT states their number below the map. Stocks that are missing for another reason are listed there under **Not shown**, by reason:
- **no current price change**, for example because a newer closing price than the intraday price is already available. This concerns only the period **1 day**.
- **no price at the start of the period**, for example because the company went public later or the price history has a gap.
- **price change is outdated**.
- **market capitalisation missing**.
- **price or exchange rate missing**.

## Limitations
- The price change contains no dividends. Over longer periods a stock with a high dividend therefore looks weaker than its actual return. A spin-off can also look like a price loss.
- For the weighting of the groups GT assumes that the number of shares did not change during the period. Share buybacks and capital increases shift the weight slightly; the price change of the individual stock is not affected.
- The market capitalisation from Yahoo is confirmed by no second source and is as old as the last weekly load of the fundamental data.
- A stock newly added to the watchlist gets an area only after the next load of the fundamental data and is listed under **Not shown** until then. For administrators: the load is [background task 56]({{% relref "/admindata/taskdatachangemonitor/taskdescription/pricedata#JOB56" %}}) in the [batch processing monitor]({{% relref "/admindata/taskdatachangemonitor" %}}).
- If a company has several share classes with different ISINs, it appears once per class, and each rectangle may carry the market capitalisation of the whole company. Several listings of the same ISIN are shown only once, with the newest price.
- The grouping by asset class depends on the maintained asset classes. "Stocks World", for example, appears as a group of its own.
- The grouping by sector places every stock in exactly one group. If its sector is unknown, the stock is listed under **Unclassified**; if none of its sectors clearly predominates, under **Diversified**. The stored sector is shown in the [sector classification]({{% relref "/watchlistinstrument/sectorpanel" %}}) of the security.
- The **Group by** selection is missing if [sector classification]({{% relref "/admindata/adminonly/lookthrough" %}}) is switched off on the server.
