# rsg-bathing 3.1.0 - Technical Documentation

## Summary
Bathhouse script for RSG Framework servers. Players pay to bathe and scrub themselves, and can pay extra for a deluxe bath with a female or male helper. Payment and sessions are handled on the server.

| | |
|---|---|
| Version | 3.1.0 |
| Dependencies | rsg-core, rsg-wardrobe |
| Optional | rsg-hud (cleanliness and stress display) |
| Database tables | None |
| Exports | `IsBathingActive` (client, deprecated) |
| Commands | None |
| Interface | Game prompts, no NUI |

## Contents
1. [Installation](#1-installation)
2. [Architecture](#2-architecture)
3. [How it works](#3-how-it-works)
4. [Configuration](#4-configuration)
5. [Items and commands](#5-items-and-commands)
6. [Exports](#6-exports)
7. [Events and callbacks](#7-events-and-callbacks)
8. [Data and database](#8-data-and-database)
9. [Security](#9-security)
10. [Integration examples](#10-integration-examples)
11. [Localisation](#11-localisation)
12. [Server owner how-tos](#12-server-owner-how-tos)
13. [Troubleshooting](#13-troubleshooting)
14. [Known limitations](#14-known-limitations)

## 1. Installation
```cfg
ensure rsg-core
ensure rsg-wardrobe
ensure rsg-bathing
```
No items, images or database setup.

## 2. Architecture
| File | Side | Purpose |
|---|---|---|
| `fxmanifest.lua` | - | Manifest |
| `config.lua` | Shared | Settings |
| `client/client.lua` | Client | Prompts, anim scenes, camera, effects, speech |
| `client/structs.js` | Client | Native struct helper |
| `server/server.lua` | Server | Payment, sessions, undress/redress, cleanliness |
| `server/versionchecker.lua` | Server | GitHub version check |
| `locales/*.json` | Shared | Text |

## 3. How it works
1. At a tub, hold the bath prompt. The server checks distance, that the tub is free and takes cash.
2. The player is undressed, made invincible and can hold Scrub for each body part.
3. Before scrubbing starts, hold Female Helper (E) or Male Helper (G). The server takes cash and the chosen helper enters. Female uses the zone's `lady` model, male uses `guy`.
4. Get Out redresses the player, applies `Rewards`, cleans the character and frees the tub. With a helper present, the first Get Out sends the helper away.

One player per tub and one bath per player. Sessions are freed on exit or disconnect.

## 4. Configuration
| Option | Default | Description |
|---|---|---|
| `Config.NormalBathPrice` | `1` | Cash, standard bath |
| `Config.DeluxeBathPrice` | `5` | Cash, deluxe bath (same for either helper) |
| `Config.InteractDistance` | `1.0` | Client prompt range |
| `Config.ServerMaxDistance` | `3.0` | Server max distance when paying |
| `Config.ShowBlips` | `true` | Map blips |
| `Config.Effects` | table | `steam`, `foam` |
| `Config.Speech` | table | `enabled`, `chatInterval` (ms) |
| `Config.Rewards` | table | `regular` / `deluxe`: `refillCores`, `fortify`, `clearStress` |
| `Config.BathingZones` | table | Per town: `dict`, `rag`, `consumer`, `lady`, `guy`, `maidVoice`, `door`, optional `outro`, `steam` |
| `Config.BathingModes` | table | Scrub stages: `transition`, `scrub_freq`, `deluxe`, optional `hold_power` |
| `Config.Prompts` | table | `label`, `id`, optional `control`, `time` |

## 5. Items and commands
No items or commands. Keys are game prompts: deluxe female E (default prompt control), male G (`INPUT_INTERACT_OPTION1`), Scrub `INPUT_CONTEXT_X`, Get Out `INPUT_INTERACT_NEG`. The bath prompt uses E.

## 6. Exports
`IsBathingActive()` (client) returns the bathing state. Deprecated; use the state bag.
```lua
local bathing = exports['rsg-bathing']:IsBathingActive()
```

## 7. Events and callbacks
These events are internal; other resources should not call them. No callbacks.

| Event | Side | Arguments | Server checks |
|---|---|---|---|
| `rsg-bathing:server:canEnterBath` | server | `town` | Valid town, cooldown, distance, tub free, cash |
| `rsg-bathing:server:canEnterDeluxeBath` | server | `helper` | `'female'`/`'male'`, own session, once only, cooldown, distance, cash |
| `rsg-bathing:server:setBathAsFree` | server | - | Active session |
| `rsg-bathing:server:undressPlayer` | server | - | Active session |
| `rsg-bathing:server:dressPlayer` | server | - | Active session |
| `rsg-bathing:client:StartBath` | client | `town` | - |
| `rsg-bathing:client:StartDeluxeBath` | client | `town, helper` | - |
| `rsg-bathing:client:RestorePrompts` | client | - | - |
| `rsg-bathing:client:HideDeluxePrompt` | client | - | - |
| `rsg-bathing:client:ToggleInvincibility` | client | `state` | - |

## 8. Data and database
No tables. Sessions are in memory. On exit the server sets `cleanliness` metadata to 100, and `stress` to 0 when `clearStress` is on.

## 9. Security
Prices come from server config and the `RemoveMoney` result is checked. Paid requests are rate limited and distance checked. See Known limitations.

## 10. Integration examples
```lua
-- client: skip your own action while the player is bathing
if LocalPlayer.state.isBathingActive then return end
```

## 11. Localisation
en, de, el, es, fr, ja, nl, pl, pt-br, ro, ru, zh-cn, zh-tw. Set with `setr rsg:locale "en"`.

## 12. Server owner how-tos
- Change prices: `NormalBathPrice`, `DeluxeBathPrice`.
- Change a helper: edit `lady` or `guy` for that town.
- Change the male helper key: set `control` on the `DELUXE_MALE` prompt.

## 13. Troubleshooting
| Problem | Cause / fix |
|---|---|
| No bath prompt | Stand within `InteractDistance` of the tub |
| Deluxe prompts gone | They hide once you start scrubbing, or if you can't afford it |
| Player stays undressed | Check rsg-wardrobe is running |
| Male helper is silent | Voice lines only play for the `lady` model |

## 14. Known limitations
- The male helper has no voice lines and uses the maid's animations and the `Female` anim scene slot.
- `setBathAsFree` does not check the bath was finished, so a modified client can get the rewards early after paying.

## License
GPL-3.0-or-later. See [LICENSE](LICENSE).

Support: https://rexshack.tebex.store
