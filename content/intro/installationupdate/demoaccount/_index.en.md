---
title: "Setting up demo accounts"
date: 2026-12-26T12:00:00+01:00
draft: false
weight: 95
archetype: "default"
---
A publicly accessible instance such as [grafioschtrader.info](https://www.grafioschtrader.info/grafioschtrader) offers demo accounts that let interested people try GT without registering. A demo account is an ordinary user account whose password is publicly known. Because many visitors use the same account at the same time and one after another, GT restricts this account and resets its data to a defined state every night.

## Turn off copying to demo accounts {#disable-demo}
From version 0.41.2, you can turn off copying in the [global settings]({{% relref "/admindata/globalsettings" %}}). Set `gt.source.demo.idtenant.de` for German demo accounts and `gt.source.demo.idtenant.en` for English demo accounts to **`0`**. No restart is needed. To turn off copying for just one language, leave the source client ID for the other language unchanged.

When both values are `0`, GT stops scheduling [task 41]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB41" %}}). Already queued or manually started runs will then copy no data. Earlier errors remain visible in the [Batch processing monitor]({{% relref "/admindata/taskdatachangemonitor" %}}).

{{% callout warning %}}
The **update to 0.41.2** resets both values to `0` once, including on demo servers. To keep resetting demo accounts, make a note of the source client IDs before the update and enter them again afterwards.
{{% /callout %}}

Visitors can still sign in to existing demo accounts. To end public access, disable these accounts in [user administration]({{% relref "/admindata/user" %}}). Leave the address patterns unchanged while visitors can still use the accounts with the public password.

### Up to and including version 0.41.1
Missing source clients can cause an error on every nightly run. To stop automatic runs, set `gt.demo.account.tenant.copy=-` in `application-production.properties`. This has been the default for new installations using Docker or the Linux installer since version 0.40.2.

- **Docker** – In the directory containing `docker-compose.yml`, edit `config/application-production.properties`. Then run `docker compose restart backend` from that directory.
- **Linux installer** – As the `grafioschtrader` user, edit `~/build/grafioschtrader/backend/grafioschtrader-server/src/main/resources/application-production.properties`. Then run `~/gtupbackend.sh`. This script rebuilds the backend with the updated settings and starts it again.

## Configuration
Three settings turn an installation into a demo server. The first two are in `application-production.properties`, the third in the [global settings]({{% relref "/admindata/globalsettings" %}}).
- **g.demo.account.pattern.de and g.demo.account.pattern.en**: These regular expressions determine by e-mail address which users are German-speaking or English-speaking demo accounts. A pattern must match the whole address, and a dot in the domain is written as `[.]`. On grafioschtrader.info, for example, `gt[1-4]@grafioschtrader[.]info` applies to the German-speaking and `gt[5-6]@grafioschtrader[.]info` to the English-speaking accounts. An address may match only one of the two patterns.
- **gt.demo.account.tenant.copy**: This cron expression defines when the nightly reset starts. The time is given in UTC, for example `0 10 05 * * ?` for 05:10 UTC. The value `-` switches the reset off.
- **gt.source.demo.idtenant.de and gt.source.demo.idtenant.en**: These are the IDs of the two source clients whose data is copied into the demo accounts of the respective language. GT skips a language without error if its value is `0` or missing. An invalid positive ID causes an error.

## Setting up step by step
1. For each language, register an ordinary user whose address matches **no** demo pattern, and enter the portfolios, accounts, watchlists and transactions the visitors should see in its client. This client is the source client. Its password stays secret so that nobody changes the template itself.
2. Register the demo accounts with addresses that match the pattern of the desired language. Since registration is completed with a confirmation link sent by e-mail, you must be able to receive mail in these mailboxes.
3. Enter both patterns and the cron expression in `application-production.properties` and restart the backend.
4. In the global settings, enter the IDs of the two source clients under `gt.source.demo.idtenant.de` and `gt.source.demo.idtenant.en`.
5. If you do not want to wait until the next night, create the background task [41 - Copy the source client to the demo accounts]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB41" %}}) by hand in the [batch processing monitor]({{% relref "/admindata/taskdatachangemonitor" %}}). If it ends as failed, its error message names the affected accounts.

A source client is suitable only if exactly one user has write access to it and that user is not a demo account. If a source is unsuitable, GT skips the demo accounts of that language without deleting anything.

## What visitors can and cannot do
In a demo account, GT can be tried out almost completely: visitors can enter, change and delete portfolios, accounts, watchlists and transactions, view reports and charts, and also change the language of the account. They are deliberately allowed to change everything, because the reset restores the initial state the following night.
Refused, on the other hand, is everything that would make the account unusable for the next visitors or leave something behind beyond the visit:
- The password can neither be changed nor reset via **Forgot password**, and passkeys or an authenticator app cannot be added.
- The nickname is read-only, because it is unique and visible to other users.
- The user account and its data cannot be deleted.
- A demo account cannot create another client, cannot share read access and cannot receive a share from another user.
- Access tokens and authorizations for AI assistants can be neither created nor granted. A token or authorization that was created before the account was classified as a demo account no longer grants access.
- Devices for push notifications cannot be registered.

The menu entries concerned are not offered to a demo account at all. If someone tries one of these functions by another route, GT answers with the message "This function cannot be performed with a demo account!". How this appears to the visitor is described in [demo accounts]({{% relref "/intro/settings#demokonto" %}}) in the personal settings.
Violations of the security and usage limits are logged for a demo account as well, but never lock it permanently. Otherwise a single visitor could block the account for everyone else. The short-term throttling of too many requests remains; a throttled demo account becomes usable again after a short time without any intervention by the administrator. If the administrator tightens the password rule, GT does not require a new password from a demo account.

## Nightly reset
At the configured time, background task 41 resets every demo account to a copy of its source client. Each account is handled on its own; if one fails, the others are unaffected.
```mermaid
flowchart TD
    S([Time set in gt.demo.account.tenant.copy]) --> Q{Source client of<br/>the language suitable?}
    Q -- no --> X[Demo accounts of this language<br/>remain unchanged]
    Q -- yes --> Z{Demo account suitable?}
    Z -- no --> Y[Account is skipped]
    Z -- yes --> E[Remove shares, read-only logins and<br/>clients created by the demo account]
    E --> L[Delete the data of the demo client]
    L --> K[Copy the data of the source client]
    K --> B[Recalculate holdings]
```
A demo account is reset only if its address matches exactly one pattern, it is neither a read-only login nor an administrator, and it is the only user with write access to its own client. This way no foreign client is ever emptied, even if an address happens to match a pattern.
Copied are portfolios, accounts, standing orders, watchlists, transactions including security transfers and applied corporate actions, correlations and additional fields. The demo account takes the client's name, currency and further settings as well as the account's language from the source, and the counters of security and limit violations are reset to zero afterwards. Not copied are rule-based trading, simulation environments, imports, private securities and the dashboard, which shows the default layout again. Whatever a visitor entered or changed during the day is gone afterwards. GT then recalculates the holdings of the demo client.
If a historical replay is running in a simulation environment of a demo account, only this account is postponed by 15 minutes and then retried, at most eight times. Further details are described in the background task [41 - Copy the source client to the demo accounts]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB41" %}}).
