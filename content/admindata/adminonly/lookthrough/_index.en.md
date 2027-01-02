---
title: "Look-through - Sector key mapping"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 80
aliases: ["/admindata/sectormapping/"]
archetype: "default"
---
If much of a portfolio is Unclassified, open **Administrative data** → **Admin only** → **Look-through** → **Sector key mapping**. Start with unmapped keys carrying the most weight. The number of affected securities and companies and the examples help you identify what a key means.

## Map a key
Select a row and choose **Map key**. The mapping applies to one combination of source, dataset and provider key. A provider may use “Financial Services” in one dataset and “financial_services” in another.

| Dataset | Appropriate target |
|---|---|
| Exchange (`exchange`) | Four-character exchange MIC. Together with the ticker it identifies a listing. |
| Asset class (`assetClass`) | Equity, bond, convertible bond, other asset or nested fund. |
| Country (`country`) | Select the country for the provider’s spelling. The mapping applies to shares and bonds from this source. |
| Bonds (`bondSector`) | Company’s business sector or the applicable issuer category. |
| Commodity group (`commodityGroup`) | Economic commodity group, **Non-commodity / collateral** or **Unclassified**. |
| Commodity (`commodityType`) | Concrete individual commodity (excluding **Other**). |
| Sector data | The economic sector. Specify the provider’s taxonomy if known. |

Leave ambiguous keys open. After a sector mapping, GT re-evaluates stored observations. For an exchange or asset class, it flags affected funds for another retrieval. Commodity keys are normalised to lowercase and saving one queues all affected commodity securities from that source for a refresh. Then check [sector conflicts]({{% relref "/admindata/adminonly/lookthrough/sectorconflict" %}}) and [unconfirmed replication]({{% relref "/admindata/adminonly/lookthrough/sectorreplication" %}}).

### Mapping countries and bonds
For bonds, GT lists unknown country names with the weight of the affected holdings. After you assign a country, GT retrieves the affected funds again on the next load. Empty cells, dashes, “Supranational” and “European Union” generate no open country entry. The country of these institutions stays blank unless you supply a mapping.

For iShares, “Agency” and “Public Sector Collateralized” map to **Government-related**. “Corporates” and “Industrial” map to **Corporates, sector not stated**. The broad label “Industrial” alone does not identify a specific industry.

Private securitisations such as “Mortgage Collateralized”, “CMBS”, “Hybrid Collateralized”, “Covered Other”, “Whole Business”, “Stranded Cost Utility” and “Other” have no default mapping. Leave the key open while the issuer type is unclear. Assigning a business sector such as **Financials** makes GT count the position as corporate debt.

## Sources for the installation
Sector classification is enabled by default. Set `gt.use.sector=false` to hide its views and disable processing. This server setting takes effect after a restart. You select the sources GT queries in the [global settings]({{% relref "/admindata/globalsettings" %}}) with `gt.sector.sources`. As of GT 0.41.1, `derived`, `findb`, `yahoo`, `ishares`, `xtrackers`, `spdr`, `invesco`, `vaneck`, `amundi` and `six` are selected after installation. The source `landg` is not among them, see [Enable L&G](#enable-landg). An update changes an installation to this selection if it still has the former default `derived,yahoo`. Any other selection is kept. A change takes effect immediately. Without a selection, GT sends no provider requests. Local calculations and [file imports]({{% relref "/watchlistinstrument/sectorpanel" %}}) remain available.

For each selected external source, including those in the default, check that its terms allow automated retrieval, storage and display to all tenants of your installation. GT supplies no licence to redistribute provider data. The sector names are generic economic sectors. GT ships without company classifications.

| Source | Retrieval and storage | Visibility, export and redistribution |
|---|---|---|
| `derived` | GT uses the asset class or a linked security locally. A proxy can also supply individual holdings. | Visible to readers of the security. Only the proxy choice can be included in the personal export. |
| `yahoo` | GT requests equity profiles and aggregate fund sectors by symbol. It applies the equity share to express weights for the whole fund. It does not store the top ten as holdings. | Public profiles are visible to all tenants. Automatic profiles are excluded from exports. |
| `findb` | GT downloads FinanceDatabase equity lists from GitHub, caches the CSV files in `gt.sector.findb.dir` and matches by ISIN or listing locally. One version takes up to about 110 MB, depending on the exchanges needed. After downloading a new version, GT deletes the old one. No fund holdings. | Public equity assignments apply to all tenants. The CSV files stay on the server. |
| `eulerpool` | Requests use the ISIN. They need a [Connector-API-Key]({{% relref "/admindata/connectorapikey" %}}); without a key, Eulerpool rejects them. GT checks equity profiles, fund holdings and sector totals separately. It stores identified shares and their weights from usable holdings. | All tenants can see public profiles and the largest constituents. No export of automatically retrieved holdings. |
| `ishares` | GT requests holdings and replication method from BlackRock by product number. It stores identified shares and weights. | All tenants can see the public profile and largest constituents. No export of automatically retrieved holdings. |
| `xtrackers` | GT reads the DWS file by fund ISIN and stores identified shares and weights. For swap funds the file can describe the substitute basket. | All tenants can see the public profile and largest constituents. No export of automatically retrieved holdings. |
| `spdr` | GT reads the State Street file by ticker for US funds and by ticker and exchange code for UCITS funds, and stores identifiable shares with weights. A ticker alone without an exchange is insufficient. | All tenants can see the public profile and largest constituents. No export of automatically retrieved holdings. |
| `invesco` | GT requests the holdings and replication method of an Invesco UCITS fund by fund ISIN. A product link to an Invesco page is sufficient; GT then uses the ISIN of the security. It stores identified shares and weights. For US commodity futures ETFs (US ISIN), GT also retrieves the commodity futures holdings and books the remaining non-futures balance as **Non-commodity / collateral**. Invesco US equity funds are not retrieved. | All tenants can see the public profile and largest constituents. No export of automatically retrieved holdings. |
| `vaneck` | GT requests holdings and product structure from VanEck by fund ticker, taken from the product link or the issuer reference. GT accepts the answer only if the fund's domicile matches the country of the ISIN. It stores identified shares and weights. | All tenants can see the public profile and largest constituents. No export of automatically retrieved holdings. |
| `amundi` | GT requests the holdings and replication methodology from Amundi by fund ISIN, including former Lyxor funds. A product link to an Amundi or Lyxor page is sufficient; GT then uses the ISIN of the security. It stores identified shares and weights. For swap-based funds the list is the substitute basket and is not published. | All tenants can see the public profile and largest constituents. No export of automatically retrieved holdings. |
| `landg` | GT uses the share class ISIN to retrieve the holdings of an L&G UCITS ETF and stores identified shares and their weights. The balancing cash amount remains uncovered. For L&G commodity ETFs, GT also reads the index group weights and largest individual commodities with their as-of date — including for synthetically replicated funds. | All tenants can see the public profile and largest constituents. No export of automatically retrieved holdings. |
| `six` | GT reads metadata of commodity ETFs and ETCs from SIX Swiss Exchange by ISIN (underlying and replication method, undated). | Public profiles are visible to all tenants. Automatic profiles are excluded from exports. |
| `just_etf` | GT reads the investment focus of European commodity ETFs and ETCs from justETF by non-US ISIN (undated). | Public profiles are visible to all tenants. Automatic profiles are excluded from exports. |
| `gtnet` | GT asks connected instances for the sector, country and name of shares none of its own sources can classify, and for the composition of public funds. Commodity funds are not exchanged. | Classifications of public shares and profiles of public funds apply to all tenants. They are neither exported nor passed on to other instances. |
| `extra_etf` | Optional opt-in source (unofficial website API): GT reads commodity type, commodity class and replication method of European commodity ETFs and ETCs by non-US ISIN (undated). | Public profiles are visible to all tenants. Automatic profiles are excluded from exports. |

### Which sources to enable {#enable-sources}
The default is usually sufficient for equities and funds. Another source is worthwhile if you lack certain data:

- **SIX** (`six`, part of the default) names the underlying of commodity ETFs and ETCs listed on SIX Swiss Exchange. This lets GT assign Swiss gold, silver and platinum ETFs, for example, to the right commodity.
- **justETF** (`just_etf`) adds European commodity ETFs and ETCs that are not listed on SIX. For energy, justETF only names the commodity group, not the individual commodity.
- **extraETF** (`extra_etf`) supplies data similar to SIX and justETF through an unofficial interface. Next to these two, it rarely adds anything.
- **Eulerpool** (`eulerpool`) can supply the holdings of funds whose provider GT does not query directly. Check the result on a few funds first: GT prefers a list of holdings to the aggregated sectors of Yahoo even if the list is incomplete. This can make the sector distribution less accurate. In addition, these data have no as-of date.

SIX, justETF and extraETF only affect commodity ETFs and ETCs. They do not change the sectors of equities and equity funds. Even with these sources, broadly diversified commodity funds mostly remain **Unclassified**, because none of them states the weights of the individual commodities.

GT queries a newly enabled source in the next run, see [Refreshes and errors](#refreshes-and-errors).

### Enable L&G {#enable-landg}
L&G is the only fund provider source that is disabled by default. An update of GT does not enable it either. To use it, additionally select **landg** for `gt.sector.sources` in the [global settings]({{% relref "/admindata/globalsettings" %}}) as an administrator. GT then requests product pages using the Swiss financial adviser profile. Before enabling it, check that you qualify for this investor profile and that the terms for personal use cover your installation, including display to all tenants.

### Redistribution and export
GT passes sector data on over GTNet only if you [allow it](#sector-data-over-gtnet). It does not redistribute the original fund provider files. For a manually imported composition the associated shares and listings are included in the personal export. Private identifiers never trigger a provider request.

### Sector data over GTNet
With **GTNet peer** (`gtnet`) in `gt.sector.sources` your installation obtains missing sectors from other [GTNet instances]({{% relref "/admindata/gtnet" %}}#sector-and-look-through-data). The exchange of **Sector and look-through data** must be agreed with at least one counterpart. GT first asks FinanceDatabase and Eulerpool, then the counterparts, and Yahoo only for the rest, provided these sources are enabled. The sector of a counterpart applies only as long as none of your own sources knows one. In the [sector conflicts]({{% relref "/admindata/adminonly/lookthrough/sectorconflict" %}}) it counts neither as confirmation nor as contradiction, because the counterpart may have used the same source.

The composition of funds comes from other instances in the same way. GT uses the individual holdings of a counterpart only if none of your own sources supplies usable ones, but before any merely aggregated sector distribution. Because of the [procedure]({{% relref "/admindata/gtnet" %}}#sector-and-look-through-data) the counterparts learn the ISINs of all public funds that are due. The sectors of the shares contained come from your installation. If GT knows a bond issuer only from a counterpart, it appears in the [look-through]({{% relref "/reportportfolio/lookthrough" %}}) with its key, for example `C:912828`, until one of your own sources supplies the name.

With the server setting `gt.sector.gtnet.max.rows` you limit the number of shares and issuers in one composition. The default is 10000. GT neither passes on nor accepts larger compositions. A change takes effect after a restart.

You determine which data your installation passes on in the [global settings]({{% relref "/admindata/globalsettings" %}}) with `gt.sector.gtnet.share.sources`. The default is `ishares,xtrackers,spdr,invesco,vaneck,amundi,landg,findb`. GT checks sector, country and name separately: if the sector of a share comes from Yahoo and the country from FinanceDatabase, GT passes on only the country. For a fund, the source of its profile decides. Check whether the provider's terms allow you to pass data on, and otherwise remove the source. With `manual` you also pass on sectors set by an administrator, with `holdings_file` the data from imported holdings files, but no names from these files. Without a selection, GT passes on no data. A change takes effect immediately.

If a counterpart with a newer version knows a sector your version does not have, it appears as an unmapped key of the source **GTNet peer**.

## Refreshes and errors
The task **Refresh sector profiles and classify direct equities and fund holdings** runs on Sundays at 04:43 UTC by default. It covers active securities in watchlists and transactions and their required proxies. On a new installation, the first run about ten minutes after the first start also loads all included securities, even if they are not in a watchlist yet. It leaves out securities marked as [Instrument without price data]({{% relref "/basedata/bankruptsecurity" %}}#queries-that-are-dropped). Set `gt.sector.load.cron=-` to disable the schedule. You can still run a task manually or use **Refresh now**.

Set the intervals in calendar days in the global settings.

| Setting | Default | Applies to |
|---|---:|---|
| `gt.sector.refresh.fund.holdings.days` | 7 | Funds with individual holdings |
| `gt.sector.refresh.fund.other.days` | 30 | Other funds and products with issuer risk |
| `gt.sector.refresh.equity.days` | 180 | Equities |

An interval determines what is due at the next run. By default GT requests up to 500 equities over the network per run (`gt.sector.classify.max.per.run`). Requests to GTNet instances do not count towards this; they use the [daily request limit]({{% relref "/admindata/gtnet/requestlimits" %}}) of the counterpart. If a request fails, the last answer of the source is kept. A rejected configured key stops the provider for the rest of the run. For L&G, GT also stops requests for the rest of the run if the fund centre denies access (HTTP 401 or 403). The task monitor reports an error if a provider rejects its key or all usable requests fail. GTNet instances that cannot be reached do not cause an error. Check **Last attempt per source** for the security. “Not found” concerns identification. “Insufficient data” means the weights could not be calculated. “Data structure changed” calls for a connector check. “Superseded” means the security or its settings changed during the request.

## Thresholds and limits
The server setting `gt.sector.dominant.min` sets the minimum share for a dominant sector (default 0.5). Dated profiles older than 120 days are marked as outdated in reports. You change this period in the global settings with `gt.sector.max.age.days`.

| Server setting | Default |
|---|---:|
| `gt.sector.file.max.bytes` | 20 MiB per file |
| `gt.sector.file.max.unzipped.bytes` | 100 MiB per decompressed Excel file |
| `gt.sector.holdings.file.max.rows` | 5,000 positions per file |
| `gt.sector.holdings.file.max.new.issues` | 2,000 new equity identities per import |
| `gt.sector.holdings.tenant.max.rows` | 20,000 holdings across private funds per tenant |

Private securities also have daily per-user limits. Defaults are 10,000 imported rows and 50 saved distributions. Check **Import limits** in the sector classification dialog for the effective values.

After restoring a personal export into an empty installation, GT uses the supplied provider mappings and default limits for sector data. Reapply any custom mappings and daily limits you need.
