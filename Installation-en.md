> Applies to **v40.0** (EU5 1.4.9)　|　[中文](安装与加载顺序)

## Installing

**Steam Workshop (recommended):** subscribe to the items you want, enable them in a launcher playset, and order them as shown below.

**Manual install:**

1. Download the archives from [GitHub Releases](https://github.com/miscos330/OEBYZ-Phoenix/releases/tag/v40.0). You can check them against `SHA256SUMS_v40.0.txt` on the same page.
2. Extract them into `Documents\Paradox Interactive\Europa Universalis V\mod\`.
3. Enable them in a playset in the order below.

GitHub has archives for the main mod, All-Eras (Fourth Rome included), The Fallen Eagle, the three map styles and the National Destinies compatibility bridge. **National Destinies Deep Integration** and **Glorp UI 1.4.9 Adaptation** are on the Workshop only.

> v40.0 is **not** compatible with saves from earlier versions.
>
> From v40.0, Fourth Rome is part of All-Eras. If you subscribed to the old "1453 Fourth Rome" (3845210560), unsubscribe and do not enable it with v40.0.

## Load order

Items higher in the playset load first. Place every submod you use **after** the main mod, in this order, and skip the ones you don't use:

| # | Item | Notes |
|---:|---|---|
| — | Descriptions for Every Tile / Every Historical Character (if used) | **Above** the main mod |
| 1 | Project Phoenix main mod ([3667460405](https://steamcommunity.com/sharedfiles/filedetails/?id=3667460405)) | Already includes Descriptions Expanded. **Don't subscribe to it separately.** |
| 2 | All-Eras Historical Bookmarks ([3844848618](https://steamcommunity.com/sharedfiles/filedetails/?id=3844848618)) | Optional, includes Fourth Rome; can also run on its own |
| 3 | National Destinies Deep Integration ([3845632867](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632867)) **or** ND Compatibility Bridge ([3845632818](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632818)) | Optional; use only one of the two |
| 4 | Map Beautification A / B / C ([3845632643](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632643), [3845632683](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632683), [3845632746](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632746)) | Optional; **pick one** |
| 5 | Glorp UI 1.4.9 Adaptation ([3845632981](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632981)) | Optional; **always last** |

### National Destinies: choose one

- **Deep Integration** already contains National Destinies and its Chinese translation. Don't also load the standalone National Destinies or the bridge.
- **The bridge** is for players who subscribe to the standalone National Destinies (3668193813). Order: main mod → National Destinies → (optional) Chinese translation 3744757513 → bridge. If you also use the Glorp UI adaptation, keep it below the bridge.

### Standalone packages

- **All-Eras** can be used without the main mod.
- **The Fallen Eagle 361–768** ([3845632550](https://steamcommunity.com/sharedfiles/filedetails/?id=3845632550)) is a standalone overhaul. Run it on its own, without the main mod or All-Eras. The map styles and the Glorp UI adaptation can be added.

## Compatibility

- Built for EU5 **1.4.\* (1.4.9)** only.
- The main mod rewrites parts of the 1337 setup, a few vanilla event and interface files, and 3 Red Turban situation files. We don't recommend combining it with other Byzantine or 1337 total overhauls.
