> Applies to **v70.0** (EU5 1.4.9) | [中文](v55.0新机制：历史宗教、532重做与动态战争) | [English Home](Home-en)

# Historical Religions and New Mechanics (v55.0–v60.0)

This page brings together the flagship mechanical systems added from **v55.0 through v60.0**: the all-era **Historical Religion Overhaul**, **Pantheons, Holy Sites & Interactive Ecumenical Councils**, **Eurasian Silk Road Corridors & Multi-Civilization Dynamic Toponyms**, **Chronicles Flagship Chapter Mission Trees**, and core engine upgrades.

---

## 1. All-11-Era Historical Religion Overhaul: 9 New Faiths (v55.0)

Project Phoenix eliminates anachronistic pre-1054 Catholicism, replaces the old Cathar-as-Arianism shell (restoring authentic 12th-century Catharism in Languedoc), and restores Baltic *Romuva* to its real homeland by adding **9 historically grounded religions** with custom icons, **18 religious aspects**, 4 decisions, and **12 historical turning-point events**.

| Religion | Script ID | Eras & Core Regions | Signature Mechanics & Historical Events |
|---|---|---|---|
| **Chalcedonian Christianity** | `oe_rel_chalcedonian` | 361–768 undivided East & West Rome, Francia, post-589 Visigoths | Crossing 1054 triggers the **Great Schism** chain (splitting Latin Catholicism & Eastern Orthodoxy), or a unified Rome holding both Old & New Rome can **Heal the Great Schism** |
| **Arianism** | `oe_rel_arianism` | 361–532 Ostrogoths, Visigoths, Vandals, Burgundians, Gepids, early Lombards | Ulfilas's Gothic Scripture, *Hospitalitas* accord, and the **Third Council of Toledo** choice between Chalcedonian union or a Gothic Creed bastion |
| **Insular Christianity** | `oe_rel_insular` | 476–768 Ireland, Wales, Scotland, Brittany, early Northumbria | Hiberno-Scottish scriptoria, *Peregrinatio* missions, and the 664 **Synod of Whitby** Easter computus decision |
| **Donatism** | `oe_rel_donatism` | 361–632 Numidia & inland Roman North Africa | Church of the Pure Martyrs & Circumcellion agrarian zeal resisting imperial conformity |
| **Iconoclasm** | `oe_rel_iconoclasm` | 768 Constantine V's court & Anatolian military themes | Sovereign Cross of the Themes, monastic estate secularization, and the 787 **Second Council of Nicaea** choice |
| **Slavic Polytheism** | `oe_rel_slavic_pagan` | 361–768 Poland, Bohemia, Rus', Ukraine, Belarus & early inland Balkans | Oath of Perun, Blessings of Veles, and **Saints Cyril & Methodius** Slavonic Gospel baptism vs. ancestral defiance |
| **Celtic Druidism** | `oe_rel_celtic_pagan` | Late Antique Ireland, Pictland, highland Britannia & Armorica | Council of the Sacred Oaks & Fianna/Tuath warbands |
| **Germanic Polytheism** | `oe_rel_germanic_pagan` | 361–768 Saxony, Frisia, Thuringia, early Francia & Anglo-Saxon Heptarchy | Sacred Thing Assembly, Veneration of Irminsul, and **St. Boniface & the Sacred Irminsul** clash |
| **Arabian Polytheism** | `oe_rel_arab_pagan` | 361–532 Hejaz, Najd, Oman & inland Yemen prior to Islam | Sanctuary Months of the Haram, caravan stelae, and the **Dawn of Monotheism in the Hejaz** choice |

Additional cross-era turning-point events cover the **Albigensian Crusade** (Languedoc), **Uyghur Manichaeism** (Light of Mani), the **Khazar Kuzari Debate** (Judaism covenant), the **Luminous Stele of Chang'an** (Tang Church of the East), and the **Khalsa Brotherhood of the Five Rivers** (Sikh sovereignty).

---

## 2. Gods, Holy Sites & Interactive Ecumenical Councils (v57.0)

In **v57.0**, all nine faiths advance from authentic distribution and aspects into complete interactive religious systems with full pantheons, sacred sites, and conciliar politics.

### Four Ancient Polytheisms: Pantheons, Holy Sites & Reformation

- **Slavic Polytheism (`oe_rel_slavic_pagan`):** Six primary deities (**Perun**, **Veles**, **Svarog**, **Mokosh**, **Dazhbog**, **Stribog**); holy sites at **Arkona**, **Kyiv**, **Novgorod**, and **Płock**; seasonal Winter Solstice and Kupala rites; plus a defining **Rus'/Polish Baptism Choice** (embrace Orthodoxy, Catholicism, or Islam—or forge an organized Reformed Slavic faith).
- **Continental Germanic Polytheism (`oe_rel_germanic_pagan`):** Five deities (**Wodan**, **Donar**, **Tiwaz**, **Frija**, **Nerthus**); holy sites at the sacred **Irminsul** world-pillar (Paderborn) and **Fulda**; and a 768 Saxon event chain defending the Irminsul against Carolingian arms.
- **Celtic Druidism (`oe_rel_celtic_pagan`):** Five deities (**Lugh**, **The Dagda**, **Brigid**, **The Morrígan**, **Cernunnos**); holy sites at the **Hill of Tara**, **Ynys Môn (Anglesey)**, and the **Carnutes Sacred Grove**; plus a Druidic Revival path.
- **Arabian Polytheism (`oe_rel_arab_pagan`):** Five deities (**Hubal**, **al-Lat**, **al-Uzza**, **Manat**, **Wadd**); holy sites at **Mecca**, **Ta'if**, **Petra**, and **Ma'rib**; Hejaz sanctuary trade leagues and 632 transition decisions.

### Five Early & Medieval Christian Branches: Holy Sites & Conciliar Voting

- **Chalcedonian Christianity:** Five **Pentarchy Holy Sites** (**Rome**, **Constantinople**, **Alexandria**, **Antioch**, **Jerusalem**) paired with **interactive Ecumenical Council voting** over Christology, the Three Chapters, Icon veneration, and the *Filioque* clause—turning the 1054 Great Schism and its healing into genuine multi-realm diplomacy.
- **Arianism:** Three-track governance over Chalcedonian Roman subjects (toleration, cultural synthesis, or royal conversion at the Third Council of Toledo vs. founding a permanent Gothic Church).
- **Insular Christianity:** Four monastic learning holy sites (**Iona**, **Lindisfarne**, **Armagh**, **Clonmacnoise**), illuminated manuscript bonuses, and dynamic 664 Synod of Whitby alignment.
- **Donatism:** Numidian martyr discipline, Circumcellion militant events, and the Reconciliation Council of Carthage.
- **Iconoclasm:** Court tug-of-war between Anatolian military themes and monasteries, trading secularized monastic estates for war funds or restoring holy icons at Nicaea II (787).

---

## 3. Eurasian Silk Road, Maritime Spice Corridors & Dynamic Toponyms (v58.0)

### Silk Road & Maritime Spice Trade Network

Available in both the **1337 Main Mod** and ***Chronicles of All Eras***, an interactive Eurasian trade network links seven decisive commercial nodes: **Constantinople**, **Alexandria**, **Hormuz**, **Samarkand**, **Chang'an / Quanzhou**, **Calicut**, and **Malacca**. Controlling or allying key hubs unlocks caravan escorts, tariff policy choices, maritime spice monopolies, and cross-continental diplomatic leverage.

### Multi-Civilization Dynamic Toponyms

Building on Project Phoenix's **19,539 Greek dynamic location names**, v58.0 expands regional historical renaming across major Eurasian linguistic spheres:

- **Classical Latin** (Western Europe & North Africa)
- **Arabic** (Middle East, Maghreb & Al-Andalus)
- **Classical Chinese** (Western Regions, Annam, Korea, Steppe & Nanyang)
- **Persian** (Iran & Central Asia)
- **Turkic / Ottoman** and **Slavic** core historical cities

Dynamic renaming can be toggled cleanly before campaign start via the **Dynamic Historical Toponyms** lobby game rule (`oe_rule_v495_dynamic_toponyms`).

---

## 4. Chronicles Flagship Chapter Mission Trees & Era Balance (v58.0)

To give players a clear, high-feedback roadmap inside *Chronicles of All Eras* without duplicating existing situations, v58.0 adds **10 Flagship Chapter Mission Trees** (12–18 tightly paced tasks each):

| Era | Flagship Mission Trees |
|---|---|
| **361** | Julian the Apostate (Unified Rome) |
| **532** | Justinian I (*Renovatio Imperii*) |
| **632** | Emperor Taizong of Tang & Emperor Heraclius |
| **768** | Charlemagne (Carolingian Empire) |
| **1204** | Empire of Nicaea & Genghis Khan (Great Mongol Empire) |
| **1444** | Elysian New Rome (Fourth Rome) |
| **1648** | Southern Ming (Yongli) & Qing Empire |
| **1776** | Qianlong Qing & United States of America |
| **1821** | Greek War of Independence & Napoleon Bonaparte |

Alongside these missions, v58.0 brings thinner starts up to flagship parity—expanding **395** (Stilicho, Alaric & the 406 Rhine Crossing), **476** (Gupta vs. Hephthalites & Soissons), **632** (Sasanian civil war, Tang–Goguryeo–Silla, Taika Reforms), **768** (Baghdad House of Wisdom & **793 Lindisfarne Viking Dawn**), and a **1337 second-wave great-power pass** (Venice, Genoa, Milan, Naples, Poland-Lithuania, Golden Horde successors, Delhi, Vijayanagara, Goryeo/Joseon, Marinid Morocco, Hafsid Tunis, Aztecs, and Incas).

---

## 5. Companion Systems & v55–v60 Engine Upgrades

- **532 Justinian Redesign & Dynamic Province-Capital Wars (v55.0):** See [Conqueror Expeditions and Decisive Wars](Conqueror-Expeditions-and-Decisive-Wars-en) for bespoke reconquest CBs, warscore auto-capitulation, human-defender single-tile protection, and the Great Mongol Five-Khan Enfeoffment.
- **Fourth Rome Anti-Prison Overhaul (v56.0):** See [Fourth Rome](Fourth-Rome-en) for 6 refugee fleet waves, Elysian Silk & Greek Fire buildings, 5 New-World expeditions, and optional 1500+ Early Atlantic Scouting.
- **Zero-Lag & Engine Architecture (v55.0–v60.0):**
  - Cleared **313 heavy-loop buff event lag traps** across Main Mod (151) and Chronicles (162), hardened **735 decisions** against pause-spam exploits, and localized all **79 custom subject diplomacy categories**.
  - Completed **129/129 custom situation `.gui` panels** (v56.0), eliminated the 1444 `BYZ` 7/6 reform-cap overflow, fixed 1204 `flavor_ver.txt` null character errors, and added clean unit-ability input profiles for Glorp UI.
  - Reduced full vanilla file overrides in favor of additive/targeted injection and enforced O(1) short-circuit gating on monthly/yearly pulses for smoother late-game (1550–1836) performance and EU5 patch resilience.
- **Official Soundtrack Submod (`3846593343`):** 60 Roman & Mediterranean symphonic tracks (~148 min), checksum-safe and standalone-ready. See [Official Submods](Official-Submods-en).

---

Made by: 寐夜空灵, miscos330
