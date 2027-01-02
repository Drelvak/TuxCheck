# Changelog

## v0.1.54 (2027-01-02)

v0.1.54: poe.ninja prices for currency and exchange rates, like Exiled Exchange 2

## v0.1.53 (2027-01-02)

v0.1.53: exchange-rate lookup never delays or fails a price check

## v0.1.52 (2027-01-02)

v0.1.52: use the trade site's published limits in full, like Exiled Exchange 2

## v0.1.51 (2027-01-02)

v0.1.51: wait and search by itself (up to 3 minutes, with a countdown) instead of asking to try again

## v0.1.50 (2027-01-02)

v0.1.50: remember the simpler search level for a day, so a check is accepted first time (2 requests, not 4)

## v0.1.49 (2027-01-02)

v0.1.49: rune sockets and quality above 20 as rows, like EE2 (Exceptional items)

## v0.1.48 (2027-01-02)

v0.1.48: strip Superior/Exceptional like EE2, never send an unknown base type

## v0.1.47 (2027-01-02)

v0.1.47: on 'too complex', step down to plain stats, then without computed property rows; remember the level

## v0.1.46 (2027-01-02)

v0.1.46: when the trade site calls a search too complex, retry once with total (pseudo) rows as plain stats

## v0.1.45 (2026-12-31)

v0.1.45: no 'too complex' with two implicit rows or on normal items; small whole numbers kept exact

## v0.1.44 (2026-12-30)

Data update from Exiled Exchange 2 v1.0.105

## v0.1.43 (2026-12-28)

v0.1.43: tablets use exact uses remaining, numberless mods searched as present, 5-minute result reuse like EE2

## v0.1.42 (2026-12-28)

v0.1.42: search automatically again while more than 3 searches are left

## v0.1.41 (2026-12-28)

v0.1.41: items with stat rows open without a search (press Search), wait messages count down

## v0.1.40 (2026-12-28)

v0.1.40: clear the clipboard before copying, like EE2, so an old item is never priced

## v0.1.39 (2026-12-28)

v0.1.39: total cap 20 trade requests per 5 minutes (logged-out blocks came at ~24-28)

## v0.1.38 (2026-12-28)

v0.1.38: keep the trade site's own cookies like EE2's session, add a 40-per-5-minutes total cap

## v0.1.37 (2026-12-28)

v0.1.37: cap all trade requests at 12 a minute (GGG has an unpublished limit), 4 s between searches, count GGG's extra hits as recent like EE2

## v0.1.36 (2026-12-28)

v0.1.36: waystone tier read from the base name too, like EE2, so it's always searched

## v0.1.35 (2026-12-28)

v0.1.35: implicit and explicit copies of a stat are separate rows again, like EE2 (the sum couldn't be searched)

## v0.1.34 (2026-12-26)

v0.1.34: EE2 stat matching ported (fixed numbers, multi-line, desecrated, advanced wordings); unmatched lines shown; full stat-list release check

## v0.1.33 (2026-12-26)

v0.1.33: switching Rarity to Normal unticks mod rows (restored when switching back)

## v0.1.32 (2026-12-26)

v0.1.32: fresher results (1 min reuse, shows age), 'Any' ranked by live exchange rates, rows for normal bases

## v0.1.31 (2026-12-26)

v0.1.31: EE2 parity: tablets' two-line mods, open prefix/suffix slot filter, waystone property filters, 8-mod waystones, option stats (Legacy of Gold etc.)

## v0.1.30 (2026-12-20)

v0.1.30: list mods without a number (Sand Disks Vampiric, Grants Skill, Intimidate on Kill)

## v0.1.29 (2026-12-20)

Currency with no instant-buyout listings falls back to the exchange offers

## v0.1.28 (2026-12-20)

Charms/flasks: the base's own effect (e.g. +18% Chaos Resistance) is no longer treated as a mod

## v0.1.27 (2026-12-20)

Fix 'Query is too complex': no weighted-sum groups; normal mods search as plain filters, implicit stats use EE2's count group

## v0.1.26 (2026-12-20)

Fix 'Query is too complex': search each stat only in implicit, explicit and the item's own sources

## v0.1.25 (2026-12-19)

Unidentified uniques: pick the one it looks like from icon tiles, then price it

## v0.1.24 (2026-12-19)

Every item, currency included, uses the instant-buyout search

## v0.1.23 (2026-12-19)

Wombgifts use the normal instant-buyout search with a price estimate instead of the bulk exchange

## v0.1.22 (2026-12-19)

A stat from several sources (implicit, explicit, rune, desecrated...) is one row and is searched as one total

## v0.1.21 (2026-12-19)

Implicit stats (e.g. ring accuracy) now match the stat whether it's implicit or explicit

## v0.1.20 (2026-12-18)

Remove the number pad; click a box to clear it or restore its value

## v0.1.19 (2026-12-18)

Data update from Exiled Exchange 2 v1.0.104

## v0.1.18 (2026-12-17)

Rarity starts at the checked item's own rarity

## v0.1.17 (2026-12-16)

Cleaner popup: Rarity and Type are one-click choices under the item name, and "Priced in" is a row of text choices above the price list. Search again and Open trade are the only gold buttons.

## v0.1.16 (2026-12-16)

Updated item and mod data from Exiled Exchange 2 v1.0.101. Traps are now searched as weapons. The tray menu tells you when a newer version is available.

## v0.1.15 (2026-12-16)

Changes since v0.1.11:
- Uniques now start with every stat unticked, so the first search is by name only (cheapest copies first).
- New Rarity (Any/Normal/Magic/Rare) and Type (this type / whole class) dropdowns for rare and magic items. Waystones get the Rarity dropdown, and their tier is now an adjustable row.
- Tablets search by their exact base type, like Exiled Exchange 2.
- Fixed needless "waiting 3s" pauses that could cancel a price check.
- The popup closes faster after the mouse leaves the item or popup.
- Stability for long sessions: the hotkey reconnects after sleep or a KDE restart, memory no longer creeps up, and crashes are logged to ~/.cache/tuxcheck/tuxcheck.log with an automatic restart.

## v0.1.11 (2026-12-14)

The popup now closes quickly when you move the mouse away from the item.

## v0.1.10 (2026-12-14)

Clicking anywhere outside the popup now closes it right away.

## v0.1.9 (2026-12-13)

The version number now shows in the tray icon's right-click menu and its hover tooltip.

## v0.1.8 (2026-12-13)

Picking a new currency now shows feedback right away, and the re-search starts sooner.

## v0.1.7 (2026-12-13)

The currency switcher is now a single dropdown instead of a row of buttons.

## v0.1.6 (2026-12-13)

Adds a currency switcher: show prices in a different currency, for example chaos instead of chance orbs.

## v0.1.5 (2026-12-13)

Adds an estimated price above the listings, similar to Exiled Exchange 2.

## v0.1.4 (2026-12-13)

Only one copy runs at a time: launching TuxCheck again closes the old copy.
