---
title: "Company keys"
date: 2026-12-19T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
Open **Administrative data** → **Admin only** → **Look-through** → **Company keys** to find shares and bond issuers even when there is no [sector conflict]({{% relref "/admindata/adminonly/lookthrough/sectorconflict" %}}).

## Find a company
Enter at least two characters and choose **Search**. Use the start of an ISIN, issuer key or company key, or part of a name. GT shows up to 50 matches for shares and up to 50 for bond issuers. Each match also brings up the other entries with the same company key.

## Group or separate entries
A company can have several share classes, such as Alphabet with its A and C shares. The company key groups them, so that the [look-through]({{% relref "/reportportfolio/lookthrough" %}}) shows the company in a single row. For ISINs from the USA and Canada, GT proposes the issuer part of the ISIN, characters 3 to 8, as the key. **Origin of the company key** then shows CUSIP issuer. A key does not change any sector weights.

Select a share or bond issuer and choose **Set company key**. Enter the same key for all entries of the same company. It consists of at most 20 letters, digits, dots, underscores or hyphens, and GT stores it in capitals. If the proposal groups entries from different companies, take one out with **Separate from the company**. Both decisions require a reason, and the origin then reads Manual or Manually separated. An automatic change of the proposal does not overwrite them. **Withdraw manual company key** restores GT's proposal.
