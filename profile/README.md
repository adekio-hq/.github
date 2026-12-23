<p align="center">
  <img src="https://raw.githubusercontent.com/adekio-hq/adekio/main/docs/images/adekio.svg" width="72" height="72" alt="">
</p>

<h1 align="center">Adekio</h1>

<p align="center">
  <strong>IT inventory and network monitoring in one program, on your own servers.</strong><br>
  Free up to 100 monitored items, with an unlimited inventory.
</p>

<p align="center">
  <a href="https://adekio.fr">Website</a> &nbsp;·&nbsp;
  <a href="https://github.com/adekio-hq/adekio/releases/latest">Download</a> &nbsp;·&nbsp;
  <a href="https://adekio.fr/en/docs/">Documentation</a> &nbsp;·&nbsp;
  <a href="https://adekio.fr/tarifs">Pricing</a> &nbsp;·&nbsp;
  <a href="https://github.com/adekio-hq/adekio/blob/main/README.fr.md">Français</a>
</p>

<a href="https://github.com/adekio-hq/adekio">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/adekio-hq/adekio/main/docs/images/globe-en-dark.png">
    <img alt="Adekio: every site of the organisation on a live globe" src="https://raw.githubusercontent.com/adekio-hq/adekio/main/docs/images/globe-en-light.png">
  </picture>
</a>

## What it does

- **Knows your network.** Adekio discovers devices over SNMP, reads vCenter, Proxmox, AWS and Azure, and keeps one record
  per device, with its site, its contract and what depends on it.
- **Watches it.** Ping, SNMP, WinRM, SSH, HTTP, certificates, databases and your own scripts, with history, alerts and wall
  screens. When a link fails, you get one alert, not one per device behind it.
- **Stays inside.** Your servers, your PostgreSQL, SQL Server or MariaDB database, no cloud. It also works without Internet
  access.

## Install

**Docker**

```sh
curl -fsSL https://adekio.fr/docker.sh | sh
```

**Linux**

```sh
curl -fsSL https://adekio.fr/install.sh | sudo bash
```

**Windows Server** (PowerShell)

```powershell
irm https://adekio.fr/install.ps1 | iex
```

Then follow the [first steps](https://adekio.fr/en/docs/quick-start).

## Contact

Questions, demos and quotes: [contact@adekio.fr](mailto:contact@adekio.fr). To report a vulnerability, see the
[security policy](https://github.com/adekio-hq/adekio/blob/main/SECURITY.md).
