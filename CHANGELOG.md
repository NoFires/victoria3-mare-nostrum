[English](CHANGELOG.md) | [简体中文](CHANGELOG_CN.md)

# Changelog — Mare Nostrum: Maritime Sovereignty

## [v0.1.5] - 2026-12-15

### Changed
- Rebalanced peacetime Home-Port Reserve deterrence: capped at 260 blue-water strength (down from 420), capped uncontested in-port control at 80% (a parked fleet can no longer maintain 100% control without ships at sea), and made reserve-only waters lose -10% control/month whenever a rival deploys at least 180 blue-water strength—forcing sovereigns to sortie.
- Expanded challenger mission recognition to include Port Bombardment and Armed Maritime Inspection (plus Protect Supply during war or active naval hostilities), and skipped the 1-month innocent-passage grace immediately during war or active Joint Naval Blockade hostilities.
- Enriched Sea Region panel and map-node hover tooltips with live monthly control delta, at-sea vs. Home-Port Reserve power breakdown, standoff streak tracking, and clear mission/range/exemption troubleshooting guidance.
- Refined Sea Region panel and Admiralty journal widget styling and localization.

### Fixed
- Prevented AI Show of Force from remotely adding +15% control to contested sea zones where the AI has no ships actually deployed at sea.
- Blocked the Challenge Sovereignty button when diplomatically exempt from the sea zone's owner (alliance, power bloc, defensive pact, or Freedom of Navigation / Escort Charter) with an explicit tooltip explaining why.

## [v0.1.4] - 2026-12-13

### Added
- Added a dedicated Maritime Sovereignty map mode with on-map sea-zone sovereignty badges (showing sovereign owners, active claims, contested waters, and unclaimed Primary Trade Arteries), activated automatically when opening the Admiralty journal and toggleable from the Map Modes menu or any Sea Region panel.
- Pinned the Admiralty Maritime Sovereignty journal entry to the Outliner by default.

### Changed
- Naval Great Powers now project their main battle fleets into home waters during peacetime rather than leaving home coasts to light detachments, while lighter squadrons continue patrolling overseas stations.
- Removed the Strait of Dover to avoid redundant strait congestion near the English Channel.
- Rebalanced Merchant Escort posture to grant +8% trade center throughput and +5% port throughput at a cost of 15 influence.
- Refined player-facing English and Chinese terminology across journals, events, and Sea Region cards.

### Fixed
- Fixed AI Freedom of Navigation contestation checks so rival naval powers proactively challenge foreign maritime claims.

## [v0.1.3] - 2026-12-13

### Changed
- Importing trade centers now pay tolls on goods passing through a tolled strait. Holding open sea zones no longer grants a separate monthly payment.
- Added the Strait of Dover for new campaigns. Existing saves retain their original straits. Rates are set by controllers of fortified shores.
- The budget and Admiralty ledger show estimated weekly toll income. A Maritime Escort Charter exempts its partner from the grantor’s tolls.
- Large AI navies using the Capital Fleet doctrine favor one main battle fleet with stronger wartime screening and assign transports to a support squadron.
- Losses to raiders in home waters raise interception and escort priorities for 31 days. Neutral patrols are less likely to draw reinforcements away from other missions.

## [v0.1.2] - 2026-12-13

### Changed
- Naval powers prioritize their capital coast and home waters while keeping fleets available for overseas power projection.
- In peacetime a ready fleet in port can defend one approach to the capital with 25% of its blue-water strength, up to 420. It cannot challenge foreign sovereignty from port.
- Fleet organization and patrol priorities now vary by naval doctrine.

## [v0.1.1] - 2026-12-12

### Added
- Countries under Naval Treaty Expanded isolation sanctions become vulnerable at sea: rivals gain FONOP opportunities against their sea lanes, and maritime treaty partners may boycott them. The Sea Region Sovereignty card shows a warning when this applies.
- Added an attaché fleet review option that lowers sea-zone tension.

### Changed
- The Lloyd's insurance boom event no longer fires for isolated countries.
- The `+1` Admiralty Capacity bonus for treaty compliance no longer applies to isolated countries.

## [v0.1.0] - 2026-12-12

### Added
- Initial public release of Mare Nostrum: Maritime Sovereignty for Victoria 3 (1.15.*), bringing dynamic full-map navigable sea-zone sovereignty across all 106 water state regions with dynamic 3-tier sea-lane valuation (Primary Trade Artery, Secondary Sea Lane, Frontier Waters).
- Ship-design weighted blue-water sea control scoring rewarding Capital Ships, Combat Cruisers, flagships, armor, durability, speed, detection/screening, and port endurance while blocking transport, supply, coastal, and destroyer/torpedo-boat spam.
- Imperial Owned & Contested Sea-Zone Ledger inside the Maritime Sovereignty journal featuring interactive map hover highlighting, one-click camera focus, and individual sea-zone relinquishment, paired with clean split sea-region panel actions (Proclaim High-Seas Sovereignty vs. Contest Foreign Sovereignty) with transparent pre-click thresholds and costs.
- Scheme A dual-layer maritime economy (peacetime trade dividends + stacking monthly Maritime Charter Dues with super-linear Admiralty Capacity overextension strain) plus optional high-risk Armed Maritime Inspection mission (ep2_content, zero overwrite of vanilla piracy/privateering).
- Innocent Passage grace, Freedom of Navigation (FONOP) counterplay, bespoke bilateral treaties (Mutual Freedom of Navigation Pact & Directed Maritime Escort Charter), and 14 bespoke Victorian diplomatic and flavor events (including Strategic Corridor Proclaimed, High-Seas Interception & Shot Across the Bow, and Submarine Menace Along Sovereign Arteries).
- Full zero-dependency soft compatibility with Iron & Steam: Naval Overhaul and Naval Treaty Expanded (arbitrary load order), including Naval Holiday double claim infamy, Submarine Protocol patrol/dues dividends, Council Isolation pariah penalties (-30% sea control, -2 capacity, -50% dues), and 100% bespoke Victorian event paintings, treaty/mission icons, and 1280x720 oil painting cover artwork.
