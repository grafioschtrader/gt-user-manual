---
title: "Security lookup at data providers"
date: 2026-12-25T12:00:00+01:00
draft: false
weight: 5
archetype: "default"
---
A new security requires up to four connectors with their URL extensions as well as details such as name, ticker, maturity, distribution frequency and denomination. The lookup at the data providers determines these details from **ISIN**, **currency**, **stock exchange** and **asset class**. It checks every proposed connector with a request for real price data before you take it over. For the freely accessible data providers neither GTNet nor a paid subscription is needed.

The **Provider Lookup** button is located at the bottom of the edit dialog of the security. It becomes active as soon as **ISIN**, **currency**, **stock exchange** and **asset class** are filled in. The asset class is required because it determines which data providers and connectors come into question: a bond is looked up at other sources than a share, and a bond receives neither a dividend nor a split connector. A ticker you have already entered serves as an additional search term. The lookup saves nothing; the chosen values are transferred to the edit dialog, where you check them and save as usual.

```mermaid
graph TD
    A[Enter ISIN, currency, stock exchange and asset class] --> B[Provider Lookup]
    B --> C[Data providers covering stock exchange and asset class are asked]
    C --> D[The same listing of different providers is merged into one row]
    D --> E[The URL extension of each connector is derived and a trial request is run]
    E --> F[Choose the listing and one connector per feed]
    F --> G[Apply fills the edit dialog]
    G --> H[Check and save]
```

## Data providers asked
The lookup searches SIX, Deutsche Börse (Xetra and Frankfurt), Wiener Börse, Euronext, Yahoo, onvista, Boursorama, Consorsbank and OpenFIGI. A provider is asked only when it covers the chosen stock exchange and the kind of instrument; the exchanges themselves supply the most detailed master data, for bonds for example the maturity, the denomination and the coupon dates. EOD Historical Data is asked in addition when a [Connector-Api-Key]({{% relref "/admindata/connectorapikey" %}}) is stored for this connector. When a provider does not answer or answers with an error, it appears in the **Hints** table; the results of the other providers are kept.

Most providers cannot find an index by its ISIN, and its symbol follows no fixed rule (Yahoo carries the S&P 500 as `^GSPC`). For an index GT therefore first determines the index code, for example at Nasdaq Nordic or in the index list of EOD Historical Data, and then asks Yahoo and EOD Historical Data with this code. When no source finds the code, enter it in the **Ticker/symbol** field before the search, for example `OMXH25` for the OMX Helsinki 25.

## Tables "Hints"
What the lookup could not resolve is shown in two tables with the columns **Severity**, **Field / topic** and **Hint**. A table appears only when there is something to report. The **Hints** table is placed above the base data and concerns the lookup as a whole; it appears even when no listing was found. The **Hints on the selected listing** table is placed between the base data and the connectors and changes with the chosen listing.

The most important hint concerns the **Stock exchange**. When a provider does not find the security on the chosen stock exchange but on another one, the hint names that stock exchange. An example is Chegg (ISIN US1630921096), which is traded on the NYSE. When it is looked up with the stock exchange NASDAQ, Boursorama and onvista report that they found it on XNYS. Since US shares are traded on all US exchanges, the connectors deliver prices anyway, and the wrong stock exchange would otherwise go unnoticed. When the lookup finds no listing at all, this hint is an **Error**, otherwise a **Warning**.

For the chosen listing the lookup reports the following:
- No provider delivers a value for **Trading from**. The form then keeps its value, for a new security 2000-01-03, even if the prices start much later.
- For a directly held bond the **Active until date**, the **Distribution Frequency** or the **Denomination** is missing.
- For a distributing security neither the master data nor a dividend connector deliver the **Distribution Frequency**.
- No provider delivers the **Ticker/symbol**.
- The master data of a provider could not be fetched, so the row shows only the values of the search.
- The type a provider reports contradicts the chosen asset class; in the base data **Type contradicts** is then checked.
- Two providers report different values for **Trading from**, **Active until date**, **Distribution Frequency** or **Denomination**. The hint names the deviating and the value taken over with their providers. Different spellings of the name are not reported.

A missing value means that the corresponding field in the edit dialog remains unchanged. Check it after applying.

## Table "Base data"
Each row is a listing, i.e. the security on the chosen stock exchange in the chosen currency. When several providers find the same listing, their details are merged into one row; the **Provider** column names all sources involved. The details of the exchange itself take precedence, the other providers only add what is still missing. The **Asset class** and **Financial instrument** columns show your choice. When a provider reports another type, for example a bond instead of a share, **Type contradicts** is checked; then check the asset class before taking over.

When the providers find the same security under different tickers, several rows result whose names are often spelled differently, for example «FIVERR INTL» and «Fiverr International». In the **Take over name** column you check which name is transferred to the edit dialog, regardless of the row you choose for the connectors. When the **Name** field in the edit dialog is empty, GT proposes the first name that is not written entirely in capitals. When it already holds a name, nothing is checked and your name remains when applying, for example when you only look for new connectors for an existing security. If you prefer the name of a provider, check it. A checked box can also be cleared again.

Expanding a row shows further master data such as **Issuer country**, **Trading from**, **Active until date**, **Distribution Frequency**, **Denomination**, **Product hyperlink** and **Stock exchange hyperlink**, each with the provider the value comes from. **Further data of the provider** lists details GT has no field of its own for, such as the coupon of a bond.
- The **Distribution Frequency** comes from the provider or is derived from the past distributions. For a distributing fund or a listing traded for less than a year, GT never proposes **None**.
- The **Stock exchange hyperlink** comes from the exchange itself or is built from the ticker or the ISIN for many further exchanges, for example NASDAQ, NYSE, London, Tokyo, Hong Kong, South Korea, Toronto, Sydney, Milan, Madrid, Stuttgart and Munich. For the Bolsa Institucional de Valores (BIVA) in Mexico GT asks the exchange for the page of the issuer, for Stockholm and Copenhagen the Nasdaq Nordic search for the page of the security.
- The **Product hyperlink** is built only from issuer pages, currently for funds and ETFs of UBS. Pages of comparison portals are not proposed.

## Connector tables
Once you have chosen a listing, the tables **History connector**, **Intraday connector**, **Dividend connector** and **Split connector** appear below it. Every activated connector is offered that supports the stock exchange and the asset class and whose URL extension can be derived from the data found or that needs none. Connectors that require an API key appear only when it is stored. A [generic connector]({{% relref "/basedata/genericconnector" %}}) is offered as soon as it is activated and its endpoint has a [URL extension rule]({{% relref "/basedata/genericconnector/endpoints#url-extension-rule" %}}); the lookup then builds its URL extension by that rule.

For every connector GT runs a **Trial request**, as is also done when the security is saved, and shows a **Sample value** with its date and the number of **Records** delivered. The **Detail** column explains a failed trial request. Only a connector whose trial request returned **OK** can be chosen. For dividends and splits **No data** can be chosen as well, since many securities simply had no such event in the period checked. When exactly one connector of a table can be chosen, it is already selected.

For an asset class that cannot have dividends or splits, such as a directly held bond, the corresponding table does not appear, just as in the edit dialog. When the instrument distributes nothing, the table of dividend connectors is disabled and no dividend connector is taken over.

## No data provider finds the security
Some securities are carried by none of the data providers asked, for example a share traded only on the over-the-counter platform OTC-X. So that the lookup can still propose something, GT then checks the connectors whose URL extension can be built from ISIN, currency, stock exchange and the ticker of the edit dialog alone, including generic connectors with a matching rule. This requires a valid ISIN and a stock exchange that has prices. When a history or intraday connector delivers prices, a row with the provider **query** appears. The table **Hints** then warns that no data provider lists the instrument on the chosen stock exchange and that name and master data must be entered by hand.

This row contains only the values you entered yourself and no name. A name you have already entered in the edit dialog remains when applying. When none of these connectors delivers prices, the result stays empty as before.

## Prices from cash.ch
An administrator can activate the initially disabled cash.ch connector once permission to use the data has been confirmed. It delivers prices of shares, bonds, ETFs, funds, indices and structured products. GT does not pass these prices on via GTNet: **Send historical price data** and **Send intraday prices** are switched off and locked for such a security.

The URL extension consists of three numbers: **security number-market-currency**. It is the same for both feeds.

| Security | URL extension | Meaning |
|---|---|---|
| Medacta share | `46852522-4-1` | SIX, CHF |
| SMI index | `998089-4-1` | SIX, CHF |
| Structured product | `147482642-880-1` | Structured products in Switzerland, CHF |
| Allianz share | `322646-44-814` | Xetra, EUR |
| Apple share | `908440-67-333` | Nasdaq, USD |
| Migros Bank (CH) Fonds 45 | `2340656-393-1` | Net asset value, CHF |

The Swiss security number (Valor) is at the end of the address of the instrument page on cash.ch. For other markets, open the instrument on [fuw.ch](https://www.fuw.ch/boerse); the address there ends with the same three numbers. For Swiss securities on SIX, the lookup builds the URL extension itself if the currency is CHF, EUR or USD. In all other cases, enter it by hand.

**Price history covers only about ten years.** Prices before a spin-off may differ from those of the exchange, as may individual days. For instruments on SIX, the connector **Swiss Stock Exchange** is therefore the better choice.

### Net asset value of Swiss funds
For a Swiss fund with a daily net asset value (NAV), select CHF and the Swiss primary market without a market identifier code (MIC). The lookup checks the SWF fund listing separately from any stock exchange listing. ETFs and real estate funds have no net asset value here; use their SIX listing.

For ISIN `CH0023406561`, the URL extension for both feeds is `2340656-393-1`. Apply the verified history, the intraday price or both. The ticker stays unchanged.

Check the earliest price date, especially for older funds. The intraday price shows the latest published NAV with its valuation date, which may be several days old. Previous close and daily change remain blank.

## Apply
**Apply** closes the dialog and transfers the details of the chosen listing and the chosen connectors with their URL extensions to the edit dialog. For a feed without a chosen connector the previous setting remains unchanged. The **Distribution Frequency** comes from the chosen dividend connector; when it leaves the frequency open, for example because the security distributed for the first time in the current year, GT takes the value the other dividend connectors agree on. Check the values taken over and save the security as usual; GT checks the connectors once more when saving.

{{% callout style="info" title="Limits of the lookup" %}}
The lookup applies to securities; currency pairs have a search of their own, see [Searching connectors at data providers]({{% relref "/watchlistinstrument/instrument/currencypair#searching-connectors-at-data-providers" %}}). A [generic connector]({{% relref "/basedata/genericconnector" %}}) without a URL extension rule or with a provider-specific identifier is not offered; its URL extension still has to be entered by hand. The trial request is a snapshot: a connector that delivers data today may fail later. For stock exchanges that none of the data providers carries, the lookup finds no listing. For Hamburg, Berlin, Shanghai, Shenzhen, Jakarta, B3 and Cairo no stock exchange hyperlink is proposed.
{{% /callout %}}

Next to **Provider Lookup** the **GTNet Lookup** button may appear. It asks other GT instances in GTNet and is independent of the lookup described here.

## Required entries
Each of the two buttons has a color stripe on its left. A bar in the same color at the right end of an input field means that this lookup needs the field. The green bar on the left still marks the fields that are required for saving.

| Button | Color | Required entries |
|---|---|---|
| **Provider Lookup** | Turquoise blue | **ISIN**, **currency**, **stock exchange** and **asset class** |
| **GTNet Lookup** | Violet | **Currency** and either **ISIN** or **ticker/symbol** |

A strong bar stands for a missing entry. It turns pale as soon as the field is filled in. For the **GTNet Lookup** one of the two fields **ISIN** and **ticker/symbol** is enough, so the violet bars at both turn pale together. Above the buttons, one line each names the entries that are still missing or reports **ready**. The violet bars only appear when the **GTNet Lookup** button is visible as well.

## Lookup for an ISIN change

GT uses the same lookup for an [ISIN change]({{% relref "/basedata/securityaction/securityisinrename" %}}) to create the new security. There GT chooses the listing and the connectors itself, without this dialog. When no data provider finds the new security, GT checks the connectors with ISIN, currency and stock exchange only, not with the ticker of the previous security, because after an ISIN change it is often no longer correct.
