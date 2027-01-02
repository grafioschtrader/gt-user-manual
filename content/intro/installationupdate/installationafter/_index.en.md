---
title: "GT after installation"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 60
archetype: "default"
---
After installing GT, the **first start** of the **back end** fills certain shared **information classes** with some **entities**. The user whose email address was entered during installation in `application.properties` under the property `g.main.user.admin.mail` receives the rights of the [main administrator](../../userrights/#hauptadmin) on registration. A few minutes later, this user becomes the owner of most of these entities. The exceptions are the securities for the risk-free rates with their asset class and their stock exchange. As an administrator, this user can edit those as well. The following figures refer to a new installation of GT 0.41.0.
- **Instruments**: The selection comprises 65 **securities** and three **currency pairs**. They include indices whose prices GT can use to identify the trading days of individual stock exchanges. The instruments use a variety of different **connectors** and can serve as a template or cheat sheet for your own instruments.
- **Splits** and **dividends**: Some of the included securities already have **splits** recorded. GT downloads the **dividends** through the configured connectors after the first start.
- **Historical price data**: No prices are included. GT downloads the **historical price data** of the included instruments after the first start and then keeps it continuously up to date. How far the price history goes back depends on the instrument and the data provider. Some instruments have no prices at first, see [Instruments without prices](#instruments-without-prices).
- **Sectors and fundamental data**: As of GT 0.41.1, a few minutes after the first start GT downloads the sectors of the included equities and funds and the fundamental data of the equities, even if you have not created a watchlist yet. The run for the sectors can take several minutes. There are no sectors for indices.
- **Basic data**:
  - **Asset classes**: GT includes 84 **asset classes** whose **sub asset class** is aligned mainly with countries and regions. Keep this [geographic grouping](../../../basedata/assetclass/#sub-asset-class). To analyse your portfolio by sector, use the [sector allocation]({{% relref "/reportportfolio/sectorallocation" %}}).
  - **Stock exchange**: GT includes 24 [stock exchanges](../../../basedata/stockexchange/). For 21 of them, the "most important" exchanges and Zürcher Kantonalbank, a set of calendar rules determines the trading calendar. The other three are not exchanges in the strict sense and have no set of rules: "Risk-Free Rate Sources" for the risk-free rates, "Private Papers" for securities that are not traded on an exchange, and "Primary exchange Switzerland".
  - **Trading platform plan**: The 18 [trading platform plans](../../../basedata/tradingplatformplan/) are used to assign the **import template group**.
  - **Import template group**: For importing PDF receipts and CSV files, 44 templates are available in seven groups, for example for Swissquote and DEGIRO. The Grafioschtrader group is for receipts and transaction lists exported from GT itself. The 36 templates of the six trading platforms are **as of 1 May 2021**. The receipts and the templates may have changed since then, and an update of GT does not renew these templates. You find newer versions in the [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) project. You add them by drag and drop, see [Update the included import templates]({{% relref "/basedata/imptranstemplate#update-the-included-import-templates" %}}).
- **Administrative data**:
  - **Global trading calendar**: The [global trading calendar](../../../admindata/tradingcalendar/) is the **superset** of all trading days. An individual stock exchange may close on additional days, such as a local holiday. Depending on the exchange, GT determines these exceptions from a set of calendar rules or from the prices of a reference index. The years 2000 through 2027 as well as 2029 and 2030 are prefilled. For 2026 and 2027, Monday to Friday are possible trading days, excluding 1 January and 25 December. During an update, GT fills each of these two years only if it has no entries yet.
  - **Global settings**: The [global settings](../../../admindata/globalsettings/) allow the administrator to influence the system-wide behaviour of GT.

{{% callout style="info" title="The L&G source is not enabled" %}}
Most fund providers are already enabled for the sectors and the [look-through]({{% relref "/reportportfolio/lookthrough" %}}). The source `landg` for the ETFs of L&G (Legal & General) is **not** among them, because GT requests its pages using the profile of a financial adviser in Switzerland. If this profile applies to you, add `landg` yourself for `gt.sector.sources` in the global settings, see [Enable L&G]({{% relref "/admindata/adminonly/lookthrough#enable-landg" %}}).
{{% /callout %}}

## Instruments without prices
On a new installation of GT 0.41.3, six of the included instruments still have no historical prices after the first download:
- **Risk-free rates**: The five securities for USD, EUR, GBP, CHF and JPY take their values from FRED. As an administrator, you register a free API key for this, see [Risk-free rate mapping]({{% relref "/basedata/riskfreeratemapping" %}}). Without these values, GT cannot calculate the Sharpe ratio. As long as the key is missing, [GT reminds the main administrator](#reminder-of-the-api-key-for-fred) of it after signing in.
- **Matured bond**: The bond "1 HERO 16-26" matured in October 2026. GT could no longer download prices for it.

## Reminder of the API key for FRED
As of GT 0.41.1, the message **API key for FRED is missing** appears after the **main administrator** signs in, as long as this key has not been entered. Other users do not see it. The link **Request an API key at FRED** leads to the FRED website, where you receive the key free of charge. **Set up API key** takes you directly to the [Connector-API-Key]({{% relref "/admindata/connectorapikey" %}}) view.

If sector classification is enabled, the reminder also lists the optional sources for sectors and fund holdings that you have not selected. Open **Global Settings** to change your selection under `gt.sector.sources`. Check the [access requirements for each source]({{% relref "/admindata/adminonly/lookthrough" %}}) first. This list disappears when you enter the FRED key or turn off the reminder.

If you do not need the risk-free rates, select **Do not show this message again**. In the [global settings](../../../admindata/globalsettings/), you can switch the reminder on again with `gt.fred.apikey.reminder`.

{{% callout style="warning" title="Trading calendar 2028" %}}
The year 2028 is empty on a new installation. Before recording transactions for 2028, open the [global trading calendar](../../../admindata/tradingcalendar/) as an administrator, select 2028, mark the trading days and save the year.
{{% /callout %}}
