> Applies to **v70.0** (EU5 1.4.9) | [中文](常见问题与排查) | [English Home](Home-en)

# FAQ and Troubleshooting

Quick answers for installation, save compatibility, game rules, audio setup, and bug reporting.

---

## 1. Installation, Saves & Load Order

### Errors or crashes when loading an older save after updating?

Major releases (including v55.0 and v60.0) are **not compatible with saves from earlier versions**. Always start a new campaign after updating.

### Do I need to subscribe to *Descriptions Expanded* separately?

**No.** *Descriptions Expanded* (`3838927963`) is already built into the Project Phoenix main mod. Subscribing separately causes file conflicts. If you also use *Descriptions for Every Tile* or *Descriptions for Every Historical Character*, place them **above** the Project Phoenix main mod.

### Fourth Rome content isn't appearing?

Check three things:

1. Fourth Rome has been merged into ***Chronicles of All Eras*** (`3844848618`) since v40.0. Make sure *Chronicles of All Eras* is enabled, start on `1444-11-11`, and pick **Byzantium** (wait for the Day-2 choice event).
2. **Unsubscribe from the retired *1453 Fourth Rome* (`3845210560`) item.** Its old files will overwrite and break newer Fourth Rome content.
3. Verify the lobby Game Rule **Fourth Rome — Nova Elysia** is not set to **Disabled**.

### Where did the Late Antiquity (361–768) start dates go?

Since v48.0, all six Late Antique bookmarks live inside ***Chronicles of All Eras*** (`3844848618`). Click the **Late Antiquity** tab at the top of the bookmark bar. **Unsubscribe from the retired *The Fallen Eagle 361–768* (`3845632550`) item** and never enable both together.

### National Destinies errors or duplicate formables?

You must choose **only one** setup:

- **Deep Integration (`3845632867`)** by itself (already includes *National Destinies* + Chinese localization — do **not** enable the standalone mod or the Bridge), **OR**
- Standalone Workshop *National Destinies* (`3668193813`) + **Compatibility Bridge (`3845632818`)** loaded below it.

### Misaligned UI, missing buttons, or unit-panel glitches?

1. Place ***Glorp UI 1.4.10 Phoenix Edition*** (`3845632981`) at the **very bottom** of your playset.
2. Make sure the original Workshop *Glorp UI* (`3601047146`) is **disabled**.
3. Make sure you have **at most one** Map Beautification pack (A, B, or C) enabled.

---

## 2. Gameplay, Dynamic Wars & Soundtrack

### Why can't I select a nation directly on the bookmark screen?

EU5 1.4.9 bookmarks only pick the start date. Select your era, enter the lobby, and click any nation directly on the map.

### How do I turn off or change "capturing a provincial capital flips the whole province"?

Open **Game Rules** in the pre-game lobby and locate **Dynamic Wars: Provincial Capital Instant Seizure**:

- **Provincial Capital Flip (Default):** Capturing an AI provincial capital immediately flips all enemy-owned tiles in that province, with warscore auto-capitulation against AI realms.
- **Classic Single-Location Flip:** Dynamic expeditions transfer only the single occupied location.
- **Disabled (Standard Peace Treaties):** Disables wartime instant flips altogether; all territory changes through standard peace treaties.

> **Human-Defender Protection:** Even at the default setting, when an AI attacker takes a **human player's** provincial capital, **only that single capital tile transfers** (never the whole province), and human players are **never** forced to surrender.

### I enabled *Project Phoenix Soundtrack OST* (`3846593343`), why don't I hear new tracks?

1. Open EU5 **Audio Settings** and set the music mode to **Dynamic - All**.
2. Disable any other mod that overrides vanilla dynamic music playlists (for example, *EU4 Soundtrack for EU5*).
3. New tracks do not list inside the in-game music player song list, but clicking **Next Track** cycles directly into the 60-track symphonic pool.

### Does the Soundtrack OST break multiplayer checksums?

**No.** All OST files live strictly under `loading_screen/` and are 100% multiplayer checksum-safe.

### Are the 6 alternate-history IF universes enabled by default?

**No.** All six IF universes (*Austral-Song*, *Heirs of Ariq Böke*, *Eternal Zheng He*, *1307 Templars*, *1311 New Mali*, *1444 Granada Brazil*), the Late Antique IF routes (*Syagrius/Arthur* and *Peroz III*), and the 1821 *Bonapartist Empire of the Gulf* default to **OFF**. Enable any of them selectively in **Game Rules**.

---

## 3. Bug Report Checklist

Please open a report on [GitHub Issues](https://github.com/miscos330/OEBYZ-Phoenix/issues) or post in the Steam Workshop comments with all three items below:

1. **Mod version & playset load order** (a launcher screenshot of your active mod order is ideal).
2. **Exact context:** the in-game date, country played, and the exact name of the window, situation, event, or decision involved.
3. **Your `error.log`:** located at `Documents\Paradox Interactive\Europa Universalis V\logs\error.log`. **Copy this file before restarting EU5**, because every game launch overwrites the previous log.

---

Made by: 寐夜空灵, miscos330
