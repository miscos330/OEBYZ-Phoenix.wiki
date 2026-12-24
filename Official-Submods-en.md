> Applies to **v140.2** (EU5 1.4.10) | [中文](子模组说明) | [English Home](Home-en)

# Official Submods and Game Rules

For step-by-step installation instructions and example playsets, see [Installation and Load Order](Installation-en).

---

## 1. All 9 Active Public Workshop Items

Place every enabled submod **below** the Project Phoenix main mod in the exact order listed in [Installation](Installation-en). Skip any optional pack you do not use.

| Item | Steam Workshop ID | GitHub Manual Zip | Dependencies / Notes |
|---|---|---|---|
| **Project Phoenix Main Mod** | [3667460405](https://steamcommunity.com/sharedfiles/filedetails/?id=3667460405) | Yes | Built-in *Descriptions Expanded* (do not subscribe separately) |
| **Chronicles of All Eras** *(incl. Fourth Rome & The Fallen Eagle)* | [3844848618](https://steamcommunity.com/sharedfiles/filedetails/?id=3844848618) | Yes | Requires Main Mod; load below it |
| **National Destinies Deep Integration** | [3845632867](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632867) | Workshop only | Requires Main Mod; do **not** combine with standalone ND or Bridge |
| **National Destinies Compatibility Bridge** | [3845632818](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632818) | Yes | Requires Main Mod + Workshop *National Destinies* (`3668193813`) |
| **Map Beautification A — Classic Cartography** | [3845632643](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632643) | Yes | Optional; **pick one** of A / B / C |
| **Map Beautification B — High-Contrast Political** | [3845632683](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632683) | Yes | Optional; **pick one** of A / B / C |
| **Map Beautification C — Imperial Parchment** | [3845632746](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632746) | Yes | Optional; **pick one** of A / B / C |
| **Project Phoenix Soundtrack OST** | [3846593343](https://steamcommunity.com/sharedfiles/filedetails/?id=3846593343) | Workshop only | 60 symphonic tracks; runs standalone; **multiplayer checksum-safe** |
| **Glorp UI 1.4.10 Phoenix Edition** | [3845632981](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632981) | Workshop only | Optional; **always load last**; do not combine with original Glorp UI |

### Retired Items (Unsubscribe — Do Not Enable)

| Retired Item | Workshop ID | Status |
|---|---|---|
| *The Fallen Eagle 361–768* | [3845632550](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632550) | Merged into *Chronicles of All Eras* (`3844848618`) in v48.0. **Unsubscribe.** |
| *1453 Fourth Rome* | [3845210560](https://steamcommunity.com/sharedfiles/filedetails/?id=3845210560) | Merged into *Chronicles of All Eras* (`3844848618`) in v40.0. **Unsubscribe.** |

---

## 2. Submod Breakdown

### Chronicles of All Eras (`3844848618`)

One package with 18 starts from **361 to 1821**: 361, 395, 476, 532, 632, 768, 867, 1066, 1204, 1337, 1444, 1644, 1776 and 1821, plus the What-If 769, 1205, 1445 and 1460 starts. The start screen has five tabs: Late Antiquity, Early & High Medieval, Late Medieval, Modern Era and Alt-History. It requires the Main Mod, is loaded below it and does not work on its own.

- Country selection by theater with period paintings, custom ruler portraits, and 3D historical figures.
- Country descriptions written for each start, historical religions, mission trees for each era, and custom situation windows.
- Includes **Fourth Rome** (merged v40.0) and **The Fallen Eagle** (merged v48.0).

See [Eras and Bookmarks](Eras-and-Bookmarks-en) and [Fourth Rome](Fourth-Rome-en).

![Fourth Rome decision (v30.2 screenshot)](images/g09_13_1453_fourth_rome_decision.jpg)

### National Destinies: Deep Integration vs. Compatibility Bridge

Choose **only one** option if you want National Destinies:

- **Deep Integration (`3845632867`):** Licensed all-in-one bundle containing *National Destinies* (`3668193813`) and its Chinese localization (`3744757513`), synchronized with Project Phoenix's 11 flagship formables. Load directly after the Main Mod and do **not** enable the standalone mod or the Bridge.
- **Compatibility Bridge (`3845632818`):** Lightweight patch for players subscribed to the standalone Workshop *National Destinies* (`3668193813`). Contains zero upstream files. Order: Main Mod → National Destinies → *(optional Chinese loc `3744757513`)* → Compatibility Bridge → *(Glorp UI last)*.

### Map Beautification A / B / C (Pick One)

Three pure visual map palettes—**Classic Cartography** (`3845632643`), **High-Contrast Political** (`3845632683`), and **Imperial Parchment** (`3845632746`):

- Zero shader edits;
- Two live overlay map modes included in each pack;
- Compatible with vanilla EU5 or any Project Phoenix combination.

Enable **at most one** map style at a time.

![Imperial Parchment map style](images/g12_12_1453_lobby_parchment_map.jpg)

### Project Phoenix Soundtrack OST (`3846593343`)

**60 Roman symphonic and Mediterranean tracks (~148 minutes)** integrated seamlessly into EU5's dynamic music rotation while keeping **every vanilla track intact**. Runs standalone or with the entire Project Phoenix suite.

- **Track Breakdown:** 14 war cues (*The Raising of the Standard*, *Huns Pts. 1–4*, *War Cry*, etc.), 37 peace and imperial suites (*The Queen of Cities*, *Augustus*, *Theodosius I*, *Born in the Purple*, and Mediterranean / Silk Road pieces), and 19 Byzantine court and chant tracks (weighted to play roughly one-third of the time for Byzantine-culture realms). Loudness-matched across all 60 tracks; new music accounts for roughly 40% of war and peace rotation.
- **Audio Setup:** Set EU5's in-game music mode to **Dynamic - All**. New tracks do not appear as rows in the in-game music player list, but clicking **Next Track** skips cleanly into them.
- **Multiplayer Checksum-Safe:** All files reside strictly inside `loading_screen/`, leaving the multiplayer checksum completely unchanged.
- **Compatibility:** Do not combine with other mods that alter vanilla dynamic music playlists (such as *EU4 Soundtrack for EU5*).
- **Licensing:** Tracks 01–42 are used with formal permission from *The Fallen Eagle* (`2243307127`); Tracks 43–54 come from the *0 A.D.* Official Soundtrack (Omri Lahav / Wildfire Games, **CC BY-SA 3.0**); Tracks 55–60 come from Kevin MacLeod (**CC BY 4.0**), Scott Buckley (**CC BY 4.0**), and Emilio Villalba & Sara Marina (**CC BY 3.0**). See [Credits and Licenses](Credits-and-Licenses-en) and `third_party/OST_LICENSES.md` inside the OST submod.

### Glorp UI 1.4.10 Phoenix Edition (`3845632981`)

Licensed adaptation of *Glorp UI* (`3601047146`) built specifically for EU5 1.4.10 and Project Phoenix:

- Streamlined top bar and quick-navigation dock integration;
- Widened Celestial Secretariat decision headers;
- Zero observer-mode error spam and full v56.0 `single_unit_window.gui` unit-ability input-action support.

**Always place last in your playset**, and never enable it alongside the original Workshop *Glorp UI*.

---

## 3. Recommended Load Order Quick Reference

| # | Mod | Notes |
|---:|---|---|
| — | *Descriptions for Every Tile* / *Every Historical Character* (optional) | Place **above** Main Mod |
| 1 | Project Phoenix Main Mod (`3667460405`) | Includes *Descriptions Expanded* |
| 2 | Chronicles of All Eras (`3844848618`) | Optional; requires Main Mod |
| 3 | National Destinies Deep Integration (`3845632867`) **or** Bridge (`3845632818`) | Optional; pick one |
| 4 | Map Beautification A / B / C (`3845632643` / `3845632683` / `3845632746`) | Optional; pick one |
| 5 | Project Phoenix Soundtrack OST (`3846593343`) | Optional; checksum-safe |
| 6 | Glorp UI 1.4.10 Phoenix Edition (`3845632981`) | Optional; **always last** |

---

## Main Mod Game Rules

Project Phoenix exposes a comprehensive suite of lobby **Game Rules** before starting a campaign:

### All 27 Main Mod Rules

1. **Historical & Alt-History Pace** — control event and alternate-history frequency.
2. **Golden Horde Fragmentation** — tune the depth of the Great Troubles of Jochi.
3. **AI Great Yuan Restoration Assist** — balance AI Yuan survival vs. Red Turban victory.
4. **Rus' Player & AI Balance** — tune Muscovy/Novgorod pacing.
5. **Silk Road Twin Phoenix Linkage** — toggle cross-Eurasian Rome–East Asia synergy.
6. **Classical Roman Praetorian Prefectures** — currently has no effect.
7. **Theme Fiscal Depth** — currently has no effect.
8. **Quick Navigation Bar Default** — show or hide the Phoenix Command Dock at start.
9. **Imperial Entropy Anti-Snowball Engine** — tune late-game overextension pressure.
10. **12-Major Dynamic Anti-Hegemon AI** — adjust coalition counter-balancing among great powers.
11. **Alliance Expiry Guarantee Downgrade** — toggle vanilla alliance-to-guarantee behavior.
12. **Dynamic Institution Origins & Eurasian Catalysis** — allow non-European institution cradles.
13. **Fourth Rome — Nova Elysia** — currently has no effect; see [Fourth Rome](Fourth-Rome-en) for how to start.
14. **Historic Crises (Little Ice Age & Silver Tide)** — set 16th–17th-century global crisis intensity.
15. **Early Modern Epidemics (Levantine Plague & Camp Fever)** — tune regional outbreaks.
16. **Observer Yearly Data Export (Testing)** — diagnostic telemetry for automated testing.
17. **Four New Theatres (Persia, India, Japan and Korea, Western Europe)** — configure regional arc depth.
18. **Eurasian Concert, Epic AI Personalities & Contextual Music** — tune grand-campaign diplomacy and AI personalities.
19. **Cultural Assimilation & Religious Conversion Pace** — set cultural and religious conversion tempo.
20. **Challenge & Anti-Blob Mode** — three difficulty levels against runaway growth.
21. **Dynamic Historical Toponyms** — rename cities when they change hands.
22. **Alt-History Scale** — how freely alternate-history paths open.
23. **Historical Easter Eggs** — allow or hide playful extras.
24. **Endgame Crisis & Boss** — late-game challenge, off by default.
25. **World Megaprojects & Great Persons** — wonders and historical figures.
26. **Dynastic Ruler Portraits** — period clothing for rulers.
27. **1337 Dynamic Wars: Provincial Capital Seizure** — what happens when a provincial capital falls in the 1337 start.

### Chronicles Rules

- **Dynamic Wars: Provincial Capital Instant Seizure:** the same choice for the other starts. Default *Provincial Capital Flip*; also *Classic Single-Location Flip* and *Disabled*.
- **Mongol conquest rules** for the 1204 start, including *Great Mongol Empire: Dynamic Blitzkrieg Seizure*.
- **Phoenix Alt-History Director:** how the four What-If starts and other alternate paths branch.
- **Alternate-history realms (off by default):** *Austral-Song*, *Ariq Boke*, *New Mali*, *Templar Atlantic Exile*, *Al-Andalus Granada Exile in Brazil*, *Eternal Zheng He Armada*, *Western Roman Lone-Star Revival*, *Peroz III*, *Koxinga* and *New-World Bonapartist Exile*.

---

Made by: 寐夜空灵, miscos330
