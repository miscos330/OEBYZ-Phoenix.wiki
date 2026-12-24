> Applies to **v140.2** (EU5 1.4.10) | [中文](常见问题与排查) | [English Home](Home-en)

# FAQ and Troubleshooting

---

## 1. Installation, Saves and Load Order

### Errors or crashes when loading an older save?

v140.2 is **not compatible with saves from earlier versions**. Start a new campaign after updating.

### Do I need to subscribe to *Descriptions Expanded* separately?

**No.** It is built into the Project Phoenix main mod. If you also use *Descriptions for Every Tile* or *Every Historical Character*, place them **above** the main mod.

### Can I use *Chronicles of All Eras* on its own?

**No.** It requires the main mod and must be loaded below it. See [Installation and Load Order](Installation-en).

### Fourth Rome content isn't appearing?

1. Fourth Rome is part of ***Chronicles of All Eras*** (`3844848618`). Enable it together with the main mod, start on `1444-11-11` and pick **Byzantium**. The choice event appears on day 2.
2. **Unsubscribe from the retired *1453 Fourth Rome* (`3845210560`).** Its old files overwrite newer content.
3. If you chose to stay and fight at Constantinople in that event, you cannot sail west later in the same campaign.
4. The lobby rule **Fourth Rome — Nova Elysia** currently has no effect, whichever option you pick.

### Where are the 361–768 starts?

In ***Chronicles of All Eras***. 361, 395, 476 and 532 are under the **Late Antiquity** tab at the top of the start screen; 632 and 768 are under **Early & High Medieval**. **Unsubscribe from the retired *The Fallen Eagle 361–768* (`3845632550`)** and never enable both together.

### National Destinies errors or duplicate formables?

Choose **only one** setup:

- **Deep Integration (`3845632867`)** by itself. It already includes *National Destinies* and its Chinese localization, so do **not** enable the original mod or the Bridge; **or**
- the original Workshop *National Destinies* (`3668193813`) with the **Compatibility Bridge (`3845632818`)** below it.

### Misaligned UI or missing buttons?

1. Place ***Glorp UI 1.4.10 Phoenix Edition*** (`3845632981`) at the **very bottom** of your playset.
2. Disable the original Workshop *Glorp UI* (`3601047146`).
3. Enable **at most one** Map Beautification pack (A, B or C).

---

## 2. Gameplay and Soundtrack

### How do I choose a nation?

Pick an era on the start screen, then pick any playable nation on the map.

### A situation never appears. Why?

Every situation has its own years and conditions. See [[局势总览]] (Chinese) for the years and the **`?`** button in the situation window for the conditions. Some alternate-history situations open only when a player leads a country involved.

### How do I change "capturing a provincial capital flips the whole province"?

Open the game rules before you start. The 1337 start uses **1337 Dynamic Wars: Provincial Capital Seizure**; the other starts use **Dynamic Wars: Provincial Capital Instant Seizure**. Both have the same options:

- **Provincial Capital Flip (Default):** taking an AI country's provincial capital can transfer the whole province, and an AI country that is clearly beaten can surrender early.
- **Classic Single-Location Flip:** only the occupied location transfers.
- **Disabled (Standard Peace Treaties):** land changes hands only in peace treaties.

> **Protection for players:** at the default setting, when an AI takes a **human player's** provincial capital, only that one location transfers, and players are never forced to surrender. There is one exception: between 1204 and 1368 the Great Mongol Empire takes the whole province. You can turn that off with the rule **Great Mongol Empire: Dynamic Blitzkrieg Seizure**.

### I enabled the *Soundtrack OST* (`3846593343`). Why don't I hear new tracks?

1. Set the music mode to **Dynamic - All** in the audio settings.
2. Disable any other mod that changes the vanilla music playlists (for example, *EU4 Soundtrack for EU5*).
3. New tracks are not listed in the in-game music player, but **Next Track** can switch to them.

### Does the soundtrack change the multiplayer checksum?

No. All its files are under `loading_screen/`, which does not count toward the checksum.

### Are the alternate-history universes enabled by default?

**No.** The six IF universes (*Austral-Song*, *Ariq Boke*, *New Mali*, *Templar Atlantic Exile*, *Al-Andalus Granada Exile in Brazil*, *Eternal Zheng He Armada*), the two classical routes (*Western Roman Lone-Star Revival* and *Peroz III*), the *Koxinga* route and the *New-World Bonapartist Exile* are **off** by default. Turn on the ones you want in the game rules.

---

## 3. Reporting a Bug

Report it in any of these places:

- the player QQ group **752680918** (Chinese): post `#bug` and one line about the problem;
- [GitHub Issues](https://github.com/miscos330/OEBYZ-Phoenix/issues);
- the Steam Workshop comments.

Please include:

1. **Mod version and load order.** A screenshot of your playset is ideal.
2. **What happened:** the start, the in-game date, your country, and the name of the window, situation, event or decision.
3. **Your `error.log`:** `Documents\Paradox Interactive\Europa Universalis V\logs\error.log`. **Copy it before you restart EU5**, because every launch overwrites it.

---

Made by: 寐夜空灵, miscos330
