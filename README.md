<div align="center">

# CommNet Luna Bridge

**Keeps CommNet Constellation in sync across Luna Multiplayer sessions in Kerbal Space Program.**<br>
Client plugin, authoritative server plugin and an offline migration tool.

[![Core and migration tool](https://github.com/Bernardo-vignatti/CommNetLunaBridge/actions/workflows/ci.yml/badge.svg)](https://github.com/Bernardo-vignatti/CommNetLunaBridge/actions/workflows/ci.yml)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-7c5cff)](LICENSE)
![KSP](https://img.shields.io/badge/KSP-1.12.5-f08030)
![Luna Multiplayer](https://img.shields.io/badge/Luna%20Multiplayer-0.29.2-2f6db5)
![Status](https://img.shields.io/badge/status-experimental-c0392b)

[Leia em português](README.pt-BR.md) · [Download](https://github.com/Bernardo-vignatti/CommNetLunaBridge/releases) · [Manual (pt-BR)](docs/MANUAL.md) · [Changelog](CHANGELOG.md)

</div>

> [!WARNING]
> **Experimental.** The DLLs compile and the automated tests pass, including serialization on KSP's own Mono runtime. It has **not** been validated with two live KSP clients. Back up your server universe and mods before trying it.

## Why it exists

CommNet Constellation lets players split a communications network by frequency. In a Luna Multiplayer session, the networks, ground stations and antennas edited by one player are not applied to the live game of the others. This bridge makes the server the single source of truth and applies each accepted change on every client.

## Features

| | |
|---|---|
| 📡 **Networks** | Create, rename, recolor, change frequency and delete, with a stable identity for each network. |
| 🛰️ **Antennas** | Frequency, name and use, on loaded and unloaded vessels, respecting Luna's locks. |
| 🗼 **Ground stations** | Edit existing stations, with career upgrades that check cost and balance. |
| 🧾 **Server authority** | Every operation has a revision, is validated and saved atomically with a backup. |
| 🔁 **Recovery** | Full snapshot on join, retry without duplicates and rollback of rejected edits. |
| 📦 **Migration** | An offline tool reads an existing universe and never modifies the original. |

## How it works

```mermaid
flowchart LR
  A[Player edits<br>a network or antenna] --> B[Client plugin<br>Harmony hooks]
  B -- "Luna reliable channel" --> C[Server plugin<br>validate + revision]
  C --> D[(state.json<br>+ backup)]
  C -- broadcast --> E[Every client<br>applies on the main thread]
```

There is no extra TCP or HTTP server: messages travel through Luna's own mod channel. Visual preferences, such as hidden stations, stay local to each player.

## Installation

Requires **KSP 1.12.5.3190, CommNet Constellation 1.5.7, Luna Multiplayer 0.29.2 and Harmony 2.2.1**.

1. Download the package from [Releases](https://github.com/Bernardo-vignatti/CommNetLunaBridge/releases) and stop the server and all clients.
2. On **each client**, copy `Client/GameData/CommNetLunaBridge` into `GameData`.
3. On the **server**, copy `Server/Plugins/CommNetLunaBridge.Server.dll` into `Plugins`.
4. Run the migration tool on a **copy** of your universe and review the output.

The [manual](docs/MANUAL.md) has the migration command, editor permissions, custom costs, diagnostics and uninstall steps. Client and server must run the same bridge version.

## Development

Requires the .NET 6 SDK. The core tests need no game files:

```powershell
dotnet run --project tests/Tests.csproj -c Release
dotnet build src/Migrate/Migrate.csproj -c Release
```

The full build needs your own KSP and Luna installations, because their assemblies are not redistributed:

```powershell
& .\build.ps1 -KspRoot 'D:\KSP-test' -LmpServerRoot 'D:\LMP-test'
```

<details>
<summary><b>Project structure</b></summary>

```
src/Client/     KSP plugin (net472)
src/Server/     Luna server plugin
src/Shared/     protocol, authority, topology and persistence
src/Migrate/    offline migration tool (net6.0)
tests/          core, plugin, ABI, JSON and KSP Mono checks
docs/           manual, coverage, test plan and technical report
```
</details>

## Validation

Results reported for 0.1.3 in the [technical report](docs/RELATORIO.md):

| Check | Result |
|---|---|
| Core and migration | 62 tests passed |
| Server plugin, with real Luna DLLs and synthetic clients | 24 passed |
| ABI bindings against the installed mods | 49 checked |
| JSON serialization | 18 passed |
| Serialization on KSP's Mono runtime | 16 passed |
| Two live KSP clients | **Not tested yet** |

## Known limitations

- Live multiplayer, map UI refresh, docking and reconnection still need validation inside the game.
- Stations can be edited, not created or deleted.
- Each client can have one pending operation at a time.
- All players need the same mods and the same station definitions.

## Credits and license

Code under [GPL-3.0](LICENSE). See [dependencies and licenses](docs/DEPENDENCIAS.md) and [how to contribute](CONTRIBUTING.md). Independent project, not affiliated with or endorsed by the authors of KSP, CommNet Constellation or Luna Multiplayer.
