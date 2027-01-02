---
title: "AI assistants (MCP)"
date: 2026-12-29T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
An AI assistant you already use can read your {{% product gt %}}portfolios{{% /product %}}{{% product gl %}}data{{% /product %}} in {{< app >}} and answer questions about them{{% product gt %}}, such as "How has my portfolio performed this year?" or "Which dividends did I receive in 2025?"{{% /product %}}. To do so, the assistant connects to the MCP server of your {{< app short >}} instance through the Model Context Protocol (MCP). You open the dialog for this in the **menu bar** through the menu item **Settings** with the entry **AI assistants (MCP)…**. The entry appears only when the administrator has opened the MCP server, and only after your next sign-in. If you have switched to a managed client, it is missing; return to your own tenant first with **Back to my**.
{{% callout warning %}}
The answers your assistant receives from {{< app >}} go to the provider of its language model. Only a local model with a local client keeps your data in the house. Revoking access stops future access but does not delete data that was already transmitted.
{{% /callout %}}
## What an assistant may do
With the scope **Read** access is read-only. With the scope **Write** an assistant can additionally use the writing tools of the application{{% product gt %}}, which in {{< app short >}} means creating and deleting alerts{{% /product %}}. The scope **Write and external access** covers both and in addition tools for which the instance calls addresses the assistant names or which create data other users see{{% product gt %}}; in {{< app short >}} these are checking, saving and changing a generic connector and saving an import template{{% /product %}}. An assistant can never record, change or delete transactions. It always reaches your own tenant with all of its data, never a tenant you manage for someone else. The figures come from the same calculations as the reports of the user interface{{% product gt %}}, so amounts in the main currency match those in {{< app short >}}{{% /product %}}.
{{% product gt %}}Which queries there are and how an assistant creates alerts or checks a connector is described under {{% optref "/intro/settings/ai/assistant" "What an AI assistant can do" %}}.{{% /product %}}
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
The dialog **AI assistants (MCP)** starts with the privacy notes and the endpoint. Below them follows the heading **Personal access tokens** with the table of your tokens. Above the table is the button **Create token**; the same command is in the context menu of the table. It opens the dialog of the same name. Enter a **Token name** by which you will recognize the token later, for example the name of the assistant or the device, and choose the validity in **Valid for days** between 1 and 365 days. Under **Scope** choose **Read**, **Write** or **Write and external access**. A token with one of the two writing scopes lives at most 90 days; if you choose one of them, the dialog lowers a longer validity to 90 days. If your own tenant is read-only, no such token can be created. After saving, {{< app short >}} shows the token exactly once. Copy it immediately with **Copy**; this puts it on the clipboard and closes the dialog. It cannot be retrieved later, because {{< app short >}} stores only a check value derived from it. The new token appears in the table right after it was created.
**Endpoint** shows the address you enter in your assistant, and the **Configuration example** shows a ready-made configuration for Claude Code into which you insert your token for `<TOKEN>`. If a message appears instead saying that the administrator has not configured the public address yet, ask the administrator about it.
For each token the table shows the **Token start**, the **Scope**, when it was **Created**, when it **Expires** and when it was **Last used**. This lets you spot a token you no longer need. Select it in the table; the button **Revoke** then appears next to **Create token**, and it is also in the context menu. A token cannot be changed; for a different validity, revoke it and create a new one. You can own at most five tokens. Expired tokens count towards this until {{< app short >}} deletes them itself 30 days after they expired.
{{% callout warning %}}
Treat a token like a password. Never put it into a connector that is shared with an organization or a team: every member would read your data.
{{% /callout %}}
## Sign-in via OAuth, for example Claude, ChatGPT or Grok
For an assistant such as Claude, ChatGPT or Grok, you create a custom connector and enter only the endpoint shown in the dialog as the address of the connector, for example `https://gt.example.org/api/mcp`. Enter the address exactly like this, without a trailing slash. You need no client ID or secret; where the assistant asks, choose its published identity, for Claude "Use Claude's published identity". When connecting, the assistant sends you to the {{< app short >}} page **Allow access to {{< app >}}**. If you are not signed in, sign in first. The page names the application and the address by which it identifies itself, and describes the read access.{{% product gt %}} If the application also asks to write, the checkbox "Also allow creating and deleting price alerts" appears below. It is not preselected: leave it empty and the application gets read access only. If the application also asks for external access, a second checkbox follows, which starts with "Also allow checking, saving and changing generic connectors as well as saving import templates". It can be ticked only when the first one is. An application you allowed before this extension keeps the permission it had. If your tenant is read-only, the checkboxes are missing and the page points out that only read access can be granted.{{% /product %}} With **Allow** you grant access, with **Deny** you refuse it. In both cases {{< app short >}} sends you back to the assistant.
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
- Bookings through an assistant are not possible, not even with a writing scope.
- If an assistant calls a tool its scope does not cover, the call is refused. Some assistants then ask you to extend the permission; otherwise create a token with the required scope or allow the access again with the checkbox.
- An assistant reaches only your own tenant, even if you manage further tenants.
- Access tokens and authorized applications are not included in the [export of personal data]({{% relref "/intro/settings" %}}). They are deleted together with your user account.
- When the administrator closes the MCP server, every token is refused immediately and no new tokens can be created. You can still view and revoke existing tokens.
## For administrators
{{% product gt %}}The MCP server is part of every installation but is closed after installation. You open it in the [global settings]({{% relref "/admindata/globalsettings" %}}) with **gt.mcp.use** = `1`; with `0` you close it again. For questions about {{< app short >}} itself the instance loads the manual from `grafioschtrader.github.io`, and only when an assistant asks for it. It needs direct access over HTTPS for this; a proxy is not supported. If you do not want to offer these queries, set the property `gt.mcp.help.index.url` in the file `application-production.properties` to an empty value and restart {{< app short >}}.{{% /product %}} Under **g.public.base.url** you enter the public HTTPS address of the instance, for example `https://gt.example.org`. {{< app short >}} derives the endpoint in the dialog and all addresses of the OAuth sign-in from it. With the value `none` only personal access tokens work. Both settings take effect without a restart; users see the menu item after their next sign-in.
