---
title: "AI and language models"
date: 2026-12-31T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
GT meets artificial intelligence in two ways. Either **GT asks a language model**, for example to propose a missing value of a security. Or **your AI assistant asks GT**, for example when you ask Claude or ChatGPT about your dividends. The two directions are independent of each other: you can use only one, both or neither. After the installation neither is set up, and GT is fully functional without them.
```mermaid
graph LR
    subgraph R2["Your AI assistant asks GT"]
        S2(["You"]) -->|"ask a question"| K2["Your AI assistant<br>with its own language model<br>e.g. Claude or ChatGPT"]
        K2 -->|"reads your data"| G2["MCP server of GT"]
    end
    subgraph R1["GT asks a language model"]
        S1(["You"]) -->|"request a proposal<br>or a research"| G1["GT"]
        G1 -->|"asks with your<br>language-model key"| L1["Language model<br>e.g. from Anthropic, OpenAI or Gemini"]
    end
```
## Comparing the two directions
| | GT asks a language model | Your AI assistant asks GT |
|---|---|---|
| **Example** | GT proposes the total expense ratio of an ETF. | "Which dividends did I receive in 2025?" |
| **Where you work** | In the user interface of GT | In the assistant |
| **What it takes** | A [language-model key]({{% relref "/intro/settings/ai/providerkeys" %}}) of your tenant | An MCP server opened by the administrator and your [permission for the assistant]({{% relref "/intro/settings/ai/assistant/connection" %}}) |
| **Menu item under Settings** | **Language-model keys** | **AI assistants (MCP)** |
| **Who pays** | The owner of the key, usually you, per request | You, through your contract with the provider of the assistant |
| **What leaves GT** | Details of individual securities, never your holdings or transactions | Your portfolio data, as far as the assistant retrieves it for your question |
| **What can change in GT** | Values of additional fields and fill rules as well as details of securities that you accept or save first | Depending on the scope, alerts, drafts of generic connectors, import templates and trading calendar rules, never bookings |

## Where GT asks a language model
Four functions of GT use a language model. Everything else, such as performance, dividends, alerts or simulations, is calculated by GT without a language model.

| Function | What for | Who can use it |
|---|---|---|
| [Value proposals]({{% relref "/basedata/udfmetadata/instruments#value-proposals-by-a-language-model" %}}) | The language model looks for the value of an additional field for each security and proves it with a source. | Every user with their own language-model key |
| [Propose rule]({{% relref "/basedata/udfmetadata/instruments#having-a-rule-proposed" %}}) | The language model writes a fill rule once from your examples; GT then builds the values itself. | The owner of the additional field, depending on the administrator's setting also without a key of their own |
| [Research with AI]({{% relref "/basedata/securityaction/hints#research-with-ai" %}}) | The language model searches the web for a missing security action, such as a merger or a split. | Administrator |
| [Research cause with AI]({{% relref "/watchlistinstrument/instrumentdefects#research-cause-with-ai" %}}) | The language model searches the web for the reason why a security has no prices any more. | Administrator |

The two kinds of research also need a key for the search service **Brave Search**, which the administrator enters for the whole installation.

GT asks a language model by itself in one case only: when you choose a **Fill period** for an additional field with the fill source **Language model**. A newer answer that was checked against its source then also replaces a value you have already accepted, without asking again. You trigger all other requests yourself.

## What your AI assistant can do in GT
A connected assistant works with tools that GT offers it. You decide with the scope which of them it may use.

| Task | Required scope |
|---|---|
| [Read your portfolios, positions, income and transactions]({{% relref "/intro/settings/ai/assistant#queries-about-your-data" %}}) | **Read** |
| [Answer questions about using GT]({{% relref "/intro/settings/ai/assistant#questions-about-gt-itself" %}}) | **Read** |
| [Draft and check an import template]({{% relref "/intro/settings/ai/assistant#creating-an-import-template-with-an-assistant" %}}) | **Read** |
| [Draft trading calendar rules and compare them with published closing days]({{% relref "/intro/settings/ai/assistant#creating-trading-calendar-rules-with-an-assistant" %}}) | **Read** |
| [Create and delete alerts]({{% relref "/intro/settings/ai/assistant#alerts-through-an-assistant" %}}) | **Write** |
| [Check a data provider and save or change the draft of a connector]({{% relref "/intro/settings/ai/assistant#checking-a-data-provider-for-a-generic-connector" %}}) | **Write and external access** |
| [Save or change an import template]({{% relref "/intro/settings/ai/assistant#what-happens-when-saving" %}}) | **Write and external access** |
| [Save or change trading calendar rules]({{% relref "/intro/settings/ai/assistant#what-happens-when-saving-a-rule-set" %}}) | **Write and external access** |

## Which data leaves GT
When GT asks a language model, only details of individual securities go out, for example ISIN, ticker and name, plus, depending on the function, example values of the additional field, security actions already recorded or the text of public web pages. Private securities, holdings, transactions and accounts are never sent. The pages of the individual functions name the exact details.

When your AI assistant asks GT, it is the other way round: it is meant to read your portfolio data, and what it reads goes to the provider of its language model. The same applies to the text of a document or CSV file that you give it for an import template.
{{% callout style="info" title="Keeping everything in the house" %}}
There is a local way for both directions. For GT to ask a local language model, the administrator must allow **Ollama** and provide it. GT still retrieves public web pages, and a research still asks the search service. For the other direction you need an assistant on your own computer that works with a local language model.
{{% /callout %}}
## Common misunderstandings
- **"I need a language-model key for the AI assistant."** No. The assistant brings its own language model. The MCP server of GT only supplies data to it and never uses your keys.
- **"With the language-model key, the provider sees my portfolios."** No. The key allows GT to ask the provider. It does not give the provider access to GT.
- **"My ChatGPT or Claude subscription also applies in GT."** Usually not. A subscription for the assistant and an API key for requests from GT are generally separate offers of the provider with their own billing.
- **"The assistant can trade or book for me."** No. An assistant cannot record, change or delete transactions with any scope.

## For administrators
You control both directions in the global settings. Under [Language models and tenant keys]({{% relref "/admindata/globalsettings#language-models-and-tenant-keys" %}}) you determine which providers the users may use, and under [AI assistants (MCP)]({{% relref "/admindata/globalsettings#ai-assistants-mcp" %}}) you open the MCP server. The [limits of the information classes]({{% relref "/admindata/entitylimit" %}}) determine how many requests and tool calls a user may make per day.
