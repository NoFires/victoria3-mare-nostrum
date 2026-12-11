# Mare Nostrum: Maritime Sovereignty `[v0.1.0]`

A standalone **Victoria 3 (`1.15.*`)** companion mod that elevates the peacetime and wartime strategic importance of blue-water navies through dynamic global sea-zone sovereignty, multi-node maritime commerce dividends, Freedom of Navigation (FONOP) counterplay, and zero-dependency soft integration with **Iron & Steam: Naval Overhaul** and **Naval Treaty Expanded**.

## Key Features
- **Dynamic Full-Map Navigable Sea Sovereignty**: Iterates all navigable water `state_region` scopes dynamically (map-mod safe) using an active-set monthly engine and dynamic 3-tier sea-lane valuation (Primary Trade Artery / Secondary Sea Lane / Frontier Waters).
- **Ship-Design Weighted Blue-Water Control**: Rewards armored, durable, heavily armed Capital Ships, fast long-range Combat Cruisers, flagships, fleet detection/screening, and in-range endurance while blocking transport/supply/coastal/DD-TB spam.
- **3-Tier Leave-Region Decay & Super-Linear Capacity**: 2-month repair grace period, slower decay near owned Naval Logistics Centers or Coastal Fortifications, faster open-ocean decay, rapid takeover by dominant rivals, and super-linear overextension strain above Admiralty capacity.
- **Scheme A Dual-Layer Economy**: Clean peacetime maritime dividends + stacking monthly charter dues (no DLC lock, no piracy UI pollution) plus an optional high-risk Armed Maritime Inspection mission (`ep2_content`) that preserves vanilla piracy/privateering untouched.
- **Innocent Passage & FONOP Deterrence**: 1-month silent passage grace, sustained defiant warships diluting control/revenue in real time, long-cooldown crisis events, Freedom of Navigation & Maritime Escort Charter treaties, and 10 Victorian diplomatic/flavor events.
- **Minimal Compatibility Footprint**: Single surgical hook in `gui/sea_region_panel.gui` (strictly observer-safe), `fleet_compositions`-only AI strategy tuning, full `multiplayer_synchronized = true`, and bilingual EN/ZH localization.
