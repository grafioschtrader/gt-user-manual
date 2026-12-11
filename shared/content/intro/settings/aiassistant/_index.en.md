---
title: "AI assistants (MCP)"
date: 2026-12-10T18:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
An AI assistant you already use can read your {{% product gt %}}portfolios{{% /product %}}{{% product gl %}}data{{% /product %}} in {{< app >}} and answer questions about them{{% product gt %}}, such as "How has my portfolio performed this year?" or "Which dividends did I receive in 2025?"{{% /product %}}. To do so, the assistant connects to the MCP server of your {{< app short >}} instance through the Model Context Protocol (MCP). You open the dialog for this in the **menu bar** through the menu item **Settings** with the entry **AI assistants (MCP)…**. The entry appears only when the administrator has opened the MCP server, and only after your next sign-in. If you have switched to a managed client, it is missing; return to your own tenant first with **Back to my**.
{{% callout warning %}}
The answers your assistant receives from {{< app >}} go to the provider of its language model. Only a local model with a local client keeps your data in the house. Revoking access stops future access but does not delete data that was already transmitted.
{{% /callout %}}
## What an assistant may do
With the scope **Read** access is read-only. With the scope **Write** an assistant can additionally use the writing tools of the application{{% product gt %}}, which in {{< app short >}} means creating and deleting alerts{{% /product %}}. An assistant can never record, change or delete transactions. It always reaches your own tenant with all of its data, never a tenant you manage for someone else. The figures come from the same calculations as the reports of the user interface{{% product gt %}}, so amounts in the main currency match those in {{< app short >}}{{% /product %}}.
The assistant decides by itself which query it needs for your question. {{% product gt %}}The following eleven queries are available to it:
- It can list the portfolios with their security accounts and cash accounts.
- It can query the values of all portfolios at a reference date, grouped by portfolio or by currency, as in the report {{% optref "/reportportfolio/portfolios" "Portfolios and Portfolio" %}}.
- It can read the positions at a reference date with units, price, value, gain/loss and currency gain.
- It can query the performance between two dates, as in the report {{% optref "/reportportfolio/periodperformance" "Period performance" %}}, including the time-weighted and money-weighted return and the comparison with the stored or another benchmark.
- It can read income and costs per calendar year, as in the report {{% optref "/reportportfolio/dividends" "Dividends and interest" %}}.
- It can read the transactions in one instrument up to a reference date.
- It can read the bookings of one cash account in one calendar year.
- It can search for securities and currency pairs that exist in {{< app short >}}.
- It can list the alerts it is able to create, including those you created in the user interface.
- It can search this user manual and the instructions for installation and operation for an answer.
- It can read a page it found in full.{{% /product %}}
To protect your data and the instance, the queries are limited. A user can make at most 10 queries per minute and 100 per hour, plus a daily limit that the administrator sets as **MCP tool calls** under [Limit information class]({{% relref "/admindata/entitylimit" %}}) (500 by default). Computationally intensive reports do not run simultaneously for the same user. When a limit is reached, the assistant receives a message telling it when it can try again.
{{% product gt %}}
## Questions about GT itself
You can also ask the assistant how something works in {{< app short >}}, such as "How do I record a spin-off?" or "What does the currency gain mean?". It looks for the answer in this user manual and in the instructions for installation and operation, and names the page it relies on. If it does not do so on its own, ask it to look it up in the help of {{< app short >}}. The manual always describes the newest version; if your instance runs an older one, a function described may still be missing.
## Alerts through an assistant
With the scope **Write** an assistant can create three kinds of alerts for you, each for one security. A **price alert** reports when the last price breaks through a lower bound downwards or an upper bound upwards, for example "Let me know when Nestlé falls below 80 francs". The bounds apply in the currency of the security; if you name a different currency, the assistant looks for the matching listing or asks. A **position alert** reports when your open position in a security is a certain percentage in profit or in loss, for example "Let me know when my position in Roche is 10 percent up". It measures the unrealized gain against the remaining cost basis across all portfolios, without dividends. A **price change alert** reports when the price rises or falls by a percentage against the close a number of calendar days ago, for example "Let me know when Novartis gains or loses 10 percent within one day". Percentages are whole numbers.
An alert created this way is an ordinary {{< app short >}} alert. You find it among the {{% optref "/algoalert/alert" "alerts" %}} and can change or delete it there. You are notified the same ways as for any other alert; when creating it, the assistant tells you whether a message will arrive. Unless you ask otherwise, an alert reports only once and then switches itself off. If you tell the assistant you want to be informed on every event, it reports at most once per day and direction. If you ask for an alert that already exists, the assistant does not create a second one but names the existing one; if it is switched off, it switches it back on only at your request. A different bound results in an additional alert. To change an alert, the assistant deletes it and creates it anew.
A price alert reports only the breaking of a bound. If the price is already beyond the bound when the alert is created, the first report comes only after it returns and breaks the bound again; the assistant points this out. Position and price change alerts, in contrast, check at every evaluation whether the condition is met. Alerts inside a hierarchy for rule-based trading and other kinds, such as the moving average or the RSI, can neither be seen nor created nor deleted by an assistant.
{{% /product %}}
## Two ways of connecting
How an assistant signs in depends on the assistant. Assistants whose connection you configure yourself, such as Claude Code, use a **personal access token**. Assistants you add as a connector on the web or in the desktop app, such as Claude, ChatGPT or Grok, use a **sign-in via OAuth**, where you allow the access in {{< app short >}}.
```mermaid
graph TD
    A[AI assistant] --> B{Can you configure<br>the connection yourself?}
    B -->|Yes, e.g. Claude Code| C[Create a personal access token<br>in the dialog]
    B -->|No, e.g. ChatGPT| D[Enter only the endpoint address,<br>allow access in {{< app short >}}]
    C --> E[MCP server reads your tenant]
    D --> E
```
## Personal access tokens
The dialog **AI assistants (MCP)** starts with the privacy notes and the endpoint. Below them follows the heading **Personal access tokens** with the table of your tokens. Above the table is the button **Create token**; the same command is in the context menu of the table. It opens the dialog of the same name. Enter a **Token name** by which you will recognize the token later, for example the name of the assistant or the device, and choose the validity in **Valid for days** between 1 and 365 days. Under **Scope** choose **Read** or **Write**. A token with **Write** lives at most 90 days; if you choose it, the dialog lowers a longer validity to 90 days. If your own tenant is read-only, no token with **Write** can be created. After saving, {{< app short >}} shows the token exactly once. Copy it immediately with **Copy**; this puts it on the clipboard and closes the dialog. It cannot be retrieved later, because {{< app short >}} stores only a check value derived from it. The new token appears in the table right after it was created.
**Endpoint** shows the address you enter in your assistant, and the **Configuration example** shows a ready-made configuration for Claude Code into which you insert your token for `<TOKEN>`. If a message appears instead saying that the administrator has not configured the public address yet, ask the administrator about it.
For each token the table shows the **Token start**, the **Scope**, when it was **Created**, when it **Expires** and when it was **Last used**. This lets you spot a token you no longer need. Select it in the table; the button **Revoke** then appears next to **Create token**, and it is also in the context menu. A token cannot be changed; for a different validity, revoke it and create a new one. You can own at most five tokens. Expired tokens count towards this until {{< app short >}} deletes them itself 30 days after they expired.
{{% callout warning %}}
Treat a token like a password. Never put it into a connector that is shared with an organization or a team: every member would read your data.
{{% /callout %}}
## Sign-in via OAuth, for example Claude, ChatGPT or Grok
For an assistant such as Claude, ChatGPT or Grok, you create a custom connector and enter only the endpoint shown in the dialog as the address of the connector, for example `https://gt.example.org/api/mcp`. Enter the address exactly like this, without a trailing slash. You need no client ID or secret; where the assistant asks, choose its published identity, for Claude "Use Claude's published identity". When connecting, the assistant sends you to the {{< app short >}} page **Allow access to {{< app >}}**. If you are not signed in, sign in first. The page names the application and the address by which it identifies itself, and describes the read access.{{% product gt %}} If the application also asks to write, the checkbox "Also allow creating and deleting price alerts" appears below. It is not preselected: leave it empty and the application gets read access only. If your tenant is read-only, the checkbox is missing and the page points out that only read access can be granted.{{% /product %}} With **Allow** you grant access, with **Deny** you refuse it. In both cases {{< app short >}} sends you back to the assistant.
```mermaid
sequenceDiagram
    participant You
    participant Assistant as Assistant (e.g. ChatGPT)
    participant {{< app short >}} as {{< app >}}
    You->>Assistant: Create a connector with the endpoint address
    Assistant->>{{< app short >}}: First request without authorization
    {{< app short >}}-->>Assistant: Where to sign in
    Assistant->>You: Redirect to {{< app short >}}
    You->>{{< app short >}}: Sign in and choose "Allow"
    {{< app short >}}-->>Assistant: Redirect back with a one-time code
    Assistant->>{{< app short >}}: Exchange the code for access
    Assistant->>{{< app short >}}: Queries, e.g. positions
```
Access granted this way lasts at most 90 days. After that you have to allow it again in the assistant. You see the authorized applications in the same dialog below the table of personal tokens, under the heading **Applications authorized by sign-in (OAuth)**. The table shows the **Application**, under **Identified by** the address by which it identifies itself, and under **Last refresh** the time it last extended its access. When you select an application, the button **Revoke** appears above the table; it ends the access of the application immediately. At most ten applications can be authorized at the same time; if you allow the same application again, the new authorization replaces the old one.
{{% callout note %}}
Such a connector accesses your {{< app short >}} instance from the provider's servers on the internet. The instance must therefore be reachable under a public domain name with HTTPS. ChatGPT and Claude connect over IPv4 only: an instance that is reachable over IPv6 only, as with many home connections using DS-Lite, cannot be used by them. An assistant running on your own computer, such as Claude Code, does not need this public reachability as long as it reaches the instance.
{{% /callout %}}
## Limitations
- A token or an OAuth sign-in is accepted only over an encrypted connection (HTTPS). An instance that is reachable in the local network over HTTP only cannot be used with AI assistants.
- Bookings through an assistant are not possible, not even with the scope **Write**.
- If an assistant with the scope **Read** calls a writing tool, the call is refused. Some assistants then ask you to extend the permission; otherwise create a token with **Write** or allow the access again with the checkbox.
- An assistant reaches only your own tenant, even if you manage further tenants.
- Access tokens and authorized applications are not included in the [export of personal data]({{% relref "/intro/settings" %}}). They are deleted together with your user account.
- When the administrator closes the MCP server, every token is refused immediately and no new tokens can be created. You can still view and revoke existing tokens.
## For administrators
{{% product gt %}}The MCP server is part of every installation but is closed after installation. You open it in the [global settings]({{% relref "/admindata/globalsettings" %}}) with **gt.mcp.use** = `1`; with `0` you close it again. For questions about {{< app short >}} itself the instance loads the manual from `grafioschtrader.github.io`, and only when an assistant asks for it. It needs direct access over HTTPS for this; a proxy is not supported. If you do not want to offer these queries, set the property `gt.mcp.help.index.url` in the file `application-production.properties` to an empty value and restart {{< app short >}}.{{% /product %}} Under **g.public.base.url** you enter the public HTTPS address of the instance, for example `https://gt.example.org`. {{< app short >}} derives the endpoint in the dialog and all addresses of the OAuth sign-in from it. With the value `none` only personal access tokens work. Both settings take effect without a restart; users see the menu item after their next sign-in.
