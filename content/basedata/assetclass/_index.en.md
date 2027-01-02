---
title: "Asset class"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 5
aliases: ["/basedata/instrumentbased/assetclass/", "/basedata/instrumentbased/"]
archetype: "default"
---
When recording an **instrument**, the **selection** of an **asset class** has a considerable influence on its characteristics. It also influences the reporting and the type of transaction that can be applied to an instrument.

+ As soon as an **instrument** references the asset class, only the "sub-asset class" property can be changed.
+ An asset class referenced by an **instrument** cannot be deleted.

## Create and edit asset class
An **asset class** is created, edited and deleted in the **main area** in the **Asset class view**. You can access this **view** in the **navigation area** on the static element "Asset class".
+ **Create** an **asset class** via the **context menu**.
+ **Edit** an **asset class** via the **context menu** when **the asset class is selected**.
+ **Delete** an **asset class** via the **context menu** with **the asset class selected**.

### Properties and table columns
As mentioned above, the properties can be changed to a limited extent. The properties and the table columns are identical and therefore do not require a differentiated description.

#### Asset class
The **asset class** property influences the selection of **financial instrument**; the following combinations are possible:

| Asset class            |          Direct investment         |                     ETF                    |           Mutal Fund          |            Pension fund           |                  CFD                  |                Forex               |  Issuer risk Product ETC/ETN etc.  |        Index not investable       |
| ---------------------- | :--------------------------------: | :----------------------------------------: | :--------------------------------: | :-------------------------------: | :-----------------------------------: | :--------------------------------: | :--------------------------------: | :-------------------------------: |
| **Equties**             | {{< svg "eq.svg" svg-icon-size >}} |    {{< svg "etf_i.svg" svg-icon-size >}}   |  {{< svg "f.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} | {{< svg "cfd_i.svg" svg-icon-size >}} |                                    | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
| **Fixed Income**              | {{< svg "bo.svg" svg-icon-size >}} |    {{< svg "etf_i.svg" svg-icon-size >}}   |  {{< svg "f.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} |                                       |                                    | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
| **Commodities**        | {{< svg "co.svg" svg-icon-size >}} |    {{< svg "etf_c.svg" svg-icon-size >}}   |  {{< svg "f.svg" svg-icon-size >}} |                                   | {{< svg "cfd_c.svg" svg-icon-size >}} |                                    | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
| **Money market**       |  {{< svg "m.svg" svg-icon-size >}} |    {{< svg "etf_i.svg" svg-icon-size >}}   |  {{< svg "f.svg" svg-icon-size >}} |                                   |                                       |                                    |                                    |                                   |
| **Real estate**        |                                    |    {{< svg "etf_i.svg" svg-icon-size >}}   | {{< svg "fr.svg" svg-icon-size >}} |                                   |                                       |                                    | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
| **Credit derivatives** |                                    |    {{< svg "etf_i.svg" svg-icon-size >}}   |  {{< svg "f.svg" svg-icon-size >}} |                                   |                                       |                                    | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
| **Multi asset**        |                                    |    {{< svg "etf_i.svg" svg-icon-size >}}   |  {{< svg "f.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} |                                       |                                    | {{< svg "ir.svg" svg-icon-size >}} | {{< svg "i.svg" svg-icon-size >}} |
| **Currency pair**      |                                    | {{< svg "etf_crypto.svg" svg-icon-size >}} |                                    |                                   |                                       | {{< svg "fx.svg" svg-icon-size >}} | {{< svg "ir.svg" svg-icon-size >}} |                                   |
| **Convertible bond**   | {{< svg "cb.svg" svg-icon-size >}} |    {{< svg "etf_i.svg" svg-icon-size >}}   |  {{< svg "f.svg" svg-icon-size >}} | {{< svg "f.svg" svg-icon-size >}} |                                       |                                    |                                    | {{< svg "i.svg" svg-icon-size >}} |

#### Sub-asset class

GT groups the supplied asset classes mainly by country or region. The sub-asset class identifies the region, for example “Stocks USA”. You can choose the labels in German and English. Use the same label wherever you refer to the same group, because **Grouped by Sub-asset class** in the [securities account report]({{% relref "/reportportfolio/securityaccountreport" %}}) combines your positions by it.

The country of a share or the investment region of a fund is usually unambiguous and rarely changes. Keep the supplied scheme for new entries too. If you are missing a country or region, create another asset class following the same pattern, for example “Stocks Poland” and in German “Aktien Polen”. Always fill in both languages.

##### Exchanging securities over GTNet
A uniform grouping is especially important if you obtain securities over GTNet or offer them to others. Each instance has its own asset classes. The counterpart therefore sends only the **asset class**, **financial instrument** and **sub-asset class**, and GT looks for the matching one among your asset classes. Asset class and financial instrument must be the same. GT compares the sub-asset class as text in German and English:
- If the label is the same on both instances in at least one language, the assignment is unambiguous. Upper and lower case and extra spaces do not matter. With the supplied scheme this is the normal case.
- If you do not have the label, GT proposes the asset class with the most similar one. Similar spelling does not mean the same thing, however: without “Stocks Canada”, a Canadian share may end up under “Stocks Ireland”.
- If no label is similar enough, GT takes another asset class with the same asset class and financial instrument. The country or region is then correct only by chance.

If one of the two instances groups by sector, a correct assignment is impossible. No country can be derived from “Stocks Healthcare”, and no sector from “Stocks USA”. This does not affect only you: anyone who takes over securities from your instance receives your labels as well.

{{% callout style="warning" title="Check the asset class after taking over a security" %}}
The [GTNet security import]({{% relref "/basedata/gtnetsecurityimport" %}}) reports the import gap **Asset Class** as soon as you do not have the counterpart's label. This also applies if GT found and assigned a similar one. The gap shows the details of the counterpart, so that you can compare them with the assigned asset class. If you take over a single security with **GTNet Lookup**, there is no such notice. There, always check the asset class before saving. If the correct one is missing, create it first and then assign it to the security. This still works when transactions already exist, as long as the asset class and the financial instrument stay the same.
{{% /callout %}}

##### Analysis by sector
Keep the geographic grouping even if you want to analyse your portfolio by sector. The [sector allocation]({{% relref "/reportportfolio/sectorallocation" %}}) does that. It does not use the sub-asset class, and it can split a fund across several sectors. The sub-asset class cannot do this, because each instrument belongs to exactly one asset class. An ETF on the S&P 500, for example, holds companies from all eleven economic sectors but would appear as a whole under a single label.

You do not need the sub-asset class for sectors in GTNet either. Sectors of shares and the composition of funds are a [separate kind of data]({{% relref "/admindata/gtnet#sector-and-look-through-data" %}}) there, which does not depend on the asset classes of the instances involved. An administrator first has to open it and agree it with a counterpart.

Switching to sectors later would also be a great deal of work. Renaming is not enough, because “Stocks USA” contains companies from different sectors. You would have to create new asset classes for the sectors, reassign each affected instrument individually and then delete the previous asset classes. All users of your installation share the same asset classes and would be affected by the change as well.

#### Financial instrument
As shown above, the selection of the financial instrument depends on the selection of the asset class.
+ **CFD** and **Forex**: Such an instrument is traded with **margin**. A position is opened or closed and the **profit/loss** becomes relevant to the account when it is closed. Further information on this topic in [Securities transactions](../../transaction/security)
+ **Issuer risk Product ETC/ETN etc.:** If no other **financial instrument** can be assigned to the **instrument**, this one is used. These instruments include **ETCs**, **ETNs** and **structured products (certificates)**, etc. The issuer risk is their common feature.
