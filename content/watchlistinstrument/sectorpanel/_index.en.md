---
title: "Sector classification"
date: 2026-12-21T12:00:00+01:00
draft: false
weight: 28
archetype: "default"
---
Select a security, for example in a watchlist, and choose **Sector classification** from the context menu. **Published profile** shows the weights used in [sector allocation]({{% relref "/reportportfolio/sectorallocation" %}}). **Largest constituents** lists the largest identified shares in the fund. An aggregate distribution can provide sector weights even when no individual holdings are available.

## Check dates and sources
The as-of date describes the holdings. **Fetched** shows when GT received the data. **Computed** can be later, for example after a correction to a share’s sector. **Last attempt per source** also shows unsuccessful requests. The last usable profile survives a failed refresh. For a proxy, you can see both the reference security and its source. If the sector of a share comes from another [GTNet instance]({{% relref "/admindata/gtnet" %}}#sector-and-look-through-data), **GTNet peer** shows the counterpart and **Origin** the source it obtained the sector from. The same applies to the published profile of a fund whose composition comes from a counterpart. If the counterpart has been deleted, it is no longer shown.

GT may identify a share before it knows the sector. GT marks a profile as “Partially evaluated” if more than 15% of its gross weight remains unresolved. If you see “Replication unconfirmed”, check whether the reported holdings actually track the index.

## Which ETF issuers supply individual holdings
For the companies and countries in the [look-through]({{% relref "/reportportfolio/lookthrough" %}}), GT needs the individual holdings of a fund. GT obtains them directly from the issuer of the ETF. GT recognises the issuer by the **Product hyperlink** of the security if it points to the issuer's product page. A link to a general price page, for example from SIX or fundinfo, is not enough. In that case an administrator can enter the [issuer reference]({{% relref "/admindata/adminonly/lookthrough/sectorreplication" %}}). An administrator must also enable the issuer's source in the [data sources]({{% relref "/admindata/adminonly/lookthrough" %}}).

| Issuer | Individual holdings |
|---|---|
| iShares | Yes, through the Swiss offering of iShares. The fund must be listed there. |
| Xtrackers, including former db x-trackers | Yes. For a swap-based fund GT does not use the substitute basket it holds. |
| Amundi, including former Lyxor funds | Yes. For a swap-based fund GT does not use the substitute basket it holds. |
| Invesco | UCITS funds only for equity and bond funds (US equity funds such as the Invesco QQQ Trust are not retrieved). For US commodity futures ETFs (such as the Invesco DB Commodity Index Tracking Fund), GT retrieves the commodity futures holdings. |
| SPDR (State Street) | US funds such as the SPDR S&P 500 ETF Trust by their US ticker. UCITS funds by the ticker and exchange code at the end of the product link, such as `zprr-gy`. The file does not state the replication; for a UCITS fund to serve as a reference security, set its replication to physical. |
| VanEck | Yes. |
| L&G | Yes, but the source is disabled by default. For L&G commodity ETFs, GT also reads the index group and top-10 commodity weights even when replication is synthetic. |
| UBS | No. UBS rejects automated requests. |
| Vanguard | No. Vanguard publishes only the ten largest holdings freely. |
| ProShares | No. These funds hold swaps and futures instead of the shares of the index. |
| Others such as Global X, First Trust, Franklin Templeton, HANetf, J.P. Morgan or Ossiam | No, there is no connection for them. |

Without individual holdings GT often still shows an aggregate sector distribution from Yahoo in the sector allocation. In the look-through, however, such a fund appears without companies and without countries. Gold and other commodity ETFs contain no companies that GT could assign; their breakdown into commodity groups and individual commodities appears under **Commodity weights** in this panel and in the **Commodities** tab of [look-through]({{% relref "/reportportfolio/lookthrough" %}}#commodities). Alongside L&G and Invesco US, GT uses the metadata sources **SIX**, **justETF** and optionally **extraETF** for commodity ETFs and ETCs when enabled.

### Cover an unsupported ETF with a proxy
For an ETF without a connection, an ETF on the same index from a supported issuer often helps. Enter that ETF as a security with the product hyperlink of its issuer. You do not need to own it. Then open the sector classification of the unsupported ETF and choose **Choose proxy**. At the next load of the sector data, GT takes over the composition of the proxy. For example, the UBS ETF (CH) – SMIM can use the composition of the iShares SMIM ETF (CH), because both track the SMIM.

The proxy must have a leverage factor of 1, and its replication must be confirmed as physical. For public securities an administrator chooses the proxy. Further conditions are described under [Proxy and issuer]({{% relref "/admindata/adminonly/lookthrough/sectorreplication#proxy-and-issuer" %}}). If the two funds do not track exactly the same index, for example an FTSE and an MSCI index for emerging markets, the adopted composition is only an approximation.

## Product link the issuer no longer knows
When an issuer closes or merges a fund or moves its page, it no longer finds the product under the **Product hyperlink**. If two requests in a row fail this way, the creator of the security receives the message "Product link of a fund no longer found by the issuer"; for a private security its owner receives it. By default it arrives internally and by e-mail; one run combines all affected funds of a user in a single message. At the same time the fund appears under [Instrument defects]({{% relref "/watchlistinstrument/instrumentdefects" %}}) with the cause **Product link broken**.

Until it is corrected, the look-through shows the last known holdings of the fund. You have three options: correct the product hyperlink in the security, ask an administrator for an [issuer reference]({{% relref "/admindata/adminonly/lookthrough/sectorreplication" %}}), or choose a [proxy](#cover-an-unsupported-etf-with-a-proxy). A temporary outage of the issuer, a changed file or an issuer reference trigger no message. Once the issuer delivers holdings through the link again, the defect disappears by itself.

## Enter your own data
An administrator manages public securities. **Set sector** applies to all listings of the same share and every fund holding it. With write access to your own tenant you can edit its private securities. GT sends no private identifiers to providers.

Choose **Manual distribution** if you know only the sector shares. Enter percentages of the whole security. Blank fields count as zero. The total must be 100%, even with negative weights. For a private share you can assign 100% to a single sector.

For a directly held bond, choose a single category under **Set sector**. If the provider gives no industry for a corporate bond, choose **Corporates, sector not stated**. For a convertible bond you can select this category or an economic sector. For other directly held bonds you can also choose **Sovereigns** or **Government-related**. When entering a mixed fund’s distribution, the available options depend on the asset class of each part. The equity portion excludes all three debt categories.

For a security in the **Commodities** asset class (including directly held physical commodities such as gold bars), choose **Edit commodity distribution**. In each row select the **Commodity group** and then a matching **Commodity** (or **Other** for a group remainder; **Non-commodity / collateral** and **Unclassified** always use **Other**). The percentages must add up to 100%, include at least one economic commodity group with a non-zero weight and carry a reason of up to 255 characters. Holdings file import and sector distribution are not available for commodities.

### Import holdings file
If you know the fund’s constituents, choose **Import holdings file**. Use a UTF-8 file with semicolons as separators. Copy the header exactly. This example contains two fictitious holdings.

```csv
as_of;isin;exchange;ticker;name;weight;asset_class;sector
2026-10-30;CH0000000114;;;Example A;62.5;EQUITY;TECHNOLOGY
2026-10-30;CH0000000122;;;Example B;37.5;EQUITY;HEALTH_CARE
```

Use the same date on every line. Enter weights as percentages with a decimal point. GT accepts complete lists totalling 99% to 101% and adjusts for rounding. A list of just the largest holdings is unsuitable.

Use an ISIN whenever possible. For public funds you can also enter the exchange code (MIC) and full ticker. For private files GT links shares by ISIN only. A private name and fallback sector stay with that fund. A known sector of the share takes precedence.

Use the [keys for the Holdings file source]({{% relref "/admindata/adminonly/lookthrough" %}}). The defaults are `EQUITY` for shares, `BOND` for bonds, `CONVERTIBLE_BOND` for convertible bonds, `NON_EQUITY` for other assets and `FUND` for nested funds. A nested fund remains unclassified. The sector may be blank. If an error occurs, check the indicated line. The previous composition stays in place.

A bond without an ISIN requires a name. For bonds and convertible bonds, the `sector` column accepts an industry or one of three codes. Use `SOVEREIGN` for sovereigns, `GOVERNMENT_RELATED` for government-related issuers and `CORPORATE_UNSPECIFIED` for corporates without a stated industry. GT rejects these three codes for shares.

**Import limits** shows the limits per file and tenant and your daily usage. Every input row counts, even when GT combines duplicate positions. Give a reason of up to 255 characters for each import or manual distribution.

## Change or remove a profile
Automatic updates preserve manual distributions and imported holdings. If the identity changes, check the assignment and choose **Confirm manual profile** if it still applies. **Remove manual profile** allows automatic classification again. Until a new profile becomes available, the position remains Unclassified. For leveraged or derived products, check how to [choose a proxy]({{% relref "/admindata/adminonly/lookthrough/sectorreplication" %}}).

Your personal export includes manual sector and commodity distributions, imported holdings and their associated shares for the securities in scope, together with replication decisions, issuer references and proxy choices. If the proxy target is missing from the export, select it again after restoring. Automatically loaded profiles and attempts are omitted. Deleting the account removes its private data. Shared decisions remain without a reference to the deleted account.
