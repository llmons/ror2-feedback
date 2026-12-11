# Risk of Rain 2 mod feedback

Issue tracker for the Risk of Rain 2 mods by **llmons**. This repository intentionally contains no
source code — it only collects bug reports and feature requests.

## Mods

| Mod | What it does | Download |
| --- | --- | --- |
| **BB — Better Bazaar** | Lunar Seer pings show the destination map, lunar spending is free on the host (Bazaar, Newt Altars, Lunar Pods), and every possible Newt Altar location is marked | [llmons-bb](https://thunderstore.io/c/riskofrain2/p/llmons/bb/) |
| **PNP — Ping and Pickup** | Permanent local pings for loot, host-side press-to-pickup, and a guard against handing equipment that has no effect on an Equipment Drone | [llmons-pnp](https://thunderstore.io/c/riskofrain2/p/llmons/pnp/) |
| **qol** | Automatic Meditate for Seeker, automatic perfect reload for Railgunner, automatic Retool for MUL-T | [llmons-qol](https://thunderstore.io/c/riskofrain2/p/llmons/qol/) |

All three only need [BepInExPack](https://thunderstore.io/c/riskofrain2/p/bbepis/BepInExPack/).
[Risk of Options](https://thunderstore.io/c/riskofrain2/p/Rune580/Risk_Of_Options/) is optional and
only adds an in-game settings page. Each Thunderstore page documents every setting and its default.

## Before opening an issue

- Update to the latest version. The version is shown on the Thunderstore page and in your mod manager.
- Reproduce with only BepInExPack and the mod installed, if you can.
- Check whether an existing issue already describes the same problem.
- Keep `BepInEx/LogOutput.log` — most reports cannot be diagnosed without it.

## What to include

| Field | Why it matters |
| --- | --- |
| Mod and version | Three mods share this tracker, and their versions advance independently |
| Game version and DLC | Some features only exist with *Seekers of the Storm* or *Survivors of the Void* |
| Host or client | Free lunar prices, press-to-pickup and the Equipment Drone guard are decided by the host; pings, markers and the qol automation run on your own client |
| Other mods | Mod conflicts are the most common cause of "it stopped working" |
| Steps to reproduce | A problem that cannot be reproduced cannot be fixed |

Multiplayer bugs need **two logs**: the host's and one client's.

## How to get a log

- **r2modman / Thunderstore Mod Manager**: Settings → Debug → *Copy LogOutput contents to clipboard*. Or open the profile folder and copy `BepInEx/LogOutput.log`.
- **Manual install**: `BepInEx/LogOutput.log` in the game folder, next to `RiskOfRain2.exe`.
- Attach the file to the issue, or paste its text into the log field.

The log is overwritten on every launch, so grab it before starting the game again.

## Check the mod is loaded

Search the log for `Ror2Bb`, `Ror2Pnp` or `Ror2Qol`. Each plugin logs a line when it starts. If the
name is missing, the DLL is in the wrong folder or BepInEx failed to load it.

## What this tracker is not

- Not a download page: use the Thunderstore links above or your mod manager.
- Not a place for game bugs: report those to the game's own channels.
- Not for issues caused by other mods. If the problem disappears with only BepInExPack and this mod
  installed, it belongs here; otherwise the other mod's author is the right contact.
