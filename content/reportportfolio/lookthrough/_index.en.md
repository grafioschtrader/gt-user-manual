---
title: "Look-through"
date: 2026-12-23T16:00:00+01:00
draft: false
weight: 41
archetype: "default"
---
Which companies do your funds hold, and how much of your wealth depends on a single company? Open **Look-through** for the tenant or a portfolio. The **Sectors** tab shows the [sector allocation]({{% relref "/reportportfolio/sectorallocation" %}}). **Companies** looks through your funds to the individual shares and bond issuers. **Countries** groups investments by market class and issuer country. **Bonds** breaks down fixed-income and convertible bond holdings by issuer type, market class and local or hard currency. **Commodities** breaks down commodity holdings into two levels: commodity groups and individual commodities. **Overlap** shows how much your funds cover the same companies. In each tab, choose **To date** and click **Apply**. Positions sold before that date have no value and do not appear. All amounts are in the main currency. The [sector allocation]({{% relref "/reportportfolio/sectorallocation#chart" %}}) describes how the chart shows positive and negative amounts. Select a row naming a security, such as a fund or a position below a company, country or issuer type, and **Product hyperlink** in the context menu opens the product page of that security, while **[Sector classification]({{% relref "/watchlistinstrument/sectorpanel" %}})...** opens its sector classification, for example to choose a reference security. If you changed anything there, GT reads the tab again with the applied date once you close it.

## Companies
You hold share A directly for CHF 1,000. ETF 1, worth CHF 6,000, holds A at 5%. ETF 2, worth CHF 3,000, holds A at 8%. Your cash accounts hold CHF 1,000.

| Column | Value |
|---|---:|
| Direct | CHF 1,000 |
| Through funds | CHF 540 |
| Amount | CHF 1,540 |
| Share % including cash | 14.0% |
| Share % excluding cash | 15.4% |

**Include cash** is already selected here, because a company is seen as a share of your whole wealth. Expand a row to see the direct position and every fund with its value, its leverage, the weight of the company in the fund and the resulting amount. The order in which the fund holdings were loaded does not change the result.

### Company and listing
A company can have several share classes, such as Alphabet with its A and C shares. For ISINs from the USA and Canada, GT groups such share classes automatically by the issuer part of the ISIN. The row is then labelled **Company**. Expanding it shows each ISIN with its own sector. **Mixed sectors** indicates that these sectors differ. The administrator sets other groupings with a [company key]({{% relref "/admindata/adminonly/lookthrough/sectorcompany" %}}). Without a grouping, each share class has its own row labelled **Listing**. The figure "Largest company" then claims no more than GT actually knows.

### Bond issuers
When several funds hold bonds from the same issuer, GT adds up the identified amounts within each asset class. A shared company key also lets you see a company’s shares and bonds together.

Select **Total per company**. If any assignments are missing, **Issuers without company assignment** shows the number and combined amount of bond issuers still awaiting a company assignment. This includes corporates without a stated industry and issuers of unknown type. GT excludes sovereigns and government-related issuers from this figure.

### Rank and net short
Only companies with a positive amount get a **Rank**. A company with a negative amount, for example through an inverse fund, appears below the other companies and is marked **Net short**.

### The rows after the companies
After the companies come the parts of your wealth that belong to no company. All rows together add up to the **Grand total** in the footer.

The list is split into pages. Above the columns you filter by name and ISIN or choose asset class, row type, sector and country. Even with a filter, the footer shows the grand total of all rows.

- **Not broken down** is the part of a fund for which GT cannot identify the shares or bond issuers. A fund without a known composition appears entirely in this row.
- **Other assets** covers commodities and cash held inside funds.
- **Leverage offset** is the calculated difference to the value of a leveraged or inverse product, as in the [sector allocation]({{% relref "/reportportfolio/sectorallocation" %}}#leverage-and-negative-amounts).
- **Outside the classification** holds CFDs and Forex with their account value.
- **Cash** contains the account balances when **Include cash** is selected.
- **Private position** is a private security held directly. **Not identified** is a directly held share that GT cannot assign to a company.

```mermaid
graph LR
  F[Fund with leverage] --> U[Known companies and issuers]
  F --> R[Not broken down]
  F --> N[Other assets]
  F --> H[Leverage offset]
```

Below the table, **Held funds** shows exactly this split. **Exposure** is the value times the leverage, **Identified** the part in known companies and **Identified share** its share of the composition. These amounts are already contained in the rows above and are not counted a second time.

### Figures
Above the table you see the **Number of companies**, the share of the **Ten largest companies**, the **Largest company** with its share and number of sources, and the **Largest sector**. The shares refer to the same grand total as the table. GT does not scale them up to the known part. **Coverage by sector** and **Coverage by identified companies** show how much of it GT knows. An aggregated sector distribution from a provider raises only the first coverage. A share with a known ISIN but no sector counts as identified here. In the sector allocation it appears under **Unclassified**.

{{% callout style="info" title="No single holdings yet" %}}
With the default data sources, no source delivers the single holdings of a fund. The sectors can then be well filled while **Companies** shows only your directly held shares and the funds as **Not broken down**. GT points this out with a notice. Import the holdings of a fund in its [sector classification]({{% relref "/watchlistinstrument/sectorpanel" %}}#import-holdings-file), or ask the administrator to enable a [source for fund holdings]({{% relref "/admindata/adminonly/lookthrough" %}}#sources-for-the-installation).
{{% /callout %}}

## Countries

Each asset class lists **Developed markets**, **Emerging markets**, **Frontier markets** and countries without a classification. A bold row shows each group’s net amount and its shares of the total and the asset class. The footer counts each amount once. Sorting keeps countries in their groups. Expand a country to see your direct positions and the funds contributing to it.

The issuer’s country determines the group. When only the location of risk is available, **Of it location of risk** shows the corresponding amount. For example, the default classification places Hong Kong in developed markets even in an emerging market fund. **Not classified** means the country is known and lacks a [market class]({{% relref "/admindata/adminonly/lookthrough/sectormarketclass" %}}). **Unknown country** appears outside the market classes.

In **Treemap** and **Sunburst**, select an asset class, then a market class and a country. Closing rows such as **Unknown country** remain directly under the asset class.

## Bonds

The **Bonds** tab covers only the bond asset classes (fixed income and convertible bonds), without cash accounts. Within each asset class, GT groups identified bond issuers first by **Issuer type** (**Sovereigns**, **Government-related**, **Corporates** and **Unknown**) and underneath by the [market class]({{% relref "/admindata/adminonly/lookthrough/sectormarketclass" %}}) of the issuer’s country (**Developed markets**, **Emerging markets**, **Frontier markets** or **Not classified**). A bold subtotal row summarises each issuer type; the footer counts each amount once and reconciles to the combined total of the bond asset classes. Expand a row to see the contributing funds and directly held bonds.

Closing rows follow the issuer groups so each asset class reconciles with the rest of the look-through: **Non-bond** collects equity holdings inside a bond class, **Not broken down** holds the unidentified part of funds, **Other assets** holds fund cash or derivatives, **Private position** and **Not identified** cover direct bonds without an assigned issuer, and **Leverage offset** captures leveraged products. If a very broad bond fund contains more issuers than the configured per-fund row limit (`gt.sector.holdings.file.max.rows`, default 5,000), excess issuers remain in the sector weights but appear under **Not broken down** in the look-through without an issuer-type or currency split.

Above the table, **Bond issuers with known issuer type** and **Bond issuers with known market class** show coverage over the gross exposure of the identified bond groups (excluding closing rows). In **Treemap** and **Sunburst**, each asset class drills down into issuer type and then market class; closing rows remain directly under the asset class and **Leverage offset** is noted below the chart.

### Local currency and hard currency

For every bond group and every issuer-type subtotal, GT splits **Amount** in the reporting currency into **Local currency**, **Hard currency** and **Unknown currency**. For directly held bonds, GT compares the security’s currency with the currency of the issuer’s country. For funds, the fund’s share-class currency is never used; only the denomination currency reported for each individual bond holding counts. This cleanly separates, for instance, an emerging-market local-currency government bond fund from a USD-denominated emerging-market bond fund.

{{% callout style="info" title="Limits of currency classification" %}}
Currency classification depends on the denomination data supplied by the holdings source and on standard country currencies:

- **Holdings sources and uploaded files**: Currently only iShares provides bond denomination currencies. Holdings from other fund providers and uploaded holdings files (which carry no currency column) appear under **Unknown currency**.
- **Country currency scope**: GT determines the local currency from the standard currency of the issuer’s country without a custom override table. Euro-area issuers count EUR as local currency. Countries whose standard currency is USD (such as Ecuador, British Virgin Islands or Timor-Leste) count USD as local currency, whereas Panama and El Salvador treat USD bonds as hard currency because their national ISO currency codes differ.
- **Supranational issuers**: Supranational institutions and the European Union have no country code. They appear under **Government-related** with market class **Not classified**, and their exposure remains under **Unknown currency**.
{{% /callout %}}

## Commodities

The **Commodities** tab covers exclusively open positions of the **Commodities** asset class, without cash accounts. In the **Sectors** tab, commodity instruments remain under **Other assets** so physical goods and corporate business sectors stay clearly separated.

GT breaks commodity exposure down into two levels: five economic **Commodity groups** (**Precious metals**, **Energy**, **Industrial metals**, **Agriculture** and **Livestock**) and 26 individual **Commodities** (such as Gold, Silver, WTI crude oil, Brent crude oil, Natural gas, Copper, Aluminum, Corn, Wheat or Soybeans). When a fund publishes complete group totals but names only its largest individual commodities, GT reports the known individual commodities and closes the remaining share inside the respective group as a remainder row (such as **Other precious metals** or **Other energy commodities**). Selecting **Commodity groups only** switches from the two-level view with bold group subtotals and **Share of group %** to a flat list of commodity groups. Expand any row to see the contributing securities with account value, leverage, exposure, weight and amount.

Closing rows follow the economic commodity groups so the table reconciles to the **Grand total** in the footer: **Non-commodity / collateral** (such as cash or money-market collateral in futures funds), **Unclassified**, **Leverage offset** for leveraged products and **Outside the classification**. Above the table, **Commodity groups**, **Individual commodities** and — when positive — **Non-commodity / collateral** show gross coverage before netting, so short positions do not distort coverage figures.

In **Treemap** and **Sunburst**, detail mode drills down from **Commodities** into the commodity group and individual commodity (or one level in **Commodity groups only** mode). Closing rows sit directly on the first level and **Leverage offset** appears in the note below the chart. The **Bar chart** orders all leaves descending by amount.

{{% callout style="info" title="Limits of commodity classification" %}}
- **Only two data sources enabled**: Of the commodity sources, `invesco` for the US commodity futures ETFs of Invesco and `six` for the commodity ETFs and ETCs listed on SIX Swiss Exchange are enabled after installation. Until the administrator enables further [commodity sources]({{% relref "/admindata/adminonly/lookthrough" %}}#enable-sources) such as `just_etf` or `landg`, the other commodity instruments appear under **Unclassified**. Manual distributions and their proxies are the exception.
- **Broad baskets and US precious-metal ETFs**: Synthetic multi-commodity funds without a freely available index breakdown, long/short commodity strategies, US futures funds without reported commodity futures and US-listed physical precious-metal ETFs yield at most their commodity group automatically or remain unclassified. For these instruments, enter a manual commodity distribution or choose a proxy in [sector classification]({{% relref "/watchlistinstrument/sectorpanel" %}}).
- **Top-N breakdowns**: Providers such as L&G publish commodity groups completely but name only about the ten largest individual commodities; the remainder stays inside each group (for example **Other agricultural commodities**).
- **Undated metadata**: Profiles from SIX, justETF and extraETF as well as manual and derived profiles carry no as-of date and therefore appear in the report notices under **Undated or outdated sector data**.
- **Grouped contracts and niche commodities**: Closely related contracts are combined (soybeans, soybean oil and soybean meal under **Soybeans**; all wheat grades under **Wheat**; Henry Hub and TTF under **Natural gas**; live and feeder cattle under **Cattle**). Commodities outside the 26 types (such as lithium, cobalt, ethanol or carbon allowances) remain unclassified without an administrator mapping.
- **Multi-asset funds**: Commodity allocations inside multi-asset funds are not split out into the **Commodities** tab.
{{% /callout %}}

## Overlap
Two funds overlap to the extent that they hold the same companies. For every common company, GT takes the smaller of the two weights and adds them up. If fund A holds Apple at 5% and Microsoft at 3%, and fund B holds Apple at 4% and Microsoft at 6%, the overlap is 4% plus 3%, that is 7%.

The matrix shows the **Company overlap** of every pair of your funds with a known composition. The diagonal shows the identified share of the fund itself. It cannot have more in common with any other fund. The list below shows each pair with its **Status**. **Upper bound** is the smaller identified share of the two funds. **Share class overlap** counts identical share classes only: if one fund holds Alphabet A and the other Alphabet C, they overlap fully by company but not by share class. Expand a pair to see the five largest common companies with their weight in each fund.

GT measures the overlap on the composition before the product's leverage. The leverage of a product therefore does not change the overlap. If a fund has negative weights in its composition, the status is **Not comparable**. If GT knows no single holding of one of the two funds, it is **No comparable data**. In both cases the matrix cell stays empty. An empty cell therefore does not mean that the funds do not overlap.

{{% callout style="info" title="Historical valuation dates" %}}
Holdings, prices and exchange rates refer to the valuation date. GT applies the currently published fund composition and the current grouping of companies.
{{% /callout %}}
