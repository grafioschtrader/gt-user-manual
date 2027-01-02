---
title: "GTNet"
date: 2027-01-01T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---
{{% callout style="warning" icon="fa fa-wrench" title="Work in Progress - Target version V0.42.0" %}}
The implementation of GTNet is not yet complete. This documentation describes the planned and partially implemented functionality.
{{% /callout %}}
GTNet (Grafioschtrader Network) is a decentralized peer-to-peer system that enables multiple Grafioschtrader instances to exchange financial data. Each installation can simultaneously act as a data provider and data consumer in the network. This page gives an overview of how the network is put together, of the places in the program where it takes effect, and of its limits. The actual setup is described in [Getting Started with GTNet](gettingstarted/), day-to-day operation in [Monitoring GTNet](monitoring/).

### Why GTNet?
A portfolio can only be judged as well as the prices used to value it. These prices have to come from somewhere, and GT retrieves them from data providers through connectors. But providers change their interfaces, restrict access or discontinue their service, and hardly any of them covers every security. Anyone who runs portfolio software normally has to close such gaps alone, although somebody else may have stored the missing price long ago.

This is where GTNet comes in: what one instance already knows, another does not have to search for again. Whether you use it is up to you. You can run GT as a standalone instance, in which case all data comes from your own sources. Or you can connect your instance with others, the counterparts, and help each other out. You keep your connectors either way, because GTNet supplements them and does not replace them.

![Two closed networks of two GT instances each, joined by a new GTNet link between B and D, next to the data that can be shared, and below them two standalone instances without GTNet](gtnet_linked_networks_en.svg)

The diagram shows both ways of running GT. Instances E and F work on their own. A and B form one closed network, C and D a second one. Closed means here that only instances admitted by the respective administrator take part. Size does not matter: instance B has only one user and is a full counterpart all the same.

Such a network grows link by link. Once B and D have agreed, they exchange their data directly. A and C do not gain a new counterpart through this, because every connection applies only between the two instances that agreed on it. Prices can still travel further if an instance in between keeps a shared price data pool and passes on from it what it has received itself. Choose your counterparts with care for this reason. The section [Limits](#limits-the-exchanged-data-is-not-verified) explains why.

The right-hand side of the diagram lists what can be exchanged. Holdings, transactions and tenants are not part of it. A counterpart does learn, however, which securities your instance asks it about.

### Overview
GTNet connects different Grafioschtrader instances with each other and enables the mutual exchange of price data. Each instance can decide for itself whether it provides data, receives data, or does both simultaneously. There is no central authority administering the network: an instance knows only those counterparts its administrator has entered or admitted.

The exchange is automated via machine-to-machine communication (M2M). Once two instances have agreed, it runs without any further action by a user; all that is visible in the program is the result, namely additional prices and prefilled security master data.

{{< mermaid >}}
graph LR;
    ME["Own instance"]
    P1["Counterpart, mode Open"]
    P2["Counterpart, mode Push Open"]
    POOL[("Shared price data pool")]
    ME <-->|Intraday prices| P1
    ME <-->|Historical prices| P2
    ME -->|Request for security metadata| P1
    P2 --- POOL
{{< /mermaid >}}

The settings for GTNet carry two prefixes which mirror this structure. Settings starting with **g.gnet** concern the network itself, that is connections, messages and logging. Settings starting with **gt.gtnet** concern what is traded over that network, that is the price data of Grafioschtrader. All of them are described under [Global Settings GTNet](globalsettings/).

### The Two Roles of an Instance
Supplier and consumer are not properties of an installation but of a single exchange. The same instance can supply prices to one counterpart and obtain them from another, and it can supply one kind of data to a counterpart while obtaining another kind from that same counterpart. Both directions may be active at the same time.

Which role applies to an individual instrument is decided by its four exchange options: "Receive intraday price" and "Receive historical price data" make the instance a consumer, "Send intraday prices" and "Send historical price data" make it a supplier. These options are maintained under [Exchange price data](exchange/).

### Types of Data Exchange
GTNet supports six types of data for exchange:
- **Intraday Prices**: Current day prices for securities and currency pairs with OHLCV data (Open, High, Low, Close, Volume).
- **Historical Prices**: Daily closing prices for the past.
- **Security Metadata**: Master data of securities such as ISIN, name, asset class, exchange information and connector settings. This enables the import of security configurations from other GTNet instances. It also includes the [security actions]({{% relref "/basedata/securityaction" %}}) an instance has recorded for a security, that is ISIN changes, spin-offs and mergers, and the splits of the security.
- **Sector and look-through data**: Sector, country and name of shares, and the composition of funds. GT uses them to close gaps in the [sector allocation]({{% relref "/reportportfolio/sectorallocation" %}}) and the [look-through]({{% relref "/reportportfolio/lookthrough" %}}) when its own sources cannot classify a share or do not supply the holdings of a fund.
- **Dividends**: The past dividends of public securities. GT uses them to fill the dividend history of a security for which no working dividend connector is set up.
- **Generic connectors**: The definition of selected [generic connectors]({{% relref "/basedata/genericconnector/gtnet" %}}), that is how prices are retrieved from a provider. When one instance has corrected a connector after a change at the provider, the others take over the correction.

The two price types are agreed as a running exchange and are then retrieved again and again. Security metadata, in contrast, needs no standing agreement. GT queries it when somebody wants to create a security or expands the corrections for an [instrument defect]({{% relref "/watchlistinstrument/instrumentdefects" %}}) or searches [corrections for many defects]({{% relref "/watchlistinstrument/instrumentdefects#correcting-many-defects-at-once" %}}), and once a week for [missing security actions]({{% relref "/basedata/securityaction/hints" %}}).

{{% callout style="info" title="Passing on security actions" %}}
If your instance accepts requests for security metadata, it also passes the security actions recorded on it to every connected counterpart that asks. There is no separate setting for this. Actions that involve a private security, as well as comments and the German tax treatment of a merger, stay on your instance. For a spin-off, the German tax treatment of each target travels along as a proposal. What the counterparts in turn learn from the queries of your instance is described under [Open hints]({{% relref "/basedata/securityaction/hints" %}}#what-other-gtnet-instances-learn).
{{% /callout %}}

{{% callout style="info" title="Passing on the state of a security" %}}
When a counterpart searches corrections for its instrument defects, your instance tells it, under the same setting, how you keep the security: stock exchange, connectors with their URL extension, distribution frequency, **Active until date**, the day of the last delivered price and a mark as an [Instrument without price data]({{% relref "/basedata/bankruptsecurity" %}}). The note of that mark, API keys, holdings and tenants do not leave your instance. In turn, every counterpart that is asked learns which public securities are defective on your instance.
{{% /callout %}}

#### Sector and look-through data
This kind of data is closed at first, also after an existing installation has been updated. An administrator opens it in the own entry and then agrees it with each counterpart through a data request. An agreement for prices is not enough. To receive data, also add `gtnet` to the [data sources]({{% relref "/admindata/adminonly/lookthrough" %}}#sector-data-over-gtnet). There you also decide which data your instance passes on.

GT asks the counterparts only about **shares** for which none of its own sources knows a sector. They learn the ISIN or, if there is none, the exchange and ticker. They learn neither who holds the share nor how many units. GT does not ask about a share that occurs only in a private security or a private fund, and your instance answers a query about it as if the share were unknown. GT does not pass on anything it received from a counterpart.

For **funds**, GT proceeds in three steps:
1. **Inventory**: At the start of each run GT names the ISINs of all public funds that are due to all counterparts and asks which of them they have a composition for. The counterparts thereby learn which public funds are used in your installation, even if one of your own sources supplies them afterwards. They do not learn who holds the funds.
2. **Composition**: GT requests it only if none of your own sources supplies usable individual holdings.
3. **Publication**: GT checks the answer and assigns your own sectors to the shares it contains. If an answer is contradictory, GT tries the next counterpart.

GT does not name private funds, and commodity funds are not exchanged.

Priority 0, a revoke or the deletion of the counterpart ends the queries. Data already received stays until one of your own sources, another counterpart or an administrator replaces it.

#### Dividends
This kind of data is closed at first as well. An administrator opens it in the own entry and then agrees it with each counterpart through a data request. Opening it passes on to the counterparts with an agreement **all** dividends your instance has obtained itself, including those of a dividend calendar. GT does not store which provider a dividend comes from and therefore cannot exclude any of them. Check beforehand whether the terms of use of your data sources allow you to pass them on. GT never passes on dividends entered by hand, dividends of another counterpart or private securities.

Your own connector takes precedence. GT asks the counterparts only about a security that provides for distributions and has no dividend connector, or whose connector has used up the permitted failed attempts. This happens once a week, and additionally when such a security is created or its dividend connector is removed. Every counterpart with an agreement thereby learns which public securities these are, but neither holdings nor tenants. See [task 64]({{% relref "/admindata/taskdatachangemonitor/taskdescription/splitdividend#JOB64" %}}).

GT asks all counterparts and uses the dividends of a single one per security, namely the one with the longest history that is still up to date. The following applies:
- Dividends your instance has obtained itself, or that a user has entered, stay unchanged. Only what is missing is added.
- When a connector delivers dividends again later, they replace those of the counterpart in the period delivered. Older dividends of the counterpart stay if the history of the connector is shorter.
- When the splits of a security change, GT recalculates the split-adjusted amounts.

The dividends of a counterpart enter the dividend yield, the total return and the simulations like all others. They do not create transactions. In the [dividend table]({{% relref "/watchlistinstrument/watchlist/dividendsplit" %}}) you recognise them by their symbol.

{{% callout style="info" title="When no dividends are taken over" %}}
Both instances must keep the security with the same ISIN and currency, and the dividend connector of the counterpart must work. Announced dividends with a future ex-date are not exchanged. GT rejects a history when the splits of the two instances lead to different amounts, or when the amounts contradict your own dividends. GT cannot detect a split that is recorded on one side only and lies before all dividends delivered. A connector that answers without an error but delivers no dividends counts as working. Remove it from the security so that GT asks the counterparts.
{{% /callout %}}

#### Generic connectors
This kind of data is closed at first as well. An administrator opens it in the own entry and then agrees it with each counterpart through a data request. Unlike with dividends, opening it does not pass anything on yet: every connector is offered individually, after the administrator has seen what is sent. API keys, names and descriptions are never included. GT asks only when an administrator opens the offers, and takes nothing over without their confirmation. Both are described under [Exchange over GTNet]({{% relref "/basedata/genericconnector/gtnet" %}}).

### How an Instance Takes Part in the Network
For each kind of data an instance decides separately to what extent it serves others. The chosen mode is communicated to the counterparts so they know whether a request is worth making at all.

| Mode | Meaning |
|------|---------|
| Closed | Nothing is supplied for this kind of data. Requests are refused. |
| Open | Requests are answered as far as the instance's own instruments can provide the data asked for. |
| Push Open | Requests are answered, and in addition prices a counterpart sends of its own accord are accepted. These end up in a shared price data pool. |

An instance in "Push Open" mode can therefore also supply prices for instruments it does not hold itself: it passes on what its pool contains. It is the preferred counterpart because it holds more and fresher data. This mode is not available for security metadata, because master data is not pushed but queried case by case. How the modes differ in operation, in particular the order in which suppliers are asked, is described under [Setup GTNet](setup/).

### Where GTNet Takes Effect in Grafioschtrader
GTNet is not a feature you call up but an additional data source that steps in at several places in the program.

{{< mermaid >}}
graph TD;
    W["Update watchlist"] --> LP["Intraday prices from the network"]
    H["Load historical price data"] --> HP["Closing prices and filling of gaps"]
    K["Connector stops delivering"] --> FB["GTNet as substitute source"]
    I["Create a single instrument"] --> MD["Security metadata and connector settings"]
    B["Create securities in bulk"] --> MD
    T["Transaction import with unknown security"] --> MD
    D["Correct an instrument defect"] --> MD
    D --> SA["Security actions of other instances"]
    O["Open hints"] --> SA
{{< /mermaid >}}

#### User-Triggered Usage
- **Watchlist Update**: When updating a watchlist, instruments configured for GTNet exchange can receive intraday prices from connected counterparts. See [Last Price Exchange](exchange/lastprice/) for details.
- **Historical Data Loading**: When loading historical price data, GTNet can fill gaps from other instances. See [Historical Price Exchange](exchange/historicalprice/) for details.
- **Failed connector**: Once an instrument's retry counter reaches the connector limit, GTNet steps in as a substitute source without the failure being hidden as a result. See [Retry Counter and GTNet Fallback](quoteretry/).
- **Security Creation**: When creating a new security, the [GTNet Security Search](../../watchlistinstrument/instrument/securityderived/#gtnet-security-search) allows importing security metadata and connector settings from other GTNet instances.
- **Creating securities in bulk**: The [GTNet Security Import](../../basedata/gtnetsecurityimport/) creates the master data for a whole list of securities in one pass and records what could not be matched in the process.
- **Transaction import**: If an import contains a security that does not exist here yet, it can be created from the network via [Security import for transactions](../../tenantportfolio/securityaccounts/transactionimport/securityimportfortransaction/) instead of being entered by hand.
- **Instrument defects**: When somebody expands the defect of a public security, GT suggests connectors, a product hyperlink and security actions that other instances use or have recorded for this security. The search for corrections of many defects also proposes the stock exchange, the distribution frequency and the mark without price data. See [Correction suggestions from GTNet]({{% relref "/watchlistinstrument/instrumentdefects" %}}#correction-suggestions-from-gtnet).
- **Open hints**: If a security action is missing for a security, an administrator can ask the counterparts for it immediately. See [Open hints]({{% relref "/basedata/securityaction/hints" %}}).

#### System-Triggered Usage
{{< mermaid >}}
graph LR;
    A[Application Start] -->|Broadcast| B[Server Online Message]
    C[Application Shutdown] -->|Broadcast| D[Server Offline Message]
    E[Settings Changed] -->|Broadcast| F[Settings Updated Message]
{{< /mermaid >}}

- **Application Startup**: When the GT server starts with GTNet enabled, an "online" status is automatically broadcast to all connected counterparts
- **Application Shutdown**: During graceful shutdown, an "offline" status is broadcast to inform the counterparts
- **Settings Changes**: Configuration changes are automatically synchronized to connected instances
- **Missing security actions**: Once a week GT asks the counterparts for security actions that are still missing here and presents them to the administrator as open hints. See [task 59]({{% relref "/admindata/taskdatachangemonitor/taskdescription/gtnet#JOB59" %}})
- **Missing sectors**: When loading the sector data, GT asks the counterparts about shares without a sector. See [task 58]({{% relref "/admindata/taskdatachangemonitor/taskdescription/pricedata#JOB58" %}})
- **Missing dividends**: Once a week GT asks the counterparts for the dividends of the securities without a working dividend connector. See [task 64]({{% relref "/admindata/taskdatachangemonitor/taskdescription/splitdividend#JOB64" %}})

### Connection Setup and Authentication
The connection between two GTNet instances is established via a handshake procedure. During the first contact, authentication tokens are exchanged, which are used for further secure communication. Each instance can decide whether it automatically accepts unknown servers or only allows predefined servers.

The tokens can be renewed later. Because the two sides do not adopt the new token at the same moment, the token being replaced stays valid for a limited time. If the answer to a renewal is lost on the way, the connection therefore does not break; the next attempt puts it right again on its own. If the counterpart rejects a renewal, the previous token applies again on both sides.

### Approving the Data Exchange
A completed handshake only means that two instances know each other and are allowed to talk. It does not yet entitle either of them to price, sector or dividend data or to connectors. For intraday prices, historical prices, sector and look-through data, dividends and generic connectors a data request must also have been made for that kind of data and approved by the other side. Without that approval the instance being asked refuses the request, even when it offers the kind of data in principle.

Security metadata is exempt from this. It is queried individually when needed rather than agreed as an ongoing exchange; here your own setting of whether such requests are accepted is enough. A revoke therefore does not end such queries. To end them, close the kind of data in your own entry, or set the **Priority** of the counterpart for this kind of data to 0 so that your instance no longer asks it.

If a data request is refused, or an existing approval is withdrawn, the exchange ends in the same state on both sides. A revoke names the kinds of data whose exchange ends and takes effect immediately. Both instances then show the kind of data as no longer agreed, and taking it up again requires a new data request.

{{% callout style="note" title="Existing connections" %}}
Peers with which price data has already been exchanged keep their approval automatically when the version changes. Only those who so far had merely a handshake but never an exchange have to make a data request.
{{% /callout %}}

### Messages and Status Notifications
GTNet uses a message-based communication protocol for various purposes:
- **Handshake Messages**: For establishing and confirming connections between instances.
- **Status Messages**: For communicating changes such as online/offline status, maintenance mode, or capacity utilization. When a peer signs off while shutting down, it is recorded as offline straight away; previously it stayed entered as online until the next send failed.
- **Data Requests**: For requesting and approving the exchange of specific data types.

### Who May Do What
GTNet concerns the whole instance rather than an individual tenant. Only a user with administrator rights may therefore change anything about it: creating, editing or deleting peers, sending and answering messages, deleting messages, and maintaining the rules for automatic answers. Every other logged-in user may read the GTNet views, that is the list of peers with their messages, the announced maintenance windows and the exchange log.

What a user is not allowed to do is not offered to them either: the corresponding menu entries and dialogs do not appear at all rather than being refused on save. The exchange options of an individual instrument under [Exchange price data](exchange/) are the one exception. They belong to the instrument and follow its ordinary editing rights: an administrator and a «Privileged user» may change every instrument, every other user only the instruments they created themselves.

Two areas stay reserved for administrators even for reading. The [Automatic Message](autoanswer/) reveals the terms on which this instance admits a peer, and the export of the GTNet data hands out the entire holdings at once. Admin messages marked «Admin only» likewise remain visible to administrators in every view, including where the messages of an individual peer are expanded.

A conversation marked «Admin only» stays that way for every message in it. A reply cannot widen it — neither one written
here nor one that arrives from the peer, which has no way of knowing how the thread it answers is classified. The
classification is decided by the message that started the conversation.

A message that is still waiting for an answer cannot be deleted, and neither can the peer it belongs to, until the
answer has arrived or the request has been rejected. This holds for every kind of request, including the ones the
instances exchange among themselves such as the token refresh and the synchronisation of the exchange settings.

This lock only protects peers whose connection still exists. Once the connection has been reset with **"Allow new
handshake"**, no answer can arrive any more. Such a peer can therefore be deleted, and its open requests are removed
with it. To remove a peer that no longer answers, first allow a new handshake and then delete the entry.

### Query Limits and Load Management
To protect servers from overload, GTNet knows two limits. The **Daily query limit** determines how many requests a single peer may make per UTC day; it works in both directions, because your own instance stops asking of its own accord once the allowance a peer has published is used up. The **Query limit** restricts, per exchange kind, how many instruments a single request may cover. Both are described under [Query Limits](requestlimits/). Additionally, an instance can be marked as "busy", whereby only status messages are communicated.

### Limits: the exchanged data is not verified
{{% callout style="warning" title="Received prices are not verified" %}}
GTNet checks **who** is talking to this instance, but not **whether what is delivered is correct**. Exchange data only with counterparts you trust.
{{% /callout %}}
All of GTNet's protective measures are directed against the wrong sender and against overload: handshake and tokens make sure that only admitted instances are listened to at all, the admission rules decide who is taken in, and the query limits prevent a counterpart from swamping your instance with requests. None of these measures says anything about whether a delivered price is correct.

A received price is neither compared against your own connectors nor checked for plausibility. Nor does it carry a signature or a checksum by which it could later be established whether it was altered on the way.

A stored price also does not record which instance it came from. If it is passed on through a second instance, the original source can no longer be made out. Neither is there a network-wide reputation from which the reliability of a foreign instance could be read; every instance judges its counterparts only from its own experience.

The success rate in the [Exchange Log](exchangelog/) merely measures whether anything was delivered, not whether it was delivered correctly. The same applies to the order in which suppliers are asked: it favours the counterpart that has answered reliably so far, not the one with the better prices.

The instance able to check the least is, of all things, the one that passes on the most. An instance that mainly maintains the shared price data pool holds no security of its own for those prices, and therefore no connector setting to compare them against. Such an instance passes on prices it cannot verify itself.

Three recommendations follow from this. Take in only counterparts whose operator you can judge. Keep a working connector as the primary source for every instrument; GTNet is meant as a supplement, not as a replacement. And check conspicuous prices yourself, for example in the price data view of an instrument, where individual values can also be corrected.

An automatic verification of the exchanged data is planned but not yet implemented.

## Setup Pages
The detailed setup is done via the following subpages:
