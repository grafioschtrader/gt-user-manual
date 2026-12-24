---
title: "Dashboard"
date: 2026-12-14T18:00:00+01:00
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

{{% callout note %}}
If the dashboard suddenly takes several seconds after sign-in, the historical prices of a held instrument were usually reloaded shortly before, for example after a change of the data provider. Such a reload writes the whole price series anew, even if no price has changed. GT then reads the stored daily values only up to the oldest rewritten price and calculates all later days on request, which for a long price series can span many years. This lasts until background task [55]({{% relref "/admindata/taskdatachangemonitor/taskdescription" %}}#JOB55) has run again. It is scheduled at 07:00 and 22:00 UTC; an administrator can start it at once in the **Batch processing monitor**. The background is described in [Architecture of GT - Holding table]({{% relref "/reportportfolio/periodperformance/holdingtable" %}}).
{{% /callout %}}

## Which widgets you see
Which cards the catalogue offers depends on the [user role]({{% relref "/intro/userrights" %}}) and on whether a client already exists. Messages and data-change requests are available to every signed-in user. The investment cards appear only after a client has been set up. Additional cards for the **Administrator** role are described under [Widgets for administrators]({{% relref "/dashboard/adminwidgets" %}}).
