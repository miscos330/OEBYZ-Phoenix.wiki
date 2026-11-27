> Applies to **v60.0** (EU5 1.4.9) | [中文](征服者远征与历史决战) | [English Home](Home-en)

# Conqueror Expeditions and Decisive Wars

Project Phoenix pairs **Conqueror Expeditions**, **Dynamic Province-Capital Seizure**, **16 one-on-one Decisive Historical Wars**, and the **Great Mongol Five-Khan Enfeoffment** so grand historical campaigns feel swift, dramatic, and faithful to real map changes—without dragging through decades of piecemeal peace deals.

Non-1337 bookmarks require ***Chronicles of All Eras*** (`3844848618`); the Dynamic Province-Capital War engine also works directly in the 1337 Main Mod.

---

## 1. 532 Justinian Grand Redesign & How Expeditions Work

Completely rebuilt in v55.0, the 532 *Renovatio Imperii* showcases the expedition system at its best:

1. **Launch:** Open the *Justinian's Reconquest* situation panel and select *Dispatch Belisarius's North African Expedition* (or the Italian / Spanish equivalents).
2. **Choose Target & Beachhead:** Pick the target kingdom and a coastal landing location.
3. **Autonomous Duchy-Rank Expedition:** Spawns an independent Duchy-rank Exarch expeditionary vassal carrying its historical Roman commander (**Belisarius**, **Narses**, or **Liberius**), fleet, war chest, and your current Chalcedonian faith—and immediately declares war **as attacker** using a bespoke Reconquest CB:
   - `Vandalic Reconquest Expedition` (`cb_oe_v55_532_vandalic_reconquest`)
   - `Gothic War Reconquest Expedition` (`cb_oe_v55_532_gothic_reconquest`)
   - `Spania Reconquest Expedition` (`cb_oe_v55_532_spania_reconquest`)
4. **Warscore + Key-City Auto-Capitulation:**
   - **North Africa (Vandals):** Capture **Carthage** with warscore `≥ 55%` → triggers *Surrender at Mount Papua*, transferring North Africa, Sardinia, **all 8 Corsica locations**, and the Balearic Islands while eliminating the Vandal Kingdom.
   - **Italy (Ostrogothic Kingdom, `FXO`):** Capture **Rome & Ravenna** with warscore `≥ 60%` → full Ostrogothic theater capitulation (`FXO` is also prevented from prematurely forming modern Italy).
   - **Spain (Visigoths):** Capture **Córdoba, Seville & Cartagena** with warscore `≥ 45%` → transfers Southern Spania directly to imperial administration.
   - **10-Year Postwar Truce:** Whenever a defeated enemy retains holdings outside the contested theater, a 10-year truce applies automatically after settlement.
5. **Follow-Up Command & Causal Gating:** Use situation actions or the *Reinforce Exarch Front* decision to ship reinforcements, join the front directly, recall an expedition, charter Western Exarchates, or centralize them into direct provinces. All 532 narrative milestones—**540 Ravenna Gothic Crown** (with optional tag-switch to Belisarius), **Totila's Resurgence**, Western coalition appeals to **Khosrow I**, and peaceful integration of Isauria/Osroene—are strictly gated on real map ownership and war progress so postwar events never fire prematurely.

Wars declared via expeditions target only the chosen realm and its subjects (plus overlord if targeting a subject), avoiding unwanted region-wide dogpiles.

---

## 2. Expeditions Across All 12 Eras (361–1821)

Every non-1337 bookmark features era-tailored expeditions and counter-actions (all supporting reinforcement and recall):

| Era | Expeditions & Counter-Measures |
|---|---|
| **361** | Dispatch Julian's Mesopotamian Expedition; Sasanian counter-action *Shapur's Dikes & Scorched Earth* |
| **395** | Commission *Stilicho's Western Protectorate Army*; *Illyricum Foederati Accord* |
| **476** | Proclaim *Theodoric's Imperial Edict for Italy* |
| **532** | Belisarius's North African Expedition, Belisarius/Narses Italian Expedition, Liberius's Spanish Expedition |
| **632** | Dispatch Khalid's Syria–Mesopotamia Vanguard; Tang Anxi Western Expedition; Eastern Roman *Taurus Mountain Defense & Theme Mobilization* |
| **768** | Dispatch Charlemagne's Lombard Expedition; Abbasid–Byzantine frontier raids and prisoner exchanges |
| **1204** | Dispatch Nicaean Vanguard for New Rome & incite Greek city uprisings; Mongol Iron Cavalry Vanguard & *Ally Jin vs. Ally Mongols* |
| **1444 / 1453** | Call *Genoese–Papal Volunteers for Constantinople*; Ottoman *Cast Urban's Great Bombard* |
| **1648** | Launch Koxinga's Northern Expedition & Taiwan Liberation; Qing *Eight-Banner Coastal Evacuation & Mobilization* |
| **1776** | Launch Catherine's *Greek Plan* Expedition; Lafayette's Continental Army Expedition; Ottoman *Nizam-i Cedid & Danube Fortresses* |
| **1821** | *Eagle of St. Helena*: Napoleon's Return (optional tag-switch to Napoleon); Thracian Liberation Vanguard; Battle of Navarino Great-Power Fleet Intervention |

---

## 3. Dynamic Province-Capital Seizure & Auto-Victory Engine (v55.0)

Capturing an enemy provincial capital during major conquest and pacification wars now reshapes borders in real time—governed by a lobby Game Rule with strict protection for human defenders.

- **Lobby Game Rule:** **Dynamic Wars: Provincial Capital Instant Seizure** (default: **Provincial Capital Flip**). Switch freely before game start to **Classic Single-Location Flip** or **Disabled (Standard Peace Treaties)**.
- **Where It Applies:**
  - All 12 *Chronicles of All Eras* bookmarks' expeditions, historical upheaval wars, Mongol blitzkrieg, and decisive CBs.
  - **1337 Main Mod:** 14 Pacification & Reconquest CBs, 9 Byzantine Reconquest theaters, 5 vanilla conflict situations, and any realm with an active **Proclaim Imperial Pacification Campaign** edict (3-year doctrine, 5-year cooldown).
- **How It Works:**
  - **Whole-Province Flip Against AI:** Occupying or winning a siege on an AI enemy's provincial capital (`is_province_capital = yes`) immediately transfers **every enemy-owned location in that province** directly into the conqueror's realm (allies, neutral nations, and civil wars are strictly shielded from accidental annexation).
  - **Human-Defender Protection:** If an AI attacker captures a **human player's** provincial capital, **ONLY that single capital tile flips** and a warning event fires—AI can **never** instantly annex a player's whole province.
  - **Warscore + Enemy Capital Auto-Capitulation:** Against an AI enemy, holding their national capital at `≥ 65%` warscore (or reaching `≥ 80%` warscore) triggers a **3-choice surrender event**:
    1. *Accept Decisive Theater Capitulation* — annex their capital region plus occupied enemy locations and sign immediate peace;
    2. *Force Vassalization & War Indemnity* — compel immediate vassalage (or extract gold and prestige if ineligible);
    3. *Reject & Continue Manual War* — keep fighting for custom peace terms.
    Human defenders are **never** forced into auto-capitulation.

---

## 4. Sixteen One-on-One Decisive Wars & Historical Peace Treaties

Beyond the universal *Reclaim Imperial Territory* CB in non-1337 eras, **16 dedicated historical decisive wars** pair a custom CB with a one-click historical peace treaty:

| Era | Casus Belli | Exclusive Peace Treaty |
|---|---|---|
| **532** | Reconquest of Africa & Carthage | Restoration of Roman Africa |
| **532** | Gothic War for Italy | Pragmatic Sanction of Italy |
| **532** | Expedition for Roman Spania | Charter of the Province of Spania |
| **532** | Roman–Persian Eastern Frontier War | Permanent Eastern Frontier Settlement |
| **361** | Julian's Ctesiphon Campaign | Treaty of the Tigris & Armenia |
| **395** | Reunification of East & West | Sole Augustus Coronation Treaty |
| **476** | Imperial Edict for Italy | Enforcement of the Italian Patriciate |
| **632** | Rashidun Great Conquest (*Futuh*) | Treaty of Great Submission |
| **632** | Heavenly Khaganate *Jimi* Campaign | Heavenly Khaganate Protectorate Treaty |
| **768** | Iron Crown of Lombardy Expedition | Coronation with the Iron Crown |
| **1204** | Reconquest of the Queen of Cities | Restoration of Constantinople Treaty |
| **1204** | Great Khan's Southern War Against Jin | Submission of Yanyun & Hebei Treaty |
| **1444 / 1453** | Reconquest of Rumelia | Restoration of Roman Rumelia |
| **1648** | Decisive War for Jiangnan | Settlement of Jiangnan Treaty |
| **1776** | Catherine's *Greek Plan* | Black Sea & Rumelia Partition Treaty |
| **1821** | *Megali Idea*: Two Continents & Five Seas | Greater Greece Restoration Treaty |

---

## 5. Great Mongol Empire Five-Khan Enfeoffment (1204–1368)

Introduced in v53.0 and paired with authentic Mongol royal portraits in v56.0, the 1204 Great Mongol Empire (`MGE`) opens with a historical court (**Börte**, **Ögedei**, **Tolui**, **Shigi Qutuqu**) and the flagship **Great Ulus** situation, 3 decisive Mongol CBs, 25 cross-khan events, and **15 regional enfeoffments** spanning **12 custom sub-khanates (`M5A`–`M5L`)** plus the Golden Horde, Chagatai Ulus, and Ilkhanate.

### Five Mongol Subject Archetypes

| Subject Type | Historical Role & Examples | Key Traits |
|---|---|---|
| **Great Regional Khanate Ulus** | Golden Horde of Jochi, Chagatai Ulus, House of Ögedei & Kaidu, Ilkhanate of Hulagu | Sovereign frontier war rights; honors Kurultai supremacy |
| **Golden Lineage Wing Appanage** | Eastern Wing Otchigin Appanage, Koden Liangzhou Appanage | Hereditary princely fiefs supplying nomadic cavalry levies |
| **Han Hereditary Warlord Myriarchy (*Shihu*)** | Zhending Shi Clan, Dongping Yan Clan | Sedentary North China grain taxes, infantry & siege engineers |
| **Darughachi-Supervised Kingdom** | Dali Duan, Qocho Uyghur Idiqut, Sakya Lama Preceptor, Vladimir Baskak Grand Duchy, Goryeo | Native dynasty supervised by imperial census overseers |
| **Tamma Frontier Strike Command** | Khorasan–Oxus, Anatolian Baiju, Liaoyang Eastern Expedition | Autonomous frontier armies built for deep raids & sieges |

### Five Bespoke Mongol Subject Interactions

- **Summon Tamma and Appanage Cavalry Levy** (call elite horse archers to your capital host)
- **Dispatch Imperial Darughachi Overseer** (tighten census control and tribute)
- **Grant Golden Tiger Paiza Charter** (open Yam relay trade and boost loyalty)
- **Demand Turghaq Hostages for the Keshig** (summon vassal heirs to the imperial guard to curb liberty desire)
- **Abolish Shihu and Establish Branch Secretariat** (peacefully centralize loyal *Shihu* or wing appanages into direct rule)

---

Made by: 寐夜空灵, miscos330
