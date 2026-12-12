[English](README.md) | [简体中文](README_CN.md)

# Mare Nostrum: Maritime Sovereignty `[Early Demo v0.1.0]`

[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3854945281-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)
[![Victoria 3](https://img.shields.io/badge/Victoria%203-1.15.*-blue)](https://store.steampowered.com/app/529340)
[![Multiplayer](https://img.shields.io/badge/Multiplayer-Synchronized-brightgreen)](#version-info)

> **⚠️ Early Demo Notice (`v0.1.0`):** Initial playable release. Dynamic full-map sea-zone sovereignty, the interactive Imperial Sea-Zone Ledger, ship-design weighted blue-water control, Scheme A maritime economy, FONOP counterplay, bespoke Victorian artwork, and 3-mod soft compatibility are live and verified; long-campaign balance and flavor remain in active iteration. Feedback and collaboration are very welcome!

**Mare Nostrum: Maritime Sovereignty** is a standalone maritime sovereignty and blue-water sea-lane control expansion for **Victoria 3 (`1.15.*`)**. It elevates the peacetime and wartime strategic weight of ocean-going navies through dynamic global sea-zone claims, stacking maritime commerce dividends, Freedom of Navigation (FONOP) counterplay, and zero-dependency soft integration with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** and **[Naval Treaty Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)**.

**Load Order:** Compatible with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**, **[Naval Treaty Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)**, and UI mods such as Gora UI+ in any load order.

---

## Open-Source Collaboration — Join Us on GitHub!

This project is open source on GitHub — **players and modders are warmly invited to collaborate** on balance tuning, observer tests, events/UI polish, or compatibility patches:

- **GitHub Repository**: <https://github.com/NoFires/victoria3-mare-nostrum>
- Feel free to open an **Issue**, balance discussion, or **Pull Request**!

---

## Compatibility Notes

- Uses isolated namespaces (`mnms_*`), a single surgical observer-safe widget hook in `gui/sea_region_panel.gui`, and additive `fleet_compositions`-only AI strategy tuning.
- **Zero overwrite** of vanilla piracy/privateering missions, `custom_tooltip.gui`, `ship_designer_popup.gui`, or `right_click_menu.gui`.
- Full zero-dependency soft compatibility with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** and **[Naval Treaty Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)** in any load order.

---

## Current Features (`v0.1.0`)

### Dynamic Full-Map Sea Sovereignty & Imperial Sea-Zone Ledger
- Dynamically iterates all 106 navigable water state regions (map-mod safe) via an active-set monthly engine, classifying sea corridors into **3 dynamic tiers** (**Primary Trade Artery** / **Secondary Sea Lane** / **Frontier Waters**) based on bordering ports and active maritime trade.
- Features an interactive **Imperial Owned & Contested Sea-Zone Ledger** inside the Maritime Sovereignty journal displaying tier stars, sea names, rival flags, and color-coded control percentages, with map hover highlighting, one-click camera focus, and individual sea-zone relinquishment.
- Cleanly splits sea-region panel actions into **Proclaim High-Seas Sovereignty** (unclaimed waters) and **Contest Foreign Sovereignty** (claimed corridors) with transparent pre-click fleet power thresholds, infamy, relations, and friction readouts.

### Ship-Design Weighted Blue-Water Control & 3-Tier Decay
- Rewards armored, durable, heavily armed **Capital Ships**, fast long-range **Combat Cruisers**, flagships, fleet detection/screening, and in-range endurance while excluding transports, supply ships, coastal monitors, and submarines and heavily discounting destroyers/torpedo boats to prevent cheap-hull spam.
- **3-tier leave-region decay**: 2-month repair grace period, slower decay near owned Naval Logistics Centers or Coastal Fortifications, steady open-ocean decay, and rapid rival takeover when contested by a superior blue-water squadron.

### Dual-Layer Maritime Economy & Admiralty Capacity
- **Peacetime Commercial Layer (no DLC lock, no piracy UI pollution)**: Controlling sea-lane networks grants trade advantage, port/trade-center throughput, naval prestige, and stacking monthly **Maritime Charter Dues** (scaling across 3+/5+ linked zones and eras), balanced by super-linear **Admiralty Capacity** overextension strain.
- **Optional Armed Maritime Inspection (`ep2_content`)**: Adds a standalone commander-required aggressive patrol mission (with bespoke icon, 30-day boundary warning, and international censure events) without overwriting vanilla piracy/privateering.

### Innocent Passage, FONOP Counterplay & Victorian Maritime Diplomacy
- Includes 1-month Innocent Passage grace, sustained defiant foreign warships diluting control and dues in real time, and escalating FONOP standoffs.
- Adds two bespoke bilateral maritime treaties (**Mutual Freedom of Navigation Pact** and **Directed Maritime Escort Charter** with bespoke icons) plus **14 Victorian diplomatic and flavor events** — including *Strategic Corridor Proclaimed*, *High-Seas Warship Interception & Shot Across the Bow*, and *Submarine Menace Along Sovereign Arteries* — all illustrated with 100% bespoke Victorian oil paintings.

### 3-Mod Strategic Synergy
- **With [Naval Treaty Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)**: Compliant treaty signatories gain `+1` Admiralty Capacity and up to `+35` Conference voting clout; enforcing Naval Holidays doubles new-claim infamy; Submarine Protocols boost sea control (`+6%`) and Charter Dues (`+10%`); Council Isolation Sanctions hammer pariahs with `-30%` sea control, `-2` Admiralty Capacity, and `-50%` Charter Dues.
- **With [Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**: Active Naval Arms Races boost blue-water projection (`+10%`), securing primary arteries sustains wartime fleet morale and unlocks Tier 2–3 Oceanic/Thalassocracy hegemony, and Wireless Hydrography refits bolster sea-lane reconnaissance.

---

## Version Info

- **Current Version**: `v0.1.0` (Early Demo)
- **Supported Languages**: English, 简体中文 (Full bilingual localization)
- **Multiplayer**: Fully `multiplayer_synchronized = true`
- **Game Version**: Victoria 3 **`1.15.*`** (updated for `1.15.3`)
- **Steam Workshop**: <https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281>
- **GitHub Repository**: <https://github.com/NoFires/victoria3-mare-nostrum>
