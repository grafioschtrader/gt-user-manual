---
title: "Dashboard"
date: 2026-10-12T15:00:00+02:00
draft: false
weight: 5
aliases: ["/intro/dashboard/"]
archetype: "default"
---
After sign-in, GT opens the main view on the **Dashboard**. It is the first root node of the **navigation tree**, on the same level as the portfolios. The question mark in the menu bar opens this page; the two following pages describe the individual widgets.

The dashboard is a personal overview: which messages and requests need attention, and how the instruments you hold and the client have moved over the last trading days. Each card summarises; where the full workflow is needed, **Open full view** leads to the existing screen. The arrangement of the cards belongs to the user, not to the client, and is included when you [export your personal data]({{% relref "/intro/settings" %}}).

{{% callout info %}}
An administrator can turn the dashboard off for the whole installation with `g.use.dashboard=false` in `application.properties`. The root node then disappears from the navigation tree, and after sign-in the previous main view is shown again.
{{% /callout %}}

{{< include "/fragments/dashboard-frame" >}}

## Which widgets you see
Which cards the catalogue offers depends on the [user role]({{% relref "/intro/userrights" %}}) and on whether a client already exists. Messages and data-change requests are available to every signed-in user. The investment cards appear only after a client has been set up. Additional cards for the **Administrator** role are described under [Widgets for administrators]({{% relref "/dashboard/adminwidgets" %}}).
