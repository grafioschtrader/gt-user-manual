---
title: "dashboard-messages"
date: 2026-11-30T12:00:00+01:00
headless: true
---
## Unread messages
The card shows unread messages from your inbox. Opening the dashboard does not mark a message as read. The stored setting **Maximum rows** limits the table, defaulting to five rows and allowing 1 to 20. The heading names the total number of unread messages, even when the table is shorter.

The table contains **Nickname**, **Subject** and **Creation time**. If there are no entries, **No pending items.** is shown. **Open full view** leads to the [messaging system]({{% relref "/admindata" %}}), where you read, reply and set the read state.

## Open data-change requests
The card shows open [data change requests]({{% relref "/basedata" %}}). It has two lists, **For you** and **Submitted by you**. A request can appear in both lists, for example when you own the affected entity and submitted the request. **Maximum rows** applies to each list separately, also from 1 to 20, defaulting to five.

The tables contain **information object**, **Remark data change** and **Creation time**. **Open full view** leads to the tab **Data change requests for you** or **Your data change requests**.

Which requests appear under **For you** follows the same rights as the full view. Users in the roles **Users with limits** and **User without limits** see the open requests for entities they own. Users in the roles **Privileged user** and **Administrator** see every open data-change request of the installation, because they may edit shared data regardless of ownership.
