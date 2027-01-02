---
title: "Unconfirmed replication"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 30
aliases: ["/admindata/sectorreplication/"]
archetype: "default"
---
Open **Administrative data** → **Admin only** → **Look-through** → **Unconfirmed replication**. The list shows public funds with published holdings whose replication method is still unknown. Funds with the highest market value held across tenants appear first. The name-based suggestion is a clue. Check the issuer’s product documentation.

## Physical or synthetic?
A physical fund holds securities to track its investments. A synthetic fund can hold a different basket as collateral and obtain the index return through a swap. Using the substitute basket would misrepresent sector exposure.

```mermaid
graph TD
  A["Check product documentation"] --> B{"Leverage factor equals 1?"}
  B -->|No| P["Choose an unleveraged physical proxy"]
  B -->|Yes| C{"Replication"}
  C -->|Physical| D["Use the fund’s own holdings"]
  C -->|Synthetic| E{"Provider describes the index exposure?"}
  C -->|Unknown| F["Keep the warning"]
  E -->|Yes| G["Confirm the source of the sector distribution"]
  E -->|No| P
```

Choose **Set replication**. While the method is Unknown, GT displays available holdings with the warning “Replication unconfirmed”. For Synthetic funds GT discards the fund’s own holdings — with the exception of the **Commodities** asset class, where synthetic commodity ETFs (such as the L&G All Commodities UCITS ETF) report their commodity index breakdown directly and keep their published commodity profile even when synthetic replication is confirmed. For other asset classes, remove a manually imported holdings file first. You may select aggregate data from Eulerpool or Yahoo as the **Source of the sector distribution** if it describes the market being tracked.

## Proxy and issuer
Open [sector classification]({{% relref "/watchlistinstrument/sectorpanel" %}}) and select **Choose proxy**. Find an accessible security tracking the same index with confirmed physical replication and a leverage factor of 1. Securities in the **Commodities** asset class follow a dedicated rule: every link in the chain must belong to **Commodities**, and the terminal target must have its own published commodity profile with at least 50% coverage by economic commodity groups — regardless of whether it uses physical or synthetic replication. Intermediate links may be a commodity CFD or a derived commodity instrument (for example, a derived gold instrument pointing through a gold CFD to a physical gold ETF). Public securities can only use public targets. Remove an existing manual profile first. If the composition is unavailable, the share remains Unclassified.

GT uses the proxy weights and applies the leverage of the held product once. Check the sign for short products in particular. A factor of 1 shows positive exposure. For a simple derivative with a direct one-to-one link, GT can select the reference automatically.

If GT cannot identify the issuer from the product link, enter the iShares product number, Xtrackers fund ISIN, US SPDR ticker or, for a SPDR UCITS fund, ticker and exchange code such as `ZPRR GY`, the ISIN of an Invesco UCITS fund (or a US ISIN for Invesco commodity ETFs), the VanEck fund ticker or the ISIN of an Amundi fund under **Issuer reference**. The VanEck ticker of an Irish UCITS fund often differs from its trading symbol, for example `UCTSMH` for the VanEck Semiconductor UCITS ETF. GT builds the download address from this identifier. Enable the corresponding [data source]({{% relref "/admindata/adminonly/lookthrough" %}}).

For an L&G UCITS ETF, a product link to L&G or LGIM is sufficient if the security has the share class ISIN. Otherwise enter this ISIN under **Issuer reference**. GT reads the replication method from the product page. If it is missing, replication remains unconfirmed. GT does not publish the basket of a synthetic equity or bond fund; for synthetic commodity ETFs such as the L&G All Commodities UCITS ETF, however, GT reads and publishes the commodity index weights directly. The `landg` source is disabled by default in `gt.sector.sources`, see [Enable L&G]({{% relref "/admindata/adminonly/lookthrough#enable-landg" %}}). Requests use the Swiss financial adviser profile.
