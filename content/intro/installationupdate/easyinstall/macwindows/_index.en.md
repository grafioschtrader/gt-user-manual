---
title: "Grafioschtrader on Mac and Windows"
date: 2026-12-05T12:00:00+01:00
draft: false
weight: 30
archetype: "default"
---
Grafioschtrader (GT) is built for a computer that runs all the time. The daily jobs for prices, dividends, standing orders and holdings run at fixed times, alarms are checked every five minutes, and GTNet peers expect an instance that is always reachable. A Mac or a Windows PC that sleeps, is switched off or leaves the network does not meet that. With Docker Desktop, GT still runs on such a computer, with the same containers as on a Linux server (see [Docker Architecture](../dockerarchitecture/)). This way suits trying GT with your own data before deciding on a permanent computer, or a single person whose computer runs on most days and who accepts that prices and bookings are brought up to date only while the computer is awake.
{{% callout style="tip" title="Recommendation for permanent use" %}}
For permanent use, a Raspberry Pi or another small Linux computer remains the recommendation. GT is then used from the Mac or PC through the browser.
{{% /callout %}}

## What an installation with Docker Desktop does not offer

| Not possible | Reason |
|---|---|
| Public domain, Let's Encrypt, DuckDNS | This needs ports 80 and 443 of a computer that is reachable around the clock. |
| Access from other devices in the network | GT is reachable only on the computer itself, at `localhost`. |
| GTNet | Other instances cannot reach `localhost`, and the instance is not always online. |
| Connecting AI assistants (MCP) | This needs HTTPS. |
| Alarms while the computer sleeps | A check that falls into sleep is not repeated. |
| Guaranteed daily runs | A daily job missed during sleep or shutdown is made up once if the computer runs again within 24 hours. A longer gap is closed by the next regular run. |

## Setup

First install and start [Docker Desktop](https://docs.docker.com/desktop/). In its settings, under “General”, switch on “Start Docker Desktop when you sign in”, so that GT starts again with the computer. Then a single command is enough: in Terminal on the Mac, in PowerShell on Windows. Windows also needs Git for Windows; if it is missing, the setup offers to install it. The exact commands are in the section “macOS and Windows (Docker Desktop)” of the [Docker README](https://github.com/grafioschtrader/grafioschtrader/tree/master/docker#macos-and-windows-docker-desktop).

The setup downloads the newest release into the folder `Grafioschtrader` in your user directory, checks whether its images are published yet, and then asks a few questions: the email address of the administrator, how outgoing emails are sent and the maximum number of users. If port 80 is already taken, it also asks for another port. It does not ask for a domain. After the setup, GT is reachable at `http://localhost/grafioschtrader/`, or at `http://localhost:<port>/grafioschtrader/` with another port.

The maximum number of users is one by default. The first account that confirms its registration takes this place. Therefore register first with the administrator address you entered; this account receives administrator rights. Only one installation of GT per Docker Desktop is possible.

## Emails in the local mailbox

GT sends emails for registration, password reset and alarms. Instead of the mail server of your provider, the setup can set up a local mailbox that you open in the browser at `http://localhost:8025/`. The confirmation email of the registration then appears there. The messages survive a restart but are not part of a backup. Every user of the computer can open this mailbox, including the password-reset emails. On a computer that several people use, a real mail server is therefore preferable. To switch later, run the installation script again; earlier messages in the local mailbox are there again after switching back.

## Launchers for update, backup and restore

The `docker` folder of the installation contains launchers that run with a double click:

| Purpose | Mac | Windows |
|---|---|---|
| Update to the newest release | `Update.command` | `update.cmd` |
| Backup | `Backup.command` | `backup.cmd` |
| Restore a backup | `Restore.command` | `restore.cmd` |
| Uninstall | `Uninstall.command` | `uninstall.cmd` |

An update while the images of a just-published release are still being built changes nothing, and GT keeps running; after about half an hour it succeeds. GT makes a backup itself before every update. The uninstaller asks whether the data should be deleted as well.

## Where the data lives

The data of GT lives inside Docker Desktop. “Reset to factory defaults”, “Clean / Purge data” and uninstalling Docker Desktop delete it. The backups, in contrast, are written to the folder `docker/backups` of the installation on the computer itself and survive that, but not the loss of the computer. Copy them regularly to another device, for example a USB stick or a network drive. A backup contains the database, the passwords of the installation and the settings; only your own user can read it.

{{< mermaid >}}
graph LR
    subgraph R["Mac or Windows PC"]
        subgraph DD["Docker Desktop"]
            C["Containers and database"]
        end
        B["Folder docker/backups"]
    end
    U["Other device<br/>USB stick, network drive"]
    C -->|"Backup"| B
    B -->|"Copy"| U
    B -->|"Restore"| C
{{< /mermaid >}}

A backup can only be loaded into an installation of the same release. After a reset of Docker Desktop or on a new computer, first install GT afresh with the setup command, copy the backup into the folder `docker/backups`, and then load it with the restore launcher. The restore replaces the whole database; afterwards you sign in with the accounts from the backup.

## Further notes
- Passkeys work only at the address with `localhost`, not at `http://127.0.0.1/…`.
- The containers get the memory that Docker Desktop assigns to its virtual machine, not all the memory of the computer. Below 3 GB the setup warns and names where to raise the value.
- On such a computer, the daily chain for prices and dividends starts at a random time between 09:00 and 10:53 local time instead of early in the morning, because a desktop computer is often switched off at dawn. After the change between summer and winter time it shifts by one hour.
- The scripts are tested on every change on Windows with Git Bash and on macOS. Supported are Windows 11 with the WSL 2 backend and Macs with an Apple silicon processor; Intel Macs and Windows 10 are expected to work but are untested.
