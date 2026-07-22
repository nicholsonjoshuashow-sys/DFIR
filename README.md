# DS7IRC — Darkstack7 Incident Response Collector

**DS7IRC v2.0** is the Darkstack7 forensics toolkit for artifact collection, memory acquisition, evidence packaging, and chain-of-custody documentation.

## Overview

A self-contained single-page HTML application for incident responders. Open `ds7irc.html` in any modern browser — no installation required.

### Tabs

| Tab | Contents |
|-----|----------|
| **Dashboard** | Quick-start workflow, collection module status, output directory structure |
| **PowerShell Collector** | Master triage script + 6 individual modules (system, processes/network, users, persistence, event logs, filesystem) |
| **Memory Acquisition** | Velociraptor offline collector, WinPMEM acquisition, Volatility 3 reference, chain-of-custody form |
| **Package & Upload** | Evidence compression with SHA-256 manifest, HTTPS/SFTP upload to collection server |
| **Documentation** | Full usage guide, artifact reference, legal/ethics, contact & support |

## Quick Start

1. Open `ds7irc.html` in a browser on your analyst workstation.
2. Copy the **Master Triage Script** and run it on the target as Administrator.
3. Follow the Memory Acquisition workflow if volatile memory is needed.
4. Package and upload evidence using the scripts in the Package & Upload tab.

## Requirements

- Target system: Windows 10 / Server 2016+, PowerShell 5.1+, Local Administrator
- Optional: Velociraptor, WinPMEM, Sysinternals Handle, Volatility 3

## Website

[https://www.darkstack7.com](https://www.darkstack7.com)

---

*For authorized incident response use only. DS7IRC v2.0 © 2024 Darkstack7.*
