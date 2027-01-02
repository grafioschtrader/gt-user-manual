---
title: "Different installations"
date: 2026-12-18T18:54:47+01:00
draft: false
weight: 55
archetype: "default"
---
Grafioschtrader (GT) can be installed for different uses.

## Domain and TLS certificate decide what GT can do
{{% callout style="important" title="First the domain, then the type of installation" %}}
Which functions are available to you hardly depends on how you install GT, but on whether your instance is reachable under a **domain name with a TLS certificate** (HTTPS). Both are possible free of charge: a dynamic domain, for example from [DuckDNS](https://www.duckdns.org/), is sufficient, and the certificate is issued by [Let's Encrypt](https://letsencrypt.org/).
{{% /callout %}}
The first table shows which type of installation allows a domain with a TLS certificate.

| Type of installation | With domain and TLS certificate | Without domain, in your own network | Only on your own computer |
|---|:---:|:---:|:---:|
| [Linux installer]({{% relref "/intro/installationupdate/easyinstall/linuxinstaller" %}}) | ✓ | ✓ | – |
| [Docker on a Linux computer]({{% relref "/intro/installationupdate/easyinstall/dockerarchitecture" %}}) | ✓ | ✓ | – |
| [Manual installation](https://github.com/grafioschtrader/grafioschtrader/wiki/Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) | ✓ | ✓ | – |
| [Docker Desktop on Mac or Windows]({{% relref "/intro/installationupdate/easyinstall/macwindows" %}}) | – | – | ✓ |

The second table shows what GT offers in these three operating modes. Only with a domain and a TLS certificate is everything available.

| Function | With domain and TLS certificate | Without domain, in your own network | Only on your own computer (Docker Desktop) |
|---|:---:|:---:|:---:|
| GT in the browser | ✓ from anywhere | only in your own network | only on this computer |
| Encrypted connection | ✓ | – | not needed |
| [GTNet]({{% relref "/admindata/gtnet" %}}) with peers on the internet | ✓ | – | – |
| Phone application (mobile app) | ✓ from anywhere | only in your own network | – |
| [Alarms]({{% relref "/algoalert/alert" %}}) as GT message and email | ✓ | ✓ | only while the computer is running |
| Alarms as [push notification]({{% relref "/intro/settings/pushnotification" %}}) | ✓ | – | – |
| Sign-in with a [passkey]({{% relref "/intro/settings#passkeys" %}}) | ✓ | – | ✓ |
| [AI assistants (MCP)]({{% relref "/intro/settings/aiassistant" %}}) | ✓ | – | – |

For push notifications, passkeys and the sign-in of AI assistants to work with a domain, the administrator enters the public address under `g.public.base.url` in the [global settings]({{% relref "/admindata/globalsettings" %}}) after the installation, for example `https://gt.example.org`. GTNet and the AI assistants also have to be switched on. If your internet connection is reachable only over IPv6, as is often the case with DS-Lite, ChatGPT and Claude cannot use your instance despite the domain.

{{< youtube thVvVatOl-c >}}

### Local installation without DNS and SSL/TLS certificates
It is perfectly possible to install GT locally or in a local network. Software developers usually work with a local version. You can also use GT in a local network without Domain Name System (DNS), but without an SSL/TLS certificate.
+ **Advantages**:
  + Installation is easier, no DNS and TLS certificate.
  + Safe from attacks outside the local network.
  + The shared data also belongs to you and you have the administrator's user rights.
+ **Disadvantages**:
  + You have to manage all your **shared data** yourself.
  + Your instance cannot exchange **price data** with **GT instances** on the internet through GTNet and therefore remains entirely dependent on external data sources.
  + The phone application reaches your GT instance only in your own network, and push notifications are not possible.

### Installation with DNS and SSL/TLS certificates
You can install a **GT instance** for your sole or general use. You use **DNS** and an **SSL/TLS certificate**.
+ **Advantages**:
  + You can **benefit from the other users** as there is shared management of the **shared data**.
  + All functions of GT are available, including GTNet, push notifications and AI assistants.
+ **Disadvantage**:
  + Installation is more complicated.

#### Self-hosted with DDNS/DNS and TLS certificate
A small installation with a few users already runs on a private [Raspberry Pi 4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/). You can get a TLS certificate free of charge from [Let's Encrypt](https://letsencrypt.org/). Free dynamic DNS is available from [DuckDNS](https://www.duckdns.org/), for example. Unfortunately, the upload speed of many Internet providers is still very low, which can lead to delays when accessing your home server connected to the Internet.

Alternatively, there are now inexpensive virtual private servers (VPS), which do not have the disadvantage of upload speeds or a changing IP address. In addition, you do not have to worry about the firewall of your home router.

#### Provider as (SaaS)
If you have the appropriate computer resources on the Internet, you can also offer GT as **Software as a Service** (SaaS). There are a number of options available today, such as root and virtual servers.

## Why a TLS certificate
GT's **user authentication** is based on the **JSON Web Token**. A **TLS server certificate** is required for GT to communicate on the Internet, otherwise a secure connection between the client and server or server and server cannot take place. This also protects your sensitive financial data.

### JSON Web Token (JWT)
For a long time, cookies were used for user authentication on the web. This works very well for certain applications, but has the disadvantage that the authentication process requires a web browser. GT is a single-page web application (SPA) that primarily communicates with the back end via a REST API. This REST API can also be used by a non-web browser. GT's authentication is therefore based on the **JSON Web Token** (JWT). Whoever has this **JWT** has the **authentication** key and therefore **access** to the data that is protected with it. To ensure that this **JWT** does not fall into the "wrong hands", communication in the public network must take place via an **HTTPS connection**.
