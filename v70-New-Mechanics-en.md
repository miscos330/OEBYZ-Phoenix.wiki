> Applies to **v70.0** (EU5 1.4.9) | [中文](v70.0新机制：全时代民族宗教演进、45条任务树、532与1204大修及全模组事件链)

# v70.0 New Mechanics & Major Overhauls

**v70.0** merges seven internal waves (**v61–v67**) together with major gameplay overhauls across both *Project Phoenix Main Mod* and *Chronicles of All Eras*.

## 1. Cross-Era 3D Royal Attire & Pause-Safe HUD
- **Mongol Noble Deel & Sable Cap:** Replaced anachronistic Qing-era headgear on Genghis Khan and Borjigin nobles with burnished antique-gold Mongol robes and sable caps.
- **Three Era-Matched Royal Costumes:** Added Late Antique Imperial Purple Chlamys (361–768), Tang/Song imperial brocade robes, and a deep midnight-navy 1821 Napoleonic imperial coat.
- **Pause-Menu Clean Hide & Non-Roman Filter:** The Phoenix Command Dock and Chronicles IF Guide Dock now hide cleanly whenever the Pause Menu is shown, and the Roman Command Dock automatically hides for non-Roman realms.

## 2. 532 Justinian Renovatio Overhaul
- **Single-Primary-Enemy Declarations:** Africa, Italy, and Spania expeditions now target ONLY the selected enemy realm (or its single top overlord if it is a subject), eliminating simultaneous multi-realm regional dogpiles.
- **Reinforced Expeditions & Emergency Relief:** Upgraded starting expeditionary armies, fleets, and war chests with a balanced 10-year vanguard modifier and a one-time emergency sea-lift convoy from Constantinople.
- **Automatic Sicily → Ostrogoths Chaining & Manual Orders:** Securing Sicily automatically advances the Italian expedition onto the Ostrogoths (`FXO`) with a Press On vs. Settle event (`oe_v70_532.1`), while a new Situation Action lets Byzantium order any active expedition or settled Exarchate against a chosen western enemy. Deduplicated 31 overlapping legacy 532 events.

## 3. 1204 Great Mongol Expansion CBs
- **4 Expansion CB Situation Actions:** Claim Heavenly Submission, Steppe Unification, Tamma Westward Expedition, and China Mandate CBs directly from the *Rise of the Great Ulus* situation panel.
- **Liaoyang (`M5L`) Enfeoffment Fix:** Properly titled as a Khitan steppe horde under Yelü Liuge with zero interregnum.

## 4. 379 Multi-Act Event Chains, 340+48 National Advances & 167 Formable Guards
- **Whole-Mod Event Consolidation:** Rebuilt 1,186 scattered events across 95 files into **379 structured 2–4 act narrative chains** (243 Chronicles + 136 Main Mod) while pruning 271 flat pulse popups.
- **National Advances TAG Remap:** Dynamically remapped **340 vanilla country advances** via `REPLACE:` onto authentic Chronicles TAGs (Tang, Jin, Northern Wei, WRE, Sassanids, Franks, Southern Song, Great Mongol, Ming, etc.) plus **48 bespoke era-native advances**.
- **167 Formables Integrity Guards:** Prevented 361 Undivided Rome (`BYZ`) and 1204 Great Mongol (`MGE`) from self-forming or unlocking anachronistic formables, and added a zero-override `REPLACE:autocephalous_patriarchate` scope guard.

## 5. 12-Era Living World & 45 Guided Mission Trees (v62–v66)
- **Demographics, Cultures & Faiths:** 16 historical cultures, 12 subdivided religions, 15 native ethnogenesis movements, and 6 non-Catholic religious orders.
- **Conquerors, Slavery & Continuity Engines:** Conqueror devastation & refugee flight, 4-epoch slavery evolution, 5 cross-era continuity chains, and living land/sea trade corridors.
- **Native Subsystems & 45 Mission Trees:** 6 bureaucracies, 4 employment systems, 4 rebel demands, 3 scripted relations, 4 historical diseases, 3,040+ dynamic toponyms (560 Greek), 45 guided Chronicles mission trees (incl. 1444 Constantine XI & Mehmed II + 53 Days of Constantinople), 50 actions migrated into native Decisions, toggleable Dynamic Nemesis AI, and **94/94 strict engine CI (`R01–R94`)**.

Made by: 寐夜空灵, miscos330
