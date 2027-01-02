---
title: "Update Grafioschtrader"
date: 2026-12-26T12:00:00+01:00
draft: false
weight: 70
archetype: "default"
---
Due to the architecture of GT, installation is somewhat time-consuming. However, importing new versions is very simple. The existing data is automatically migrated to the new version. Further information can be found under "[Updating GT](https://github.com/grafioschtrader/grafioschtrader/wiki/Updating-GT)". A Docker installation is updated with the script `update.sh` in the Docker directory, see the section “Update” under [Grafioschtrader with Docker](https://github.com/grafioschtrader/grafioschtrader/wiki/Grafioschtrader-with-Docker#update). Implementation and notes on the update
- How to update GT with a shell script
- How GT handles versioning
- Is your previous data safe?

Unfortunately only in German:
{{< youtube l2etk4rNcfk >}}

## Notice of a new version
When you sign in to the desktop application as the **main administrator**, GT displays “New version available” if an update is available for the installation you signed in to. The message shows the installed and available versions. Select “Release notes” to see what has changed. The main administrator is the user whose email address is specified in `g.main.user.admin.mail`. The mobile application does not display this message.

### When does the message appear?
The server first checks GitHub for the latest published release **two minutes after startup** and then **every 24 hours**. When you sign in, GT uses the result of the last successful check. Signing in again does not trigger another check.

The message appears the first time you sign in after the server has learned of the newer release and **at least six hours** have passed since publication. This allows time to build the Docker images. If you are already signed in, the message does not appear automatically during your session.

**Example:** GitHub publishes a release at 18:22. If the server finds it that evening, the earliest you can see the message is when you sign in at or after 00:22 the next day. If the server checks GitHub at 09:00 each day, you will see the message the first time you sign in after the successful check the following morning.

The message stays visible until you dismiss it. This browser will then show it again only for a newer release. You still install the update manually as described above.

To disable the GitHub check, add `g.release.check.repository=` with no value to `application-production.properties` and restart the server.

## Existing data after the time-zone correction
The time-zone correction prevents new date shifts. Values stored incorrectly by older versions are not automatically repaired using your time zone. Compare affected transactions, transfers and corporate actions with your statements. If a transfer or corporate action was booked on the wrong day, reverse its execution before entering it again to avoid duplicate bookings.

Historical prices changed by an earlier split application are not automatically restored. Do not simply apply the split again; first check and, where necessary, restore the price series. Original creation times that were overwritten cannot be recovered reliably either. Older system timestamps may reflect different former server and database settings and are not shifted retrospectively as a group.

Also check [standing orders entered in advance]({{% relref "/transaction/standingorder" %}}) whose next execution date is still missing.
