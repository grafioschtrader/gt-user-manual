---
title: "Sector conflicts"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 10
aliases: ["/admindata/sectorconflict/"]
archetype: "default"
---
Open **Administrative data** → **Admin only** → **Look-through** → **Sector conflicts** to review shares with conflicting provider classifications or blocked assignments. A single share may occur in several funds and as a direct investment. A correction applies to all those holdings.

## Decide on a sector
Compare the ISIN and listing. **Observations** shows the source, dataset and original provider label. Providers may classify the same company differently. If a provider term is consistently misinterpreted, check [sector key mapping]({{% relref "/admindata/adminonly/lookthrough" %}}) first.

For automatic selection, FinanceDatabase and the Eulerpool equity profile take precedence over information in holdings files. GT then considers Yahoo. Only enabled sources are available. A manual decision takes precedence over every source.

Select a share and choose **Set sector**. Confirm the proposed sector or select another and give a reason. To resume automatic selection, clear the sector field and explain the change. GT recalculates affected profiles.

## Blocked assignments
**Blocked listings** shows the exchange and ticker when identifiers cannot be reconciled. **Merge blocked** indicates a conflict between two equity identities. Check the full identifiers, including the share class. The same ticker on two exchanges does not establish a match. Setting a sector alone cannot unblock a listing.

Both shares of a blocked merge appear in the list. **Merge partners** names the other one. Usually a manual decision on one share contradicts one on the other. Withdraw the wrong manual sector or [company key]({{% relref "/admindata/adminonly/lookthrough/sectorcompany" %}}) and choose **Retry merge** on either share. GT then recalculates the funds, listings and proxies that hold the share. If the sources no longer link the two shares, GT lifts the block.

Names and sector choices from private holdings files stay with the corresponding fund. They create no public observations.

## Company keys
Here you can edit company keys only for shares with a conflict. Open the [Company keys]({{% relref "/admindata/adminonly/lookthrough/sectorcompany" %}}) tab to find other shares and bond issuers and group them under the same company.
