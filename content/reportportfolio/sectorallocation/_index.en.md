---
title: "Sector allocation"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 42
archetype: "default"
---
How much of your portfolio is invested in technology stocks through funds and direct holdings combined? Open the [look-through]({{% relref "/reportportfolio/lookthrough" %}}) for the tenant or a portfolio and select its **Sectors** tab. Choose a valuation date and expand a sector row. Each security shows its weight and contribution in the main currency. Select a security, and **Product hyperlink** in the context menu opens its product page, while **Sector classification...** opens its sector classification.

## How a fund contributes to several sectors
You hold a technology share worth CHF 1,000 and a fund worth CHF 4,000. The fund invests 25% in technology, 60% in health care and 15% in sovereign bonds. Your cash accounts hold another CHF 500.

| Row | Amount | Excluding cash | Including cash |
|---|---:|---:|---:|
| Technology | CHF 2,000 | 40% | 36.36% |
| Health care | CHF 2,400 | 48% | 43.64% |
| Sovereigns | CHF 600 | 12% | 10.91% |
| Cash | CHF 500 | – | 9.09% |
| **Total** | | **CHF 5,000** | **CHF 5,500** |

Select **Include cash** to add cash account balances. The amounts contributed by securities stay the same. Cash and commodities inside a fund count as **Other assets**. **Unclassified** shows the share for which information is missing. GT leaves this gap visible.

**Macro groups** combines the eleven economic sectors into Cyclical, Sensitive and Defensive. The change takes effect after **Apply**.

## Bonds by issuer
The CHF 600 in the example stays under **Sovereigns** even with **Macro groups** selected. Bonds issued by municipalities, government-guaranteed issuers and supranational institutions have their own **Government-related** row.

Corporate bonds count towards the issuer’s industry. A bank bond, for example, appears under **Financials**. If the provider identifies a corporate bond without specifying its industry, GT shows it under **Corporates, sector not stated**. All three debt categories remain separate when you group sectors.

## When a fund counts as a single position
Choose **Dominant sector** in the [securities account report]({{% relref "/reportportfolio/securityaccountreport" %}}) to see each position once. This also works for a single securities account. By default, the unique largest weight must account for at least half the sum of absolute weights. In the example, all CHF 4,000 appear under Health care. A tie or a smaller leading share gives Diversified. A missing profile gives Unclassified.

## How complete is the breakdown?
**With economic sector** shows how much of the gross exposure before netting falls into the eleven business sectors. GT reports separate percentages for sovereigns, government-related issuers and corporates without a stated sector. In this example, 88% falls into business sectors and 12% into sovereigns. The figures for issue sectors and asset class estimates refer to the part with an economic sector. A provider can supply a distribution even when the individual shares are unknown. A real estate fund may be classified by its asset class as an estimate.

The notes below the table show affected positions and amounts. Check the [sector classification]({{% relref "/watchlistinstrument/sectorpanel" %}}) for undated or outdated data, unconfirmed replication or a pending confirmation. A position with a missing price or exchange rate contributes zero.

{{% callout style="info" title="Historical valuation dates" %}}
Holdings, prices and exchange rates refer to the valuation date. GT applies the current published classification and fund composition. A subsequent change can therefore also alter the breakdown of an earlier portfolio.
{{% /callout %}}

## Leverage and negative amounts
For an inverse fund worth CHF 1,000 with leverage −1, the sector contributions total CHF −1,000. The **Leverage offset** of CHF +2,000 brings the total back to CHF 1,000. It is a calculated difference. CFDs and Forex contribute their account value once to **Outside the classification**. Shares can be negative or exceed 100%. For a total of zero or less, GT shows amounts only.

## Chart
**Show Chart** displays the allocation below the table. Under **Chart type**, choose **Treemap**, **Sunburst** or **Bar chart**. GT remembers your choice. The same chart is also available in the **Companies** and **Countries** tabs of the look-through.

Each tile shows the net amount of one row. If you hold a share and a short CFD on the same share, GT offsets both in the same tile. Because a tile cannot have a negative area, the treemap and the sunburst show one side at a time, starting with the positive amounts. If there are negative amounts, for example from an inverse fund, a short CFD or a CFD at a loss, the **Show negative side** checkbox appears. Use it to switch to the negative amounts and back. The area of a tile reflects the amount without its sign, while the label shows the signed amount and its share of the total. The top of the chart shows the sum of the displayed side and the net total, for example "Positive side CHF 900 · Net CHF 1,000". If a side has no amounts, the message "There is no position on this side." appears.

The **Leverage offset** belongs to neither side. It is a calculated difference, and as a tile it would outweigh the position that causes it. A note below the chart therefore names it, for example "Not shown: Leverage offset CHF 400". The **Bar chart** shows all rows with both signs, including the leverage offset.

With **Macro groups**, GT combines the sectors before offsetting. A short position in energy and a long position in technology then both fall under Sensitive, and the negative tile can disappear. In the companies chart, each side shows the 15 largest companies individually and the rest under Other companies.
