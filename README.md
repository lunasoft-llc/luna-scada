<div align="center">
  <img src="assets/luna-scada-banner.svg" width="100%" alt="Luna SCADA: industrial monitoring, alarms, history and HMI by LUNASOFT" />
  <p><strong>Supervisory control and data acquisition for substations, pump stations and similar sites, from one edge node to a whole fleet.</strong></p>

  <p>
    <a href="https://github.com/lunasoft-llc/luna-scada/releases/latest"><img src="https://img.shields.io/github/v/release/lunasoft-llc/luna-scada?style=for-the-badge&label=release&color=3b82f6" alt="Latest release" /></a>
    <a href="https://github.com/lunasoft-llc/luna-scada/releases/latest"><img src="https://img.shields.io/github/downloads/lunasoft-llc/luna-scada/total?style=for-the-badge&label=downloads&color=555" alt="Downloads" /></a>
    <img src="https://img.shields.io/badge/platform-Windows%20x64-555?style=for-the-badge" alt="Windows x64" />
    <img src="https://img.shields.io/badge/.NET-10-512bd4?style=for-the-badge" alt=".NET 10" />
  </p>

  <p>
    <a href="https://github.com/lunasoft-llc/luna-scada/releases/download/v1.0.16/LunaScada-v1.0.16-Setup.exe"><strong>Download v1.0.16</strong></a> ·
    <a href="https://lunasoft.az/en/products/luna-scada">Product page</a> ·
    <a href="#features">Features</a> ·
    <a href="CHANGELOG.md">Changelog</a> ·
    <a href="https://lunasoft.az/en">LUNASOFT</a>
  </p>
</div>

---

## Why Luna SCADA

- **One application, three roles.** The same program runs as an edge node next to the equipment, as a master that aggregates many nodes, or as a standalone system on one PC.
- **No data lost when the link drops.** Edge nodes keep their own history and forward every value change to the master over [LunaLink](https://github.com/lunasoft-llc/lunalink), a store-and-forward protocol with no gaps and no duplicates.
- **Writes fail closed.** Physical writes are off by default and need the role, a tag-level permission, a confirmation and, where configured, a second person's approval. Every write is audited.
- **Runs in the browser.** Operators and engineers use the same web HMI; live values, alarms and logs stream over SignalR.

<img src="assets/luna-scada-architecture.svg" width="100%" alt="Luna SCADA architecture: field devices over Modbus, OPC UA, IEC 104 and MQTT feed edge nodes or a standalone system; edge nodes forward data over LunaLink to a master that serves the browser HMI, alarms and history" />

## Features

### Connect to the field

- **Modbus TCP and RTU**, **OPC UA**, **IEC 60870-5-104**, **MQTT** and **webhooks**.
- One supervised polling loop per device, so a slow or failing device never holds up the others.
- Register maps can be imported and exported.

### Monitor and operate

- Live tag values, trends and a **drag-and-drop HMI designer** for mimic diagrams.
- **Alarms** with priorities, suppression, acknowledgement and a journal.
- **Historian** on SQLite, or PostgreSQL with TimescaleDB for a master with many nodes.
- Exports of history, the audit log and register maps.

### Automate (non-safety)

- Tag links and formulas.
- **Ladder, FBD and script** programs for supervisory automation, with version history.

### Secure and accountable

- Roles (`Admin`, `Operator`, `User`), lockout after failed sign-ins and a forced password change at first sign-in.
- An **audit log** of configuration changes, writes, sign-ins and exports, with before and after values.
- Authenticator (TOTP) protection for core configuration.

### Keep it running

- Database snapshots with integrity checks and an off-device copy.
- Configuration export and import between systems, and a support bundle for diagnostics.
- **Update check** that announces new versions.
- **Anonymous usage statistics** sent to LUNASOFT: which pages are used, session length, version, operating system and unexpected errors. Tag names, addresses, values, IP addresses, file paths, user names and license keys are never sent.

> [!IMPORTANT]
> Luna SCADA is not a safety system. Emergency stops, interlocks, trips and protection must run in certified PLCs, safety PLCs, relays or hardwired circuits, never in SCADA.

## Who it is for

| | |
|---|---|
| **Utilities and municipalities** | Substations, pump stations, water and heating networks spread over many sites. |
| **System integrators** | Commission edge nodes on site, then connect them to a central master. |
| **Plant engineers** | Watch equipment, raise alarms and keep history on one PC without a server. |
| **Operators** | A browser HMI with live values, trends and alarm acknowledgement. |

## Install

1. Download [`LunaScada-v1.0.16-Setup.exe`](https://github.com/lunasoft-llc/luna-scada/releases/download/v1.0.16/LunaScada-v1.0.16-Setup.exe) and run it.
2. Choose the database (**SQLite**, or **PostgreSQL** with a connection string) and the HTTP port (default `5000`).
3. Open `http://localhost:5000`, sign in as `admin` / `admin` and set a new password.
4. Activate a license in *System → License*. A free license is available there.

Luna SCADA runs as a tray application.

| | Location |
|---|---|
| Application | `C:\Program Files\LUNASOFT.AZ\Luna SCADA` |
| Data, logs and backups | `%LOCALAPPDATA%\LunaScada` |

### Requirements

- 64-bit Windows.
- For the PostgreSQL option: PostgreSQL with the TimescaleDB extension, installed before Luna SCADA. The installer checks for both.

### Verify your download

Every release includes `checksums.txt`. In PowerShell:

```powershell
Get-FileHash .\LunaScada-v1.0.16-Setup.exe -Algorithm SHA256
```

Compare the hash with the entry in `checksums.txt`. The installer is not code-signed yet, so Windows SmartScreen may warn before it runs.

## Licensing

| License | What you get |
|---|---|
| **Free** | 25 tags, 2 nodes, 3 devices, 2 users, Modbus only. Activated in the application. |
| **Commercial** | Bound to the machine. Limits and protocols depend on the package; Enterprise has no limits. |

Reading values, handling alarms and backups are never blocked by licensing. Licenses are sold on the [product page](https://lunasoft.az/en/products/luna-scada).

## About this repository

This is the official binary distribution channel for Luna SCADA: installers, checksums and release notes. The application source code is maintained privately, and source contributions are not accepted here.

- Bug reports and feature requests: [Issues](https://github.com/lunasoft-llc/luna-scada/issues).
- Security problems: report them privately, see [SECURITY.md](SECURITY.md).

## Publisher

Luna SCADA is an official product of [LUNASOFT](https://lunasoft.az/en), Baku, Azerbaijan.

Copyright © 2026 LUNASOFT. All rights reserved.
