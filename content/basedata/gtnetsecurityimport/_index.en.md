---
title: "GTNet Security Import"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 70
archetype: "default"
---
{{% callout style="warning" icon="fa fa-wrench" title="Work in Progress" %}}
The implementation of GTNet is not yet complete. This documentation describes the planned and partially implemented functionality.
{{% /callout %}}
The **GTNet Security Import** enables efficient creation of multiple securities via the GTNet peer network. Instead of manually configuring each security with metadata, data connectors, and asset classes, users can retrieve and automatically adopt information from other GTNet instances.
## Workflow
The feature follows a master-detail pattern in three steps:
1. **Create an Import Set**: Create a named set for the securities to be imported.
2. **Add Import Positions**: Specify ISIN, ticker, and currency for each security.
3. **Start GTNet Lookup**: The positions are queried in the background from accessible GTNet peers, and securities are automatically created or linked.
## Managing Import Sets
An **Import Set** serves as a container for related securities. A new import set can be created, edited, or deleted via the context menu.
- **Name** (required): A descriptive name for the import set, e.g., "Portfolio Migration 2024".
- **Note** (optional): Additional notes about the import set.
## Position Table
After selecting an import set, the associated positions are displayed in a table.
**Editable columns:**
- **ISIN**: The International Securities Identification Number (max. 12 characters).
- **Ticker/symbol**: The stock exchange symbol (max. 6 characters).
- **Currency**: The ISO 4217 currency code (e.g., USD, EUR, CHF).
**Read-only columns (after linking):**
- **Linked Security**: The name of the found or created security.
- **Asset Class**: The category of the security.
- **Financial Instrument**: The instrument type.
- **Sub-asset class**: The subcategory.
{{% callout style="info" title="Validation" %}}
At least ISIN or ticker must be provided. Currency is always required.
{{% /callout %}}
## Adding Positions
There are two ways to add positions:
- **Manual**: Use the context menu **Create Import Position** to add a new row and enter the data.
- **CSV Import**: Use **Upload CSV File** to import multiple positions at once. The CSV format uses semicolon as delimiter with column headers `isin`, `tickerSymbol`, and `currency`.
## Starting the GTNet Lookup
After positions have been entered, the lookup can be started via the context menu **Import securities from GTNet**. A background job queries the accessible GTNet peers and links or creates securities based on the best match.

If a position has an ISIN, only the ISIN counts. GT links an existing security with this ISIN and currency and otherwise creates it. This also applies when another security already has the same ticker, for example the one with the old ISIN before a [security action]({{% relref "/basedata/securityaction" %}}). If no peer knows the ISIN, the position remains without a security. GT searches by ticker and currency only for a position without an ISIN.
{{% callout style="warning" title="Background Job" %}}
The GTNet lookup runs as a background job. The current view is **not automatically updated**. To check the import status, use the **Background Jobs** in the system menu. Once the job is complete, you can manually refresh the view to see the linked securities.
{{% /callout %}}
{{% callout style="info" title="Daily Limit for Users with Limits Privilege" %}}
Users with the "Limits" privilege are subject to a daily limit on the number of securities that can be created via GTNet (default: 150 per day). If more positions are requested than the limit allows, the import process stops and the remaining positions are not processed. The status can be viewed in the **Background Jobs**, where a corresponding error message is also displayed. Securities already created are retained. Linking to existing securities does not count against the limit.
{{% /callout %}}
{{% callout style="info" title="Ownership of Imported Securities" %}}
Securities created via GTNet are publicly accessible and do not belong to any specific tenant. All users of the instance can use these securities. The owner is not the user who triggers the GTNet import but the main administrator of the instance. Users with the "Limits" privilege therefore cannot change imported securities directly, not even those from their own import. As with any security of another user, their changes go to the owner as a change proposal.
{{% /callout %}}
## Historical Price Data Import
After creating securities, historical price data is automatically imported. GTNet determines the optimal data provider: The system queries all reachable GTNet peers for their available data coverage, meaning the earliest and latest date of existing price data. The peer with the longest historical coverage and best success rate is selected, and historical price data is fetched from that peer. If no GTNet peers offer historical data for the security in question, the configured data connectors are used as a fallback. Prices before the **Trading from** date of the security are not taken over.

## Splits and Dividends
GT takes over the splits from the peer together with the master data. The security does not need a split connector of its own for this. Before saving, GT compares each split with the loaded prices. If these still contain the price jump of the split on the split date, they are not adjusted for it, and GT leaves the split out. This can only be recognised for a ratio of at least 1 : 2 or 2 : 1. A split by which a data provider expresses a [spin-off]({{% relref "/basedata/securityaction/spinoff" %}}) is not passed on by the peer, provided it has recorded the spin-off.

In the following cases GT additionally reads the splits in a background job of its own, provided the security has a split connector. The data of the connector then replaces that of the peer.
- The peer does not know the splits, or its own split connector does not work. This also applies to instances with an older GT version.
- A split does not fit the loaded prices.
- The latest split was only a few days ago, and the prices may not be adjusted yet.

GT always loads dividends in a background job of its own, provided the security has a dividend connector. What a background job loads appears only a few minutes after the import.

For a security that already existed and was only linked, the import changes neither splits nor dividends.
{{% callout style="info" title="Not All Peers Provide Price Data" %}}
Providing security metadata and historical price data are separate functions in GTNet. A peer instance may offer security information without providing historical price data. In such cases, the system automatically falls back to local data connectors.
{{% /callout %}}
## Editing the Linked Security
After successful linking, the imported security can be opened and modified via the context menu **Edit Security**. This allows correction of metadata, asset classes, or data connectors.
## Deleting Positions and Securities
The context menu offers two deletion options:
- **Delete Record Import Position**: Deletes only the position entry. The linked security remains intact and can still be used in the system.
- **Delete Linked Security**: Removes the link between position and security and deletes the security from the system. The position remains and can be queried again via GTNet. This option is useful when the imported security does not match the desired result. It is available only for securities that the import itself created. A security that already existed and was only linked cannot be deleted here.
## Verifying Transferred Data
After the GTNet lookup, the created securities should be visually reviewed:
- **Connector Availability**: The peer instance may deliver securities with data connectors that are not available on your own instance. This often occurs with connectors that require a paid subscription. Check whether the historical and intraday connectors work for your instance.
- **Asset Class Differences**: The "Sub-asset class" is user-defined and may vary between instances. If your instance lacks a label, or the counterpart groups by sector instead of by country and region, GT may assign a wrong asset class. In both cases the import gap **Asset Class** appears. Review the asset class assignment and adjust if necessary, see [Exchanging securities over GTNet]({{% relref "/basedata/assetclass#exchanging-securities-over-gtnet" %}}).
- **Ticker Symbol Limitations**: When searching only with ticker and currency (without ISIN), results may be inaccurate. Unlike ISIN, which is globally unique, the ticker symbol is not unique and may refer to different securities on different exchanges. ISIN-based lookups are more reliable. If several existing securities have the ticker, GT links none of them and shows the import gap **Ambiguous Ticker**.
## Extended Details
Rows in the position table can be expanded to display additional information. For a linked security these are its data connectors, for an incomplete transfer the import gaps.
### Linked Security
When a security is linked, the expanded view shows the URLs of the configured data connectors for historical prices, intraday prices, dividends, and splits.
### Import Gaps
When the GTNet lookup received a result from a peer instance but GT could not take it over completely, the **Import Gaps** are displayed. They also appear for a linked security, for example when it lacks a connector. A connector gap disappears as soon as the linked security has a connector for this kind of data.
{{% callout style="info" title="When Do Import Gaps Occur?" %}}
Import gaps occur when the local instance does not support all configurations from the peer instance. The peer instance sends information about the security, but certain elements cannot be mapped locally. This does not necessarily prevent the security from being created, but it documents the discrepancies.
{{% /callout %}}
The table shows for each gap the **Gap Type**, the **Expected Configuration** (what the peer instance offers), and the **GTNet Domain** (from which peer instance the result came). The following gap types can occur:
- **Asset Class**: Your instance does not have the combination of asset class, sub-asset class, and financial instrument of the peer instance. In this case GT assigns a similar asset class to a new security if possible, which you have to check. The asset class of a security that already existed stays unchanged. The expected configuration shows the format "Asset Class / Sub-asset Class / Financial Instrument" from the peer instance.
- **Intraday Connector**: The peer instance uses a connector for intraday prices that is not available locally. The expected configuration shows the connector name (e.g., "yahoo", "finnhub").
- **History Connector**: The peer instance uses a connector for historical prices that is not available locally.
- **Dividend Connector**: The peer instance uses a connector for dividend data that is not available locally.
- **Split Connector**: The peer instance uses a connector for stock split data that is not available locally.
- **Ambiguous Ticker**: The position has no ISIN, and several securities on your instance have this ticker in the same currency. In this case, the **Expected Configuration** column lists the ticker, the currency and the ISINs of these securities. Enter the correct ISIN in the position and start the lookup again.
{{% callout style="warning" title="Connectors Requiring Subscription" %}}
Some connectors require a paid subscription and an API key. If the peer instance uses such connectors but your instance does not have a corresponding API key configured, a connector gap will be displayed. The security can still be created, but the affected price data must then be obtained through a different connector.
{{% /callout %}}
### Getting a Missing Connector from GTNet
When a history or an intraday connector is missing, a counterpart may offer it as a [generic connector]({{% relref "/basedata/genericconnector/gtnet" %}}). An administrator selects the gap and then **Generic connectors from GTNet...** in the context menu. GT asks the counterparts for this connector only.
1. Take over the offered connector. If you already have it in another version, update your own.
2. Activate a new connector in the view of the generic connectors.
3. If the position has no security yet, start the GTNet lookup again. If one is already linked, enter the connector yourself with **Edit Security**.

The following limits apply:
- The import does not add a connector to securities that are already linked.
- A connector built into GT is not exchanged. It comes with a newer version of GT.
- There is no such way for dividends and splits, because generic connectors load prices only.
- Without administrator rights you see which connector is missing, but you cannot open the offers.
