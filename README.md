[English](README.md) | [简体中文](README_CN.md)

# Mare Nostrum: Maritime Sovereignty `[Early Demo v0.1.4]`

[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3854945281-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)
[![Victoria 3](https://img.shields.io/badge/Victoria%203-1.15.*-blue)](https://store.steampowered.com/app/529340)
[![Multiplayer](https://img.shields.io/badge/Multiplayer-Synchronized-brightgreen)](#version-info)

> **⚠️ Early Demo Notice (`v0.1.4`):** Currently in early playable demo stage. Core sea-zone sovereignty, the Maritime Sovereignty map mode, blue-water control, commerce dividends, and maritime events are playable, while long-campaign balance and additional events remain in progress. Feedback and bug reports are welcome.

**Mare Nostrum: Maritime Sovereignty** is a maritime sovereignty and sea-lane control mod for **Victoria 3 (`1.15.*`)**. It allows nations to deploy blue-water fleets to claim and hold sea zones in both peacetime and war, collect trade and passage dividends, and contest rival claims on the high seas.

**Load Order:** Standalone and compatible with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**, **[Naval Treaty Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)**, and UI mods such as Gora UI+ in any load order.

---

## Open Source & Feedback

- **GitHub Repository**: <https://github.com/NoFires/victoria3-mare-nostrum>
- Issues, balance feedback, and Pull Requests are welcome.

---

## Compatibility

- Uses isolated namespaces (`mnms_*`), hooks sovereignty widgets into `gui/sea_region_panel.gui` and `gui/map_markers.gui`, and adds fleet composition weights to AI strategies.
- Does not overwrite vanilla piracy/privateering missions, `custom_tooltip.gui`, `ship_designer_popup.gui`, or `right_click_menu.gui`; compatible with map mods and most UI mods.
- No hard dependencies on **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** or **[Naval Treaty Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)**; cross-mod interactions activate automatically when loaded together.

---

## Current Features (`v0.1.4`)

### Sea-Zone Sovereignty & Imperial Sea-Zone Ledger
- Naval Great Powers project their main battle fleets into home waters in peacetime while keeping lighter squadrons on overseas stations, and rivals proactively contest foreign claims with Freedom of Navigation patrols.
- Large AI navies using the Capital Fleet doctrine favor one main battle fleet with stronger wartime screening and assign transports to a support squadron. Losses to raiders in home waters raise interception and escort priorities for 31 days.
- Covers all navigable water regions on the map (compatible with map mods), classifying sea zones dynamically into three tiers (**Primary Trade Artery**, **Secondary Sea Lane**, and **Frontier Waters**) based on neighboring ports and maritime trade volume.
- Includes a dedicated **Maritime Sovereignty map mode** (with on-map sea-zone badges, auto-highlighted from the Outliner-pinned Admiralty journal and toggleable on any Sea Region panel) and an **Owned & Contested Sea-Zone Ledger** showing tier stars, contesting rivals, and control percentages with hover highlighting, camera focus, and individual zone relinquishment.
- Splits sea-region actions into **Proclaim High-Seas Sovereignty** (unclaimed waters) and **Contest Foreign Sovereignty** (claimed zones), displaying fleet thresholds, infamy, relation hits, and tension costs upfront.

### Blue-Water Control Weighting & Decay
- Control score relies primarily on **Capital Ships** and **Combat Cruisers**, factoring in armor, hull durability, armament cost, cruiser speed, flagship bonuses, fleet detection/screening, and range from home ports. Troopships, supply ships, coastal monitors, and submarines cannot claim open seas, and destroyers/torpedo boats carry low weight.
- Control decays based on fleet presence and nearby infrastructure: returning to port grants a 2-month repair grace period, zones near owned Naval Logistics Centers or Coastal Fortifications decay slowly, unsupported open-ocean zones decay steadily, and zones contested by stronger rival fleets change hands faster.

### Maritime Dividends, Admiralty Capacity & Armed Inspection
- **Peacetime Commercial Layer (no DLC required)**: Controlling sea zones grants trade advantage, port and trade center throughput (enhanced by **Merchant Escort** posture: `+8%` trade center throughput, `+5%` port throughput, `-15` influence), and naval prestige. Expanding past **Admiralty Capacity** increases diplomatic influence and naval supply strain.
- **Strait tolls**: Importing trade centers pay on goods passing through a tolled strait. Fortified shore controllers set rates on the strait panel. The budget and Admiralty ledger show estimated weekly receipts. A Maritime Escort Charter exempts the partner from the grantor’s tolls.
- **Armed Maritime Inspection (optional, requires *The Great Wave* DLC)**: Standalone admiral-led naval mission that leaves vanilla privateering intact. Under Armed Inspection posture, fleets inspect non-allied shipping in sovereign waters at the cost of diplomatic resentment, escort interception risk, and international protest events if crossing into foreign or unclaimed waters.

### Innocent Passage, High-Seas Standoffs & Maritime Diplomacy
- Foreign warships passing through receive a 1-month Innocent Passage grace period; sustained presence lowers control and trade benefits while raising tension toward standoff events.
- Adds two bilateral treaties (**Mutual Freedom of Navigation Pact** and **Directed Maritime Escort Charter**) plus **14 illustrated diplomatic and flavor events** covering strategic corridor claims, high-seas interceptions, and late-game submarine raiding crises.

### Mod Synergy
- **With [Naval Treaty Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)**: Compliant signatories gain `+1` Admiralty Capacity and up to `+35` Conference voting weight; claiming new zones during a Naval Holiday doubles infamy; Submarine Protocols grant `+6%` sea control. Council Isolation Sanctions impose `-30%` sea control and `-2` Admiralty Capacity.
- **With [Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**: Active Naval Arms Races add `+10%` blue-water projection, holding primary arteries sustains wartime fleet morale and unlocks Tier 2–3 oceanic hegemony bonuses, and the **Wireless Hydrography** refit improves sea-lane spotting.

---

## Version Info

- **Current Version**: `v0.1.4` (Early Demo)
- **Supported Languages**: English, 简体中文
- **Multiplayer**: Synchronized
- **Game Version**: Victoria 3 **`1.15.*`** (updated for `1.15.3`)
- **Steam Workshop**: <https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281>
- **GitHub Repository**: <https://github.com/NoFires/victoria3-mare-nostrum>
