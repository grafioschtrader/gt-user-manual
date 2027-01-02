---
title: "Language-model keys"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
With a language-model key, GT can ask a language model on your behalf. You need it for the [functions in which GT asks a language model]({{% relref "/intro/settings/ai#where-gt-asks-a-language-model" %}}). You need no key for an [AI assistant]({{% relref "/intro/settings/ai/assistant" %}}) that reads your data in GT. You open the dialog in the **menu bar** through the menu item **Settings** with the entry **Language-model keys…**.
## Providers and costs
Use **Language-model keys** to manage the providers GT may ask. Keys belong to your home tenant. Requests made with these keys are billed by your provider. The administrator determines which providers are available; Ollama uses the instance's hardware and must be explicitly allowed.
## Adding a provider
Choose **Add provider**, select a provider and optionally enter a model. Leaving the model empty uses the default shown in the table. Lower numbers under **Order of evaluation** are tried first. Each provider can have one entry, with a default limit of four entries overall. Clear **Active** to skip a provider without deleting its key. **Daily query limit** caps the requests per UTC day over this key and thus your costs; empty means no limit. When the limit is reached, GT tries the next provider in the order, and a run stops only when every key has reached its limit. The column **Requests today** shows the use of the current day, failed attempts included. Independently of this, the instance limits the requests of each user per day to protect its computing time.
## Length of an answer
**Maximum output tokens** sets how long a single answer can become. Values from 1000 to 8000 are allowed; empty uses the default of 4000, which the table and the placeholder in the field show. Many models reason before they answer, and this reasoning counts as well, even though you do not see it. If the value is too small, the provider cuts the answer off. GT discards an answer that was cut off and tries the next provider in the order; you are still billed for the tokens used. If a provider cuts off answers regularly, raise the value. A higher value makes a request more expensive only when the model actually needs the additional tokens. An answer that takes longer than 60 seconds also counts as failed.
## Changing and testing a key
Keys are stored encrypted. The table shows only their last four characters under **Key ending**. When editing, the key field shows the stored key ending as a placeholder, because the key itself is never returned to the browser; leave the field empty to keep the saved key. **Test key** checks only the selected entry, including inactive entries. The test counts against the query limit of the key and your personal daily limit of the instance and shows provider errors such as an invalid key, missing credit or an unavailable model.
## Simulation environment, managed tenants and export
The menu entry is hidden and key management is blocked while using a simulation environment or a managed tenant. AI requests in those contexts still use your home tenant's keys. Keys are excluded from exports and tenant transfers; enter them again on a new instance. Deleting the account removes the home tenant's keys.
## For administrators
Under [Language models and tenant keys]({{% relref "/admindata/globalsettings#language-models-and-tenant-keys" %}}) you determine which providers are available and whether rule proposals may fall back to keys of the instance.
