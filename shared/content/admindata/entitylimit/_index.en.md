---
title: "Limit information class"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 45
archetype: "default"
---
In many places {{< app short >}} restricts how much data may be created. These restrictions are called **limits**. A single limit always refers to an [information class]({{% relref "/glossar" %}}) {{% product gt %}}— for example to security, watchlist, account or transaction —{{% /product %}} which is why the view for maintaining them is called **Limit information class**. Under **Administrative data**, open **Admin only** and select the **Limit information class** tab.

A limit answers one of two questions: how many entries of an information class may exist in total, or how many operations a user may perform on it on a single day. The purpose of these restrictions is protection against a flood of data, in particular through access that bypasses the user interface and addresses the programming interface directly.

{{% callout note %}}
These values used to be maintained as individual properties in the [global settings]({{% relref "/admindata/globalsettings" %}}). They are no longer contained there but are managed entirely in the view described here. Existing installations kept the values they had configured.
{{% /callout %}}

## The three limit types
Every limit belongs to exactly one **limit type**, and that type determines what is counted at all.

| Limit type | Meaning |
|---|---|
| **Total number** | The maximum number of entries that may exist permanently. The current stock is always counted, so deleting entries frees up space again. |
| **Changes per day** | The maximum number of create, change and delete operations a user may perform on this information class on one calendar day. |
| **Retrievals per day** | The maximum number of retrievals per calendar day. {{% product gt %}}This limit type is currently used exclusively for retrieving historical price data, see {{% optref "/watchlistinstrument/externaldata/historyquote/pricedata" "Price data" %}}.{{% /product %}} |

A limit of the type **Total number** additionally states from whose perspective the counting happens. The column **Counted by** offers three possibilities for this: **Client** counts only the entries of the respective client, **Creator** counts the entries a particular user has created, and **System-wide** counts all entries regardless of their origin. If the limit applies to the constituents of a superordinate entry {{% product gt %}}— for instance to the instruments of a watchlist —{{% /product %}} then the column **Element** names that constituent, and the column **Counting scope** determines whether counting happens **Per single** superordinate element or **Over all** of them. The two daily limit types have neither a counting scope nor a statement about counting and leave those columns empty.

## Scope of a limit
Several rows may exist for the same limit, differing in their scope. A row without a **Role** and without a **User** is the **default value** and applies to everyone. A row with a role applies to all users of that role, a row with a user only to that single user.

{{< app short >}} determines which value actually applies to a particular user in a fixed order:

```mermaid
graph TD
    A[Limit for a user is required] --> B{Row for this user?}
    B -- yes --> B1[This value applies]
    B -- no --> C{Row for the user's most privileged role?}
    C -- yes --> C1[This value applies]
    C -- no --> D{Row with the default value?}
    D -- yes --> D1[This value applies]
    D -- no --> E[No restriction]
```

Two peculiarities of this order are important. Firstly, only the **most privileged role** of the user is taken into account; the ranking is administrator, privileged user, user without limits, user with limits. A row for a lower role that the same user also holds is not consulted. Secondly, a missing row does not mean a block but **no restriction** — an information class for which no row exists at all is unrestricted.

If the column **Valid until** is set and that date lies in the past, the row is skipped and the search continues with the next step. Expired rows are not removed automatically; they remain visible in the table and can be deleted by the administrator.

## Properties and table columns
- **Entity**: The information class the limit applies to{{% product gt %}}, for example security, watchlist or transaction{{% /product %}}.
- **Data**: A symbol indicating whether the information class holds **private data** of a single client or **shared data** available to all clients. The corresponding text appears as a tooltip when you rest the mouse pointer on the symbol.
- **Limit type**: Total number, Changes per day or Retrievals per day.
- **Element**: The counted constituent of a limit on a superordinate entry{{% product gt %}}, for example instrument, split or historical period{{% /product %}}. Otherwise empty.
- **Counting scope**: Over all or Per single. Only filled for a limit with an element.
- **Counted by**: Client, Creator or System-wide. Only filled for the limit type Total number.
- **Role**: The user role this row applies to. Remains empty for the default value and for a user-related row.
- **User**: The identifier of the user this row applies to. Remains empty for the default value and for a role-related row.
- **Limit**: The value that must not be exceeded.
- **Valid until**: The date up to which this row is applied. If the field is left empty, the row applies indefinitely.

The table combines all limit types and therefore becomes long. For that reason the **filter row** is shown from the outset and allows the table to be narrowed down by entity, limit type, counting scope, counted by or role. The context menu entry **Turn on/off filter row** hides the filter row again, whereby the entered filters are reset.

## Creating, editing and deleting a limit
- **Create Limit information class** via the context menu.
- **Edit Limit information class** via the context menu with a row selected.
- **Delete Limit information class** via the context menu with a row selected.

In the dialog the limit is determined through a single selection field. The offered entries name the information class and — where present — the element, followed by limit type, counting scope and the statement about counting in brackets. This selection is necessary because individual information classes carry several limits{{% product gt %}}: the instruments of a watchlist are restricted once **Per single** and once **Over all**, and both limits concern the same information class{{% /product %}}.

The fields **Limit type** and **Scope** result from the selection made. They are merely displayed and cannot be edited. When a new limit is created, the intended default value is also proposed in the field **Limit**. Editable are:

- **Role**: The user role the limit shall apply to. If the field is left empty and the dialog was not opened from the user administration, the default value for everyone is created. A limit applies either to a role or to a single user, never to both at once.
- **Limit**: The maximum value. Values from 1 to 1'000'000 are permitted; for individual limits a narrower restriction applies in addition{{% product gt %}}, for example 2 to 24 for the instruments per correlation set{{% /product %}}. These narrower rules follow the same syntax as the [input rules of the global settings]({{% relref "/admindata/globalsettings" %}}).
- **Valid until**: The date up to which the limit is applied. If the field is left empty, the limit is indefinite.

Once chosen, the limit can no longer be changed afterwards because it identifies the row; the selection field is therefore locked when editing. Likewise only a single row is kept per limit and scope, which is why the selection no longer offers entries that have already been assigned.

{{% callout warning %}}
The **default value** of a permanently intended limit of the type Total number cannot be deleted, only changed. Without it the limit in question would be unrestricted, and precisely that shall not happen unintentionally. For these rows deletion is not offered in the context menu. Rows for a role or a user, as well as all rows of the two daily types, can be deleted without restriction.
{{% /callout %}}

{{% product gt %}}
## Which limits are predefined
The following values apply to a newly set up installation. If a value was ever changed in an existing installation, that changed value has been retained.

### Total number per client
Transaction 5000, cash account 30, portfolio 20, securities account 20, watchlist 30, correlation set 10, standing order 50, simulation environment 5, tax year correction 1000, invited read-only viewers 20 and language-model provider 4. For the import of transactions, import set 20 and import position 8000 apply; for the import via GTNet, GTNet instrument import set 200. For the role **User with limits** the GTNet instrument import set is lowered to 50.

The strategies are likewise limited per client: strategy hierarchy 20, strategy asset class 200, strategy security 2000 and strategy definition 4000. In addition there is the data {{< app short >}} itself writes when it evaluates the strategies: strategy position lifecycle 10000 and strategy event log 200000.

### Total number within a superordinate entry
Instruments per watchlist 200 and instruments over all watchlists of a client 2000, instruments per correlation set 20, splits per instrument 20 as well as historical periods per instrument 20. The last two are counted system-wide, because an instrument is shared data. Furthermore, import positions per import set 2000 apply, as well as GTNet instrument import positions per GTNet instrument import set 200 and over all GTNet instrument import sets of a client 1000; for the role **User with limits** these are 50 and 250 respectively.

### Total number per creator
These limits bound how many entries a single user can create over time. Such data was previously restricted per day only and could therefore grow without bound. The values are meant as a barrier against abuse and lie well above what normal use produces.

For shared data the following apply: security 2000, currency pair 500, asset class 200, stock exchange 100, instrument without price data 200, GTNet instrument import 20000, Generic Connector 20, Import template set 50, Import template 300, Trading calendar rules 200, Trading platform plan 100 and Risk-free rate mapping 50. The import via {{% optref "/basedata/gtnetsecurityimport" "GTNet" %}} is deliberately counted separately, so that the synchronisation with other {{< app short >}} instances does not consume the budget for manually recorded securities.

For data that belongs to the respective user alone the following apply: Custom field Instrument 50, General definition of additional field 50, Setting messages 50, Message/s 2000, Limit violations 100 and Passkey 10. For messages only the sent ones count; received messages do not use up the budget. The request to lift a lockout is exempt from **Limit violations**, so that a locked-out user can always reach the administrator.

In addition, a user may create at most 20 **Managed clients**. The clients the user manages are counted; when a managed client is deleted, a place becomes free again.

Historical price data and archived historical price data deliberately have no total number. Their volume follows from the limited number of instruments, and their growth is bounded by the changes per day.

{{% /product %}}
{{< product gt >}}
{{% callout info %}}
If a user is deleted and their shared data is transferred to another user, see [Change owner of entities]({{% relref "/admindata/user" %}}), those entries count towards the new owner from then on. This is intended: the limit restricts who is answerable for the entries, not who originally recorded them.
{{% /callout %}}
{{< /product >}}
{{% product gt %}}

### Changes per day
With a few exceptions, these limits are predefined exclusively for the role **User with limits**. Asset class 10, stock exchange 10, security 50, currency pair 15, history quote 15, archived historical price data 15, trading calendar years changed 60, import template 10, import template set 3, trading platform plan 3, trading calendar rules 4, custom field instrument 20, GTNet instrument import 60, Generic Connector 10, risk-free rate mapping 2, instrument without price data 3, import set 12, import position 5000, GTNet instrument import set 3, GTNet instrument import position 100, message/s 200, setting messages 12, general definition of additional field 20, limit violations 10, {{< app short >}} Net 5, GTNet configuration 3, GTNet entity configuration 10, {{< app short >}} Message 20 and automatic message 20.

**Trading calendar years changed** counts the years of a stock exchange whose trading calendar is changed or copied, not the individual trading days. **GTNet instrument import** is the only daily ceiling on the securities an import via GTNet creates; the **Security** limit is not charged for them.

For all roles apply **Manual alert actions** with 100 per day, **Language-model provider** with 20 changes per day, **Passkey** with 10 changes per day, **Language-model request** with 500 per day and **Web searches for security actions per day** with 60. For passkeys, adding and deleting count, but not signing in with a passkey. Manual alert actions count every immediate evaluation of the alerts and every repeated delivery of a notification that a user triggers by hand. Language-model request counts every round trip to a language model, including a key test, a failed attempt and a fallback, and thus protects the computing time of the instance. Users cap the cost of their own keys themselves with the daily query limit of each {{% optref "/intro/settings/ai/providerkeys" "language-model key" %}}. The installation pays for the web searches, which arise from the {{% optref "/basedata/securityaction/hints" "research of missing security actions" %}}.

### Retrievals per day
Historical price retrieval (instruments per day) 250, likewise for the role **User with limits**.

The selection in the dialog deliberately reaches further than this enumeration: for **Changes per day** practically all information classes are offered, including those without a predefined value. These are unrestricted until the administrator creates a row for them.

{{% /product %}}

## What happens when a limit is exceeded
When a limit of the type **Total number** is reached, no further entry can be created until existing entries are deleted or the administrator raises the value. {{% product gt %}}During a transaction import this is checked before the first write operation: if the import would exceed the client's limit, it is rejected as a whole and not a single transaction is taken over. The message names the limit, the existing stock and the number of transactions to be added.{{% /product %}}

When a limit of the type **Changes per day** is reached, the user receives a corresponding notice and can apply for an increase. The course of that application is described under [User settings]({{% relref "/admindata/user" %}}). Reaching this limit is ordinary usage and is not counted against the user as a violation.

The situation is different when the limit **Retrievals per day** is reached: here the user's counter **Violation of request limit** is increased in addition. If that counter exceeds the threshold stored in the global settings, the user is blocked and must be released again by the administrator.

{{% callout note %}}
Checking a limit and writing the new entry do not happen in one go. If several requests from the same user arrive simultaneously, a limit can therefore be exceeded by the number of simultaneous requests; the next request is then rejected. Limits are meant as protection against a flood of data and not as exact bookkeeping.
{{% /callout %}}
