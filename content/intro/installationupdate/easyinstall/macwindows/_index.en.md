---
title: "Grafioschtrader on Mac and Windows"
date: 2026-12-18T12:00:00+01:00
draft: false
weight: 30
archetype: "default"
---
Grafioschtrader (GT) is built for a computer that runs all the time. The daily jobs for prices, dividends, standing orders and holdings run at fixed times, alarms are checked every five minutes, and GTNet peers expect an instance that is always reachable. A Mac or a Windows PC that sleeps, is switched off or leaves the network does not meet that. With Docker Desktop, GT still runs on such a computer, with the same containers as on a Linux server (see [Docker Architecture](../dockerarchitecture/)). This way suits trying GT with your own data before deciding on a permanent computer, or a single person whose computer runs on most days and who accepts that prices and bookings are brought up to date only while the computer is awake.
{{% callout style="tip" title="Recommendation for permanent use" %}}
For permanent use, a Linux computer that runs all the time is the recommendation. GT is then used from the Mac or PC through the browser. There are three options:
- **Raspberry Pi or another small Linux computer at home**: The data stays within your own four walls, and apart from electricity there are no running costs. Access from outside your home and GTNet require a domain and settings in the router.
- **Virtual private server (VPS)**: A rented virtual server in a data centre costs a monthly fee, but is reachable around the clock at a fixed public address, independent of the internet connection and router at home. For an installation with a few users it should have at least 2 GB, preferably 4 GB of memory.
- **Root server**: A rented server whose hardware you share with nobody offers more performance, but also costs more than a VPS. It is worthwhile if many users work with GT or if other applications run on the same server. For GT alone, a VPS is usually enough.

On all three options, GT can be set up with the Linux installer or with Docker, see [Easy installation](../). Simple web hosting is not enough, because the installation needs root rights on the server.
{{% /callout %}}

A VPS or root server is reachable from the entire internet. GT should therefore only be run there with a domain and HTTPS; both ways of installing obtain the certificate themselves. You are usually responsible for the operating system updates yourself, and the backups should also be kept on a device outside the server. In addition, your financial data is held by a provider you have to trust. If you try GT on the Mac or PC first, you can take your data with you later: install the same release of GT with Docker on the Linux computer and restore a [backup](#where-the-data-lives) there.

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

## Removing GT completely

The uninstall launcher removes the containers of GT and asks whether the data should be deleted as well. Answering “y” and confirming the follow-up question with `DELETE` deletes the database and the local mailbox permanently; no backup is made first. Answering “N” keeps the data in Docker Desktop, and GT can be started again later.

In both cases the downloaded images stay in Docker Desktop and the folder `Grafioschtrader` stays in your user directory. To remove GT completely, answer “y” when uninstalling, then delete the images `grafioschtrader-backend`, `grafioschtrader-web`, `mariadb` and `axllent/mailpit` under “Images” in Docker Desktop; the last two only if no other program uses them. Finally delete the folder `Grafioschtrader`. It holds the settings and, in the subfolder `docker/backups`, the backups with the passwords of the installation. If you want to keep the backups, copy them to another device first. Docker Desktop and, on Windows, Git for Windows stay installed; you can uninstall them like any other program if you no longer need them. The matching commands for Terminal and PowerShell are in the section “Removing Grafioschtrader completely” of the [Docker README](https://github.com/grafioschtrader/grafioschtrader/tree/master/docker#removing-grafioschtrader-completely).

## Further notes
- Passkeys work only at the address with `localhost`, not at `http://127.0.0.1/…`.
- The containers get the memory that Docker Desktop assigns to its virtual machine, not all the memory of the computer. Below 3 GB the setup warns and names where to raise the value.
- On such a computer, the daily chain for prices and dividends starts at a random time between 09:00 and 10:53 local time instead of early in the morning, because a desktop computer is often switched off at dawn. After the change between summer and winter time it shifts by one hour.
- The scripts are tested on every change on Windows with Git Bash and on macOS. Supported are Windows 11 with the WSL 2 backend and Macs with an Apple silicon processor; Intel Macs and Windows 10 are expected to work but are untested.
