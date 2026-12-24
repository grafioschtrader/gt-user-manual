---
title: "Update Grafioschtrader"
date: 2026-12-21T12:00:00+01:00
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
After signing in, the main administrator sees the message “New version available” when a version newer than the installed one has been published on GitHub. The message names both versions and leads to the changes through “Release notes”. It stays until it is closed, and then appears again in this browser only for the next version. The main administrator is the user whose e-mail address is given in the setting `g.main.user.admin.mail`. The message does not appear in the mobile application. The new version is still installed by hand, as described above.

For this, the server asks GitHub for the latest version shortly after it starts and then once a day. A version is announced only six hours after its publication, so that the Docker images are available as well. If you do not want this request, enter the line `g.release.check.repository=` without a value in `application-production.properties` and restart the server.

## Existing data after the time-zone correction
The time-zone correction prevents new date shifts. Values stored incorrectly by older versions are not automatically repaired using your time zone. Compare affected transactions, transfers and corporate actions with your statements. If a transfer or corporate action was booked on the wrong day, reverse its execution before entering it again to avoid duplicate bookings.

Historical prices changed by an earlier split application are not automatically restored. Do not simply apply the split again; first check and, where necessary, restore the price series. Original creation times that were overwritten cannot be recovered reliably either. Older system timestamps may reflect different former server and database settings and are not shifted retrospectively as a group.

Also check [standing orders entered in advance]({{% relref "/transaction/standingorder" %}}) whose next execution date is still missing.
