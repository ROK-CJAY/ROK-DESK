# Changelog

All notable changes to **ROK Desk** are listed here.

The project follows [Semantic Versioning](https://semver.org/). Desktop installers attach to the matching GitHub [release](https://github.com/ROK-CJAY/ROK-DESK/releases).

## v1.5.2-preview-v15 — 2026-12-07

### Fixed

- Losers players show (L) after their name on every FGC overlay, and a re-import keeps manual Losers ticks.
- Production follows the start.gg stream set about every 15 seconds, picking the right set for that stream and backing off when start.gg rate-limits it.
- Sending a set to a stream marks only that stream's card as occupied.
- Skin and stage downloads follow each asset pack's own file names and skin list, so skins no longer come up blank; downloaded files are checked and kept in an fgc-assets folder in the desktop app's data folder, beside the database.
- Best-of is never reset by an import: a best-of saved by Tournament control wins, otherwise the set keeps its value, and a new set carries over the previous set's best-of.

## v1.5.2-preview-v14 — 2026-11-07

### Fixed

- Windows uses a keyboard hook when the system refuses the FGC score hotkeys, so Ctrl+F1 still changes the score.

## v1.5.2-preview-v13 — 2026-11-07

### Fixed

- FGC score hotkeys are registered by the desktop app, so Ctrl+F1 and the other score keys work even when the desk is in the background.

## v1.5.2-preview-v12 — 2026-11-07

### Fixed

- FGC hotkeys work while a field is focused. Ctrl+F1 raises team 1, Ctrl+F2 lowers it, and Ctrl+F3 / Ctrl+F4 do the same for team 2.
- Right-click opens Cut, Copy, Paste, and Select All on the installed desk.

## v1.5.2-preview-v11 — 2026-11-06

### Fixed

- Skin icons show as soon as the file arrives instead of staying blank until a redraw finishes. Skin art is also pulled from a host that actually serves the large Smash pack.

## v1.5.2-preview-v10 — 2026-11-06

### Changed

- Caster handle bars stay visible even when a commentator has no Twitter handle.

## v1.5.2-preview-v9 — 2026-11-06

### Added

- SSI and ROK caster overlays, including the remote caster layout, with opaque backgrounds.
- PlayVS and ROK sections on the caster plates.

### Changed

- Versus SSI moves the Guard badge under the gameplay so it clears the phase chip and the sponsor plate.
- Caster handles keep the X icon clear of the slanted plate edge.

## v1.5.2-preview-v8 — 2026-11-05

### Changed

- Overlay links no longer include the event lane id. A browser source stays on its scoreboard (`main`, `stream-2`, `stream-3`) and follows whatever is live there, including old links that still have `lane=` in them.

## v1.5.2-preview-v7 — 2026-11-04

### Changed

- Commentators ROK keeps caster names on one line and shrinks them to fill the name plate.

## v1.5.2-preview-v6 — 2026-11-04

### Changed

- Commentators ROK no longer rotates a partner block. The name and handle use the full plate.
- Versus SSI uses the official PlayVS SSI logo, with space between Presented By and the Guard badge.

## v1.5.2-preview-v5 — 2026-11-04

### Added

- Scoreboard SSI and Versus SSI overlays for the PlayVS Sunshine State Invitational.

## v1.5.2-preview-v4 — 2026-11-04

### Fixed

- Commentators ROK keeps a long name readable. It uses two lines in the name plate instead of shrinking to one tiny line. A short name stays on one line.

## v1.5.2-preview-v3 — 2026-11-04

### Fixed

- Asset download is back to the 1.5.1 Tournament Stream Helper path. A saved Cloudflare host is ignored, so Smash and the other games load their character lists again.

## v1.5.2-preview-v2 — 2026-11-04

### Fixed

- Asset download uses Tournament Stream Helper again. A saved `assets.rokdesk.app` host is ignored. Download saves the character list, skin pictures, and stage icons.

## v1.5.2-preview — 2026-11-04

Preview only. It does not replace the current installer.

### Added

- **Scoreboard ROK** — the gameplay scoreboard as editable layers: slanted name cards, character tokens, games-won pips, a slide-in, a score pulse, and rotating partners. It fits a 1920×1080 stage to the window.
- **Versus ROK** — the head-to-head split camera layout, using the same scoreboard data. Round and phase sit on the center line, and the partner line splits around the logo.
- **Commentators ROK** — a two-commentator lower third.
- Country and state chips draw flag images, with the text code as a fallback.

## v1.5.0 — 2026-10-26

### Added

- **FGC desk** — Home opens into TCG/VGC or FGC. FGC Production is the stream desk. FGC Tournament is the start.gg organizer desk.
- **start.gg login** — a TO signs in with their own account. The app secret stays on the server. Upcoming events they can run are listed by date.
- **TO desk** — the bracket, stations under it, call a set to a station or a stream, call and start clocks, report the score, DQ, characters, and the stage. The bracket refreshes while the event is live.
- **Production** — import a start.gg event or type a set in. Player list, bracket tree, and a scoreboard with team names, a losers mark, and characters. The last character and skin stay with that start.gg profile.
- **Rulesets** — start.gg presets for the game that is loaded. Stage strike follows the match on the scoreboard: rock-paper-scissors, bans, report the game, counterpicks, then send a finished best-of to start.gg.
- **Overlays** — TSH scoreboards, versus, bracket, and top 8, plus a layer editor that can import a PSD. Each layout has a browser-source link for OBS or vMix.

### Fixed

- The bracket graphic draws on the first load instead of staying blank.
- TSH overlays get the ruleset, stage icons, recent sets, commentary, and bracket rounds they were waiting on. Stage art uses the asset address instead of a relative path. The Ultimate bracket draws losers rounds instead of hiding them behind a broken class name.

### Changed

- The overlay editor is its own tab under Overlays. Custom overlay stays in the dropdown under Custom.
- Fonts are one name per family, with Bold and Italic buttons. The list includes the usual Windows, Mac, and Linux families. Bebas Neue ships with the app.
- A rectangle, circle, or triangle can show a picture, a character icon, or the selected skin.
- Dragging a side or corner snaps to other objects. The layers list scrolls on its own. The preview is square, on a checkerboard.

## v1.4.8 — 2026-10-21

### Added

- **Lorcana Play Hub** — Tournament can link a public Ravensburger Play Hub event. It loads players, pairings, and standings and starts the event. Update pulls the next round and results. Stop ends the link and marks the tournament complete.
- **Lorcana inks** — a deck can use any number of inks, including all six. The play layout, versus screen, and tablets show the full set.
- **Top decks** — Lorcana cards can pick inks. Those inkwells show on the graphic.

## v1.4.7 — 2026-10-20

### Added

- **Miami Vice** — the cyan and pink stream-color layouts. Lorcana, One Piece, PTCG, and VGC can use it on the play layout. Hold slates can use it too. The name replaces Play · Stream colors.
- **PTCG and VGC versus** — the existing versus screen stays the default. Versus theme can switch that screen to Miami Vice without changing the play layout. The VGC Miami Vice versus keeps the VGC frame: cameras, teams, and name plates, on the city art.
- **Lorcana player tablet** — side by side or stacked, with a head-to-head seat. The shared bar can sit on the side, or on the top and bottom. Lore is one 1–20–1 track. Your seat counts left to right. The other seat counts right to left. Player 1 is red and Player 2 is blue.
- **Versus** — Lorcana, Magic constructed, and One Piece share the city frame. Cyan and pink cameras, deck name under the player, inks or mana, and the record on a black bar.
- **Lorcana lookup** — Live is Core Constructed. A card reprinted into a legal set stays live, including the older printing. All printings is every card, including rotated ones.
- **One Piece lookup** — Live / Full catalog. Live is current Standard (blocks 2–5, official exceptions, no banned cards). Full catalog is every English card.
- **Magic constructed** — Vintage is a format. Each format uses its own banlist. Restricted cards stay in the list and are marked.
- **Magic play layout** — Constructed feature frame. Life bars top and bottom, cameras and a featured card on the left, table clear in the middle.
- **Magic stream layout** — Full-frame stream graphic from the ROK setup. City art, table window, side cameras and cards, sponsors, and the ROK mark.
- **Magic UG layout** — Side rails with a camera, life, and a card each. Names across the top. Round clock over the table. Center mark is the ROK logo and ROK Gaming Lounge.

### Fixed

- **PTCG play layout** — a long player name uses the full rail. Prize icons sit with the record and the game count.

## v1.4.6 — 2026-10-18

### Added

- **One Piece lookup** — card art no longer falls through to a Pokémon card back. Starter and set codes were being treated as Pokémon ids.
- **Home** — shorter start page. The tablet list only shows surfaces that game actually has. Player Extended is Lorcana only.
- **Tournament** — game tabs match Production. PTCG, VGC, and Magic keep their sub-tabs.
- **Top decks** — each player can show a place. The show title is used, and the format is no longer printed on the left. The corner mark reads ROK Gaming Lounge.
- **Lorcana** — player and judge tablets keep a match log. Every lore change is stored with the time and the new total until the match is reset.
- **Tablets** — Light or Dark sits next to How to. The choice is remembered on that tablet. The desk and overlays stay dark.
- **Commander player tablet** — commander damage is a four-seat map. Your seat says ME. The others show that player's damage. Tap a seat to change it.

### Fixed

- **One Piece** — Show P1 / Show P2 on the stream well uses the One Piece card. A saved catalog no longer falls through to a Pokémon card back.
- **Desktop updates** — a packaged Windows installer, Mac disk image, or Linux AppImage checks GitHub on launch and every few hours, downloads the newer build in the background, and applies it on restart. Portable Windows builds still open the release page.

## v1.4.5 — 2026-10-07

### Added

- **Venue keys** — each store creates its own key on Tournament → Public sign-up. A code belongs to the key that opened it. Another store cannot pull or close that list. ROK’s existing pull secret still owns the codes it already opened.
- **Head to head** — player pads other than Commander can flip Player 2, and can stack the two seats or keep them side by side. The two switches are separate. The choice is remembered on that tablet.
- **Commander player tablet** — each seat uses that commander’s art as a dark background, the same wash as the overlay. A partner splits the art. Tap Cmd to track damage from each other player. Total is the most from any one of them. That damage also lowers life. Gaining life does not lower it.

## v1.4.4-beta — 2026-10-07

### Added

- **Top decks** — a full-frame graphic for every title except VGC. Type how many decks to show, then the name, deck, and two cards. A blank name or deck uses the standings. Each game keeps its own list.
- **Commander plates** — the scorebug card uses that commander’s art as a dark background. A partner splits the art. Color identity sits under the life total, two icons high.

### Changed

- **Lorcana self-run tablet** — card lookup is off this pad. Names, inks, lore, games, and the clock fit a short tablet. Card search stays on the judge tablet.

## v1.4.3-beta — 2026-10-05

### Added

- **Public sign-up** — Tournament Organizer can open an event code on the public host. Players use `/join/CODE`. The desk pulls those entrants in, and can close the form without losing them. Set `DATABASE_URL`, `SIGNUP_PULL_SECRET`, and `ROK_PUBLIC_HOST=1` on that host so the rest of the desk stays closed.

### Changed

- **VGC formats** — Regulation I and Regulation H are removed. Regulation M-C, Bo1 Swiss, and Pre-release stay.

### Fixed

- **Public sign-up codes** — each game keeps its own code. Opening sign-up for a second game no longer reuses the first game’s link.
- **TOM folder watch** — a reports folder that holds more than one event no longer imports every player saved in TOM. Auto uses the newest tournament. Pick another event in **Tournament in that folder**. Players who are not in that report are removed from the desk.
- **PTCG signup search** — the deck builder searches the live card API first, with the downloaded catalog as fallback. A Catalog / API switch flips that order. A card’s own image is used instead of a guessed card back.
- **Phone dropdowns** — choosing a native select or a catalog menu no longer jumps the page back to the top.

## v1.4.2-beta — 2026-10-04

### Changed

- **VGC abilities** — the ability picker is the full main-series list (313), including Reckless, Tangled Feet, and Protean. It is searchable on the sign-up sheet and the team editor.

## v1.4.1-beta — 2026-10-04

VGC sign-up sheet for Regulation M-C.

### Changed

- **VGC signup** — species list is Regulation M-C (Champions, the current ruleset). Mega formes are not selectable. Mega Stones stay in the held-item list, with Leek and Normal Gem added. Rotom, Meowstic, Lycanroc, Toxtricity, Indeedee, Basculegion, and Maushold keep the form that changes the sheet. Maushold can be Family of Three or Family of Four. Type 1 and Type 2 show for the selected Pokémon and cannot be edited. Sign-up needs at least 4 Pokémon. Floette Eternal uses the Eternal Flower artwork, not regular Floette.

## v1.4.0-beta — 2026-10-04

End-of-match procedure, overtime clocks, and caster Twitter.

### Added

- **One Piece overtime** — a separate 5:00 clock. The active player starts as turn 0. The game ends after turn 3 or when that clock hits 0:00, whichever comes first. Shown on the desk, the OP judge tablet, and the play overlay.
- **Riftbound time** — when the round clock hits time, the player on turn is turn 0. Three turns, then the procedure ends. No extra clock.
- **Magic end of match** — constructed only. Turn 0, then five more turns. Team and Two-Headed Giant use three. An unfinished game is a draw. Single elim shows who has more life if game wins are tied. Commander is unchanged.
- **Caster Twitter** — Production has a Twitter field on each caster. It shows on the caster graphic, the caster lower third, and the commentary tablet. Commentary can edit name, handle, and Twitter.

### Changed

- **PTCG clocks** — floor clock and stream-table clocks keep counting past 0 (`-0:01`, `-1:00`, …). Other games still stop at 0.

Yu-Gi-Oh and Star Wars Unlimited time rules are unchanged.

## v1.3.4-beta — 2026-10-01

### Added

- **PTCG lookup** — API first / Catalog first switch on the card lookup. The choice is remembered on that machine. The other source is still the backup.

## v1.3.3-beta — 2026-10-01

### Fixed

- **PTCG lookup** — search always calls the live card API first (TCGdex, then pokemontcg.io). The downloaded catalog is only used when that call fails or returns nothing.

## v1.3.2-beta — 2026-10-01

Test cut on [ROK-Desk-Updated](https://github.com/ROK-CJAY/ROK-Desk-Updated/releases/tag/v1.3.2-beta). Local card catalogs and Legends Z-A VGC data.

### Added

- **TCG catalogs** — Magic, Yu-Gi-Oh, One Piece, Lorcana, Star Wars Unlimited, and Riftbound can download a local card list the same way as Pokémon TCG. Lookup uses that copy when it is on the machine. Files live in `%APPDATA%\ROK Desk\pgdata\`. VGC is unchanged.
- **VGC held items** — Mega Stones (XY/ORAS and Legends Z-A / Mega Dimension, including Z variants) appear in signup / roster item search.
- **VGC species** — Eternal Flower Floette (`Floette Eternal`) with Flower Veil / Symbiosis / Fairy Aura. Legends Z-A and Mega Dimension Mega formes (Mega Dragonite, Mega Raichu X/Y, Mega Lucario Z, Mega Floette, etc.) are selectable with types. Z-A move Nihil Light is in the move list.

### Changed

- **PTCG catalog** — download shows a progress bar with set count and size, then set-by-set while the local catalog is built.

## v1.3.1-beta — 2026-09-13

Android companion and Home QR. Cut on [ROK-Desk-Updated](https://github.com/ROK-CJAY/ROK-Desk-Updated/releases/tag/v1.3.1-beta).

### Added

- **License** — venue / personal-use notice on Home, in the header (**License**), and in the README.
- **Home QR** — pick title, table, and surface; scan onto a pad. Default desk port is still 8080.
- **ROK Desk Tablet** — sideload Android APK (`android-tablet/ROK-Desk-Tablet-0.1.apk`) that opens those URLs fullscreen (judge, player, extended, commentary, sign-up, floor clock, stream clock). Scan or type the LAN address.


## v1.3.0-beta — 2026-09-12

Software update: event data survives reinstall, in-app update check, Commander overlay.

### Changed

- **Desktop data** — players, tournament state, and the local database live in the ROK Desk AppData folder (not next to the portable exe). Uninstall / replace the app and the last event comes back.
- **Updates** — the version label checks [ROK-DESK releases](https://github.com/ROK-CJAY/ROK-DESK/releases). An Update badge appears when a newer tag is out. Windows NSIS builds can download and restart in-app (`electron-updater`). Portable / mac / Linux still open the release page.
- **Commander overlay** — player plates pick up the commander’s color identity (partners merge). Partner is on its own line. Bugs are larger. Round clock sits at bottom center, same chip as the round plate at the top.

### Fixed

- **Commander player tablet** — Facing-out seats no longer squash life, poison, and commander damage on top of each other. Each pad scales to its cell; the life total shrinks to fit the seat; poison / commander use compact +/− instead of a second stepper.
- **Boot** — overlay no longer crashes with `DEFAULT_LAYOUT is not defined` after the Commander layout helper split.

## v1.2.12-beta — 2026-09-04

TOM Game Type and age-combined Swiss.

### Fixed

- **TOM Game Type** — PTCG only imports Trading Card Game reports. VGC only imports Video Game. Pokémon GO is skipped. The tournament list tags TCG / VG from the report or TDF `gametype`.
- **TOM age divisions** — a VG/TCG event with Masters and Seniors in one standings file registers each player on the matching desk. Combined "All" tables no longer hide the Senior. Play! Pokémon 5.2.1: a division with fewer than six shares Swiss with the next older pod (Brady stays on Seniors and also appears in Masters).

## v1.2.11-beta — 2026-09-04

Hotfix. Seniors and Juniors can watch a TOM folder. Tournament picker always shows. VG cup reports stay on VGC.

### Fixed

- **TOM folder watch** — Seniors and Juniors can pick a reports folder (Chromium id length). The tournament dropdown always shows while watching. VG cup reports land on VGC, TCG reports on PTCG; watching the same TOM_DATA folder no longer copies one roster onto every title.

## v1.2.10-beta — 2026-09-04

TOM reports watch no longer duplicates players or imports the event title as a player. Pick which tournament to pull while watching a folder.

### Fixed

- **TOM reports watch** — pairings that print `Name (W/L/T (pts) - MA)` no longer add a second copy of that player. The event title is not imported as a player. While watching a folder, pick which tournament to pull if more than one report set is in that tree. TOM only writes HTML for the event that is open.

## v1.2.9-beta — 2026-09-02

Play! Pokémon age divisions. Official PDFs. TOM companion. PTCG lookup stays on the right game and age division.

### Added

- **Official Play! Pokémon PDFs** — PTCG and VGC roster printers keep the in-app sheets and add **Official PDF**, which fills the published Play! Pokémon deck list / VGC team list from sign-up data. Age division follows the event (Masters / Seniors / Juniors). Form templates are bundled with the app so filling does not depend on `public/` files on disk.

- **Play! Pokémon age divisions** — PTCG and VGC each run **Masters, Seniors, and Juniors** as three concurrent events on one host. Tournament Control picks the division (chips + player counts). Production shows **PTCG** or **VGC**, then Masters / Seniors / Juniors, each with Stream / Floor 1 / Floor 2. Walk-up kiosks: `/ptcg/signup`, `/ptcg-seniors/signup`, `/ptcg-juniors/signup`, `/vgc/signup`, `/vgc-seniors/signup`, `/vgc-juniors/signup` (age division locked). Overlay / tablet URLs follow the same slugs. TOM is PTCG | VGC, then Masters / Seniors / Juniors, with a separate folder watch per event. A TDF named for a division lands on that title.

- **PTCG Limitless / PTCGL deck import** — when a decklist is required (or on the roster editor), paste PTCGL export, Limitless Copy as Text, a public Limitless deck URL, or a **my.limitlesstcg.com/shared/…** link. `{P}` / `{R}` energy glyphs expand to Psychic / Fire. Matching requires the printed name (or set + number on shared lists). Unmatched lines stay listed for the ROK Desk search builder.
- **PTCG deck-list print** — Tournament roster printer and **Print all lists** fill the Play! Pokémon 8.5×11 TCG deck list (player name / ID / DOB, age division, Standard or Expanded, Pokémon with set + collector number, Trainer, Energy, 60-card total).
- **TOM companion (PTCG and VGC)** — Tournament Control has a TOM card. Pick PTCG or VGC, then:
  - Sign up in Desk and **Export TDF** (TOM File → Open). PTCG writes `TRADING_CARD_GAME`; VGC writes `VIDEO_GAME` plus in-game trainer names. Organizer name, Player ID, city, state, country, start date go on the card. Players without a Player ID are skipped.
  - Drop a `.tdf` to load that roster onto the matching title.
  - Drop TOM `roster.html` / `pairings.html` / `standings.html` (from `TOM_DATA/data/reports`) to fill tables and send a match to stream.
  - **Watch TOM reports folder** (Chrome, Edge, or ROK Desk desktop) — pick `TOM_DATA` or `data/reports` once per title. Desk pulls the newest pairings / standings when TOM writes them. Drop files if folder watch is unavailable.
  - PTCG and VGC TOM cards are separate: organizer, TDF, reports, and folder watch do not copy across titles.
  - **Load sample** / **Clear sample** (or **Clear TOM tables** / **Clear roster**).
  - TOM stays the official book. Desk does not write match results back.
  - PTCG and VGC each have three TOM cards (Masters / Seniors / Juniors). Drop a TDF whose event name includes a division to land on that title.

### Changed

- **PTCG deck import** — `my.limitlesstcg.com/shared/…` works with or without `https://`. Limitless printed codes map to catalog sets (`PBL` → Pitch Black, `POR` → Perfect Order, `CRI` → Chaos Rising, `MEE` → Mega Evolution Energy). Named PTCGL lines keep the **card name** when the collector number is from another print (`Charmander PAF 26` stays Charmander, not Xatu). Parenthetical catalog names (`Boss's Orders (Ghetsis)`) still match. Art uses PNG/WebP via the card proxy (Limitless scans when needed), not AVIF.
- **Layout look** — Overlay preview Look drives Play Layout, ROK Layout, Versus, HUD, and bar/split scorebugs. Each title keeps its own look. **Apply to all** copies it onto every overlay of that game.
- **Game win / Match win look** — Overlay preview → Game win or Match win: name color, kicker color, fonts, size, and tracking apply on the dedicated source and on HUD pack.

### Fixed

- **PTCG card lookup / submitted lists** — catalog search stays local and fast. Live is Standard (regulation H+) only; All printings is every set. Tapping a sign-up list card fills HP, attacks, abilities, and trainer text from the catalog (the same path as search). Sending a match to stream keeps P1 and P2 lists separate so P2 Pokémon are not replaced by Energy. Printed codes such as BRS / PBL / TWM map onto the matching catalog print.
- Official Play! Pokémon PDFs — VGC species names sit after the **Pokémon** label, stat numbers sit in the boxes, and the age **X** is in the checkbox to the **right** of Juniors / Seniors / Masters (event division, not a stale player field). PTCG rows sit on the printed lines, and H/I/J marks go in the checkboxes above the letters.
- PTCG Limitless import — a stalled import no longer shows a raw JSON / `<!DOCTYPE` error; unmatched cards skip the slow TCGdex wait and resolve in parallel. Trainer pages such as Night Stretcher and Lana's Aid keep **Trainer**. HTML names decode (`Lana&#039;s Aid` → Lana's Aid).
- PTCG card lookup no longer depends on TCGdex (currently down). Search goes catalog → pokemontcg.io (HTTP/1.1, retries, short cache) → TCGdex as a last backup. Art tries pokemontcg.io / Pokémon.com first, then TCGdex, and times out dead CDNs instead of hanging.
- PTCG deck import no longer substitutes a random Energy, an old `N` printing, Temporal Forces, or Xatu/Ralts/Miriam when the paste has a name plus a mismatched number. Shared Limitless lists (`3xi:PBL~39`) match that set and number, or they stay unmatched.
- **PTCG list isolation** — submitted PTCG decks stay on that title. Yu-Gi-Oh, MTG, Lorcana, and other tablets no longer show those lists in card lookup.
- **Age-division lists** — Seniors and Juniors tablets only show that division's submitted decks. Switching PTCG → Seniors / Juniors starts with empty seats.
- **Lorcana player tablet (extended)** — on smaller tablets, P1 and P2 seats stay visible under the clock and card lookup.

## v1.2.8-beta — 2026-08-28

Commander is its own title. Browser profiles. MTG combo stack. Arrange the overlay you picked.

### Added

- **Match deck search** — when a submitted decklist is on the table, card lookup defaults to those cards (This match / Catalog). List shows five rows, then scrolls.
- **Swiss top cut** — after Swiss rounds, cut to Top 4 / 6 / 8 / 16 / 32 or a custom size in single or double elim. Standings seed the cut.
- **Import JSON** — restore a past event from `tournament.json` (export zip or saved desk state)
- **Stream channel** — handle or URL on Event. Live badge, starting-soon slate, and floor clock show it
- Overlay preview: backdrop (slate / checker / black / playmat), title-safe guides, scorebug style on the stage. Look adds panel opacity, corners, name tracking, all-caps, ROK preset, apply-to-all
- **Pairings preview** — before Start, TO and the bracket overlay show Round 1 / the seeded tree from current seeds. Drag the roster to reshuffle. Empty field still says waiting.
- **Tiebreakers** — Swiss order is points, OMW%, GW%, OGW%. Remaining ties can be ranked with arrows; that order seeds the top cut
- **TO tiebreakers** — settle panel plus **TO ranks after points** when the math should not decide (playoff, judge call)
- **Browser session** — tabs, bookmarks, history, and settings persist when you leave Browser and come back (continue where you left off)
- **Browser profiles** — Desk by default; add named profiles with isolated bookmarks/tabs. Desktop also isolates cookies and logins per profile. Chip is an avatar + name, not a native select
- **Browser data survives uninstall** — profiles, cookies, and bookmarks live in a `ROK Desk Browser` folder outside the app install
- **MTG combo stack** — Show a card, then Layer the next one on stream. Up to 5 cards, same size as the card back; cascade only after the second card. Replace / Pop last / Clear
- **Arrange the selected overlay** — Arrange opens Casters, Clock, etc., not always the HUD pack
- **MTG vs Commander** — Constructed (`/mtg`) and Commander / cEDH (`/edh`) are separate titles with their own overlays, lanes, and tournaments. Run both on one host.

### Fixed

- Tournament name is per game. Switching titles no longer carries the last show name
- Export zip writes every CSV (event, staff, decklists, judge notes, full VGC teams) and includes other games that have a field
- Arrange grid has a right/bottom edge. Widgets clamp to the canvas so they cannot hang off the right
- Lorcana Play Layout camera wells are transparent (silver frame only). Player cams sit under them in OBS

## v1.2.7-beta — 2026-08-27

Hotfix: clock pop-outs keep their own show title.

### Fixed

- Opening a floor or featured-match clock no longer caches the first show title across other clocks, tables, and games

## v1.2.6-beta — 2026-08-26

Play Layouts for VGC, One Piece, and Lorcana. YGO player tablet. Overlay score fades.

### Added

- **Play Layout** for Yu-Gi-Oh! — table-cam overlay (rounded transparent player cams, deck type, card well, LP / games / clock bar) in ROK colors. Default YGO scorebug.
- **Show P1 / Show P2** on YGO card lookup — each Play Layout well holds its own card
- **YGO player tablet** — life points (typed ticks + −100 / −500 / −800 / −1000 / −2000), games, match clock
- Overlay scores, LP, and resource ticks fade instead of snapping (game 0→1, life, prizes)
- **VGC Versus** — split player cams, both teams beside VS, event logo in the spine (ROK mark until you upload one)
- **VGC Play Layout** (default VGC scorebug) — names, games, and W/L/D on top, both teams underneath, side cams, event logo in the spine. Sits at the top of the frame.
- **OP Play Layout** (default OP scorebug) — table cam, side player cams, life / DON!! / games, official card-back wells, sponsors bottom left, event logo bottom right
- **Show P1 / Show P2** on OP card lookup — each Play Layout well holds its own card
- **Lorcana Play Layout** (default Lorcana scorebug) — square rails, player cams, reserved ink slots, diamonds, W/L/D, lore track 20–1, official card-back wells. Phase next to round. Show P1 / Show P2

## v1.2.5-beta — 2026-08-25

Hotfix: judge and commentary tablets scroll.

### Fixed

- Judge and commentary tablets were locked to the screen height, so the board, card lookup, and notes sat below the fold with no way to reach them

## v1.2.4-beta — 2026-08-25

Hotfix: PTCG card art, lookup reset, judge board.

### Added

- PTCG judge tablet now has the full **PTCG board** card from Production (Active / bench / HP / Swap / KO / Clear)
- `/api/ptcg-art` proxy — walks TCGdex → Pokémon.com → pokemontcg.io and only returns a real 200 image

### Fixed

- Card lookup (search, selected card, on-stream spotlight) clears when you switch games in Production
- Blank PTCG card art when TCGdex had no file (SVP / MEP promos and other printings). A failed load no longer sticks on the next card

## v1.2.3-beta — 2026-08-25

Per-table match clocks. Desktop browser and overlay polling smoothness pass.

### Added

- Independent **match clock** per table — Stream / Floor 1 / Floor 2 each keep their own time, judge tablet, scorebug, and pop-out monitor
- Desktop **New window** opens a real OS browser window (offset and focused). Site popups do the same instead of replacing the current tab

### Changed

- Production clock label follows the selected table (Stream clock / Floor 1 clock / Floor 2 clock)
- Overlay clocks tick fast only while a timer is running; control-panel polling pauses when the window is in the background
- Desktop build turns on GPU rasterization and stops Windows from throttling an “occluded” window

### Fixed

- Switching Stream / Floor 1 / Floor 2 left the typed clock display stuck on the previous table
- Overlay pages re-rendered the HUD on every poll even when nothing changed

## v1.2.2-beta — 2026-08-25

Commentary pad, saved decklists, per-player judge notes, and a Production crash fix.

### Added

- **Commentary / casting tablet** (`/{game}/tablet?role=caster`) — read-only names, decks, teams, board, clock, bracket path, H2H, staff, and up-next
- **Request decklist** on Tournament setup — walk-up and roster search/add cards with qty; judge lookup lists those cards first; export writes `decklists.csv`
- **Judge notes** per player on every judge tablet (and Production) — stay with the player, show on the caster pad, export as `judge-notes.csv`
- Completing a tournament downloads the export zip
- Stream-match **full-screen clock** (`/{game}/overlay/stream-clock`) like the floor clock
- Commander / Partner **Scryfall search** on sign-up, roster, and Production
- **ROK Layout** for One Piece TCG (life pips, DON!!, official card back) — now the default OP scorebug

### Changed

- Format dropdown follows the selected game
- Overlay preview sits in a fixed 16:9 box so it cannot fight the page scrollbar

### Fixed

- Production Control crashed on open (`Maximum update depth exceeded`) — card lookup was rebuilding desk state every render
- Format staying on the previous title after a game change

## v1.2.1-beta — 2026-08-25

Graphical pass on the PTCG Play Layout and Production resource numbers.

### Changed

- Play Layout uses ROK colors (charcoal rails, silver borders, red Energy / Supporter / Retreat, gold ability labels)
- Prize balls sit horizontal, inline with the player name, on the inner edge of each rail
- Larger player name, country, and W/L/D on Play Layout
- Production life / HP / LP totals are a bit larger

## v1.3.0-beta — 2026-08-25

Three independent tables on every title, including VGC.

### Added

- **Floor Match 2** (`/{game}/3/overlay/…`, `/{game}/3/tablet`)
- VGC now has the same three tables as the TCG titles

### Changed

- Match 1 / Match 2 renamed to **Stream Match**, **Floor Match 1**, **Floor Match 2**
- Production chips: Stream · Floor 1 · Floor 2
- Tournament send / remove / tablet links follow those names
- Existing Match 2 data stays on Floor Match 1 (`/2/`)

## v1.2.0-beta — 2026-08-21

Play! Pokémon-style table-cam overlay for Pokémon TCG, plus the board tools to drive it.

### Added

- **Play Layout** scorebug (default for PTCG): full-height rails, cropped card illustrations, Active + 5 bench, prizes, W/L/D, country
- Energy / Supporter / Retreat chips (start ON; punch to turn off) on Production and the judge tablet
- Dual **Show P1 / Show P2** card overlay over that player’s bench, plus Set Active / Set Bench from card search
- Production **PTCG board** — typed HP (−10 / +10) on Active and every bench slot
- **Swap** (retreat / switch) and **KO in** (promote a benched Pokémon, remove Active) on Production and the judge tablet
- HP bars: green → orange at 30% → red at 10%
- Solid show-title · phase · round + stream clock bar, centered between the rails

### Changed

- ROK Layout remains available on PTCG; Play Layout is the default scorebug
- Overlay card images load eagerly so OBS browser sources show bench art

## v1.1.0-beta — 2026-08-21

In-app Chromium so pairings, donations, feedback, and card databases stay next to the desk.

### Added

- `/browser` and a **Browser** control next to Donate / Feedback
- Persistent session (cookies, cache, logins) in the desktop app
- Tabs, new window, bookmark bar + manager (rename / remove), history
- Chrome-style ⋮ menu: zoom, bookmarks, history, downloads, print, settings
- Settings: clear browsing data, search engine, startup, print, downloads folder
- Page zoom (saved; Ctrl/⌘ +, −, 0)

### Changed

- ROK Layout scorebug called out for Star Wars Unlimited as well as the other TCG frames

## v1.0.0-beta — 2026-08-20

Two live TCG tables on one host, plus the production/TO polish that landed after v0.3.

### Added

- Match 1 / Match 2 on Production for every TCG title (not VGC), with slot-scoped overlay and tablet URLs
- Tournament send targets Match 1 (A) / Match 2 (B), and **Remove from stream**
- Production **Reset info**
- Production card search under Live Match
- Lorcana player tablet **+ / −** for game count
- ROK Layout scorebugs for MTG constructed, YGO, PTCG, Riftbound, and SWU

### Changed

- Match win also awards a game win (no double-count if Game was already punched)
- Reset restores starting life for YGO (8000) and MTG (20 / 40 Commander), not the cap
- Lorcana lore resets to 0
- Overlay preview / tablet copy URLs follow the selected match slot

### Fixed

- Reset Match / Reset Game on Lorcana sets lore to 0. Prize-style remaining (PTCG, VGC) still reset to the match cap

## v0.3.0 — 2026-08-18

ROK Layout for Lorcana (camera wells, inks, W/L/D, lore ladder, game diamonds, official card back), player tablet, ink picker on Production / roster / signup.

### Fixed

- VGC walk-up sign-up scrolls. Printed VG team list matches the Play! Pokémon two-page form
- MTG player tablet restored for Commander / cEDH / Duel Commander
- PTCG card lookup loads TCGdex art

## v0.2.2 — 2026-08-17

Lorcana judge tablet and Lorcast card search.

### Fixed

- Test mode stays on after you turn it on (demo cleanup no longer flips it off on refresh)

## v0.2.1 — 2026-08-17

Riftbound on the desk. Per-game tablet URLs. Judge tablet stays with its event.

## v0.2.0 — 2026-08-17

Landing, player IDs, staff list, export, complete/reopen Swiss, Pre-release formats, Production at `/production`.

## v0.1.0 — 2026-08-17

First beta. Production, Tournament, judge tablets, walk-up signup, per-game overlays, stream vs floor clocks, overlay look, sponsors, test mode.
