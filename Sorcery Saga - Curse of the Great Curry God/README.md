# Sorcery Saga: Curse of the Great Curry God — Cheat Engine Tables

Two independent Cheat Engine tables for **Sorcery Saga: Curse of the Great Curry God**.

If you're experiencing memory-related crashes or `malloc` errors and just want to play the game normally, use the standalone Memory Leak Fix. If you also want gameplay modifiers, dungeon navigation, collection tools and achievement assistance, use the full table instead. **The full table already includes the same memory fix.**

| Release information | |
| --- | --- |
| Table version | v1.0 |
| Game | [Steam store page (AppID 836760)](https://store.steampowered.com/app/836760/) |
| Platform | Windows (Steam, 32-bit game executable) |
| Game process | `SorcerySaga.exe` |
| Required tool | Cheat Engine (tested with version 7.5) |

[Memory Leak Fix](#memory-leak-fix) · [Full Cheat Table](#full-cheat-table) · [Item tools](#inventory-and-item-tools) · [Achievement progress](#collection-and-achievement-progress) · [Troubleshooting](#troubleshooting)

## Memory Leak Fix

**Download:** [SorcerySaga_MemoryLeakFix_v1.0.CT](./SorcerySaga_MemoryLeakFix_v1.0.CT)

An unofficial runtime workaround for the continuous memory growth that can eventually lead to `malloc` errors and crashes, particularly during extended dungeon runs. This standalone table contains **no gameplay cheats** and does not change the game's executable or save files.

### Using the memory fix

1. Launch Sorcery Saga and leave it at the main menu.
2. Open the downloaded CT file in Cheat Engine.
3. Use Cheat Engine's process selector and attach to `SorcerySaga.exe`.
4. With the game unfocused, tick **Memory Leak Fix**.
5. Return to the game and play normally.

Enable the fix once on each fresh game launch and leave it enabled for the entire session. The four optional counters underneath it are diagnostics; there is no need to change or freeze them. No additional DLLs or executable patches are required.

**Important:** Close the game rather than disabling or re-enabling the memory fix in the same running process. If you're using the full cheat table, enable its included Memory Leak Fix instead. Do not activate both copies.

### What the fix does

Profiling identified unusually heavy native thread creation in the game's `RuntimeIsm2Update` model-update subsystem. In one test, this accounted for 55,528 of 55,541 observed thread creation calls over approximately 15 seconds. Heap tracing associated most of the net allocation growth with NVIDIA's graphics driver during thread initialization.

The fix runs these model-update jobs synchronously when no existing job is pending, rather than creating a new native thread for each update. It retains the model-update callback and the relevant wait handling, and falls back to the original thread creation routine when needed. It does not intentionally skip animations or model calculations or modify the global thread creation API.

### Test results

| Measurement | Result |
| --- | --- |
| Unpatched idle memory growth | Approximately 25 MB/min |
| Patched idle private memory | 599–602 MB during the initial six-minute stabilized interval |
| Extended patched playtest | 81 minutes 26 seconds (489 samples) |
| Private memory during extended test | 534–728 MB; ended at 576 MB |
| Virtual memory during extended test | 1,165–1,335 MB; ended at 1,257 MB |
| Initial patched test | 1,431,978 synchronous model-update jobs; 0 native-thread fallback requests |

Memory still fluctuates as content is loaded and unloaded. The extended playtest did not show the original continuous rapid growth. These measurements are from one tested system and game build; results may differ on other hardware.

This is a workaround for the diagnosed memory growth, **not a guarantee against every crash or allocation error**. Because it changes model-update scheduling, report any unusual animation or performance behavior. If the script refuses to activate, do not bypass its compatibility checks.

## Full Cheat Table

**Download:** [SorcerySaga_v1.0.CT](./SorcerySaga_v1.0.CT)

A customizable table built while working toward 100% completion. It includes the memory fix, configurable combat protection, progression shortcuts, inventory tools, dungeon navigation, collection tracking and monster farming. Most runs only need a few switches.

The memory fix can be used by itself in the full table; all gameplay modifiers are individually optional.

### Using the full table

1. **Back up your save.** Item creation, enhancements, progression and other changes can persist after disabling the table.
2. Launch the game, open the full CT file and attach Cheat Engine to `SorcerySaga.exe`.
3. Enable **Memory Leak Fix** at the fresh main menu, as described in the [standalone instructions](#using-the-memory-fix). Leave it enabled until the game exits.
4. Load your save. Tick a group to reveal its controls, tick the scripts you want, and double-click a **Value** cell to choose a setting or enter a number.
5. Save in town regularly. Disable gameplay scripts that you no longer need, and restart the game before switching to another table.

Do not freeze action commands, dropdown selections or values marked **Read Only**. Avoid freezing HP, EXP or levels: use the corresponding gameplay scripts instead. The in-game carried inventory is limited to 24 slots; do not edit its capacity.

Some features require a loaded save, an active dungeon or a specific in-game event. Features marked **Experimental** deserve particular care. Test them individually before combining them or using high game speeds.

### Gameplay and character progression

| Feature | What it does |
| --- | --- |
| **Memory Leak Fix** | The same runtime fix included in the standalone table. |
| **God Mode (Pupuru & Kuu)** | Prevents damage through the main combat paths. Defaults to protecting both characters; choose **Protected Characters** to protect only one. |
| **Extra HP Protection (Traps & Status)** | Protects against additional HP-loss paths, independently of God Mode. Defaults to both characters. |
| **Inventory Protection** | Separate switches for enemy theft, item destruction and new normal curses on carried items. Does not protect against every possible item-loss event or prevent cursed item generation. |
| **Common Ailment Resistance (Experimental)** | Bypasses selected native ailments affecting Pupuru and Kuu. Does not block every status, buff or event effect. |
| **One-Hit Kill (Excludes Bosses)** | Makes qualifying damaging attacks from Pupuru or Kuu lethal to regular monsters. **Include Special Monsters & Bosses** is separately selectable. |
| **Reveal Entire Minimap** | Displays the floor layout and minimap icons without permanently editing exploration flags. |
| **Ignore Surprise-Floor Rules** | Suppresses random floor effects, including item restrictions and beneficial effects. Ordinary monster or trap statuses are separate. |
| **Unlimited Spell Uses (Pupuru & Kuu)** | Prevents spell/skill uses from being consumed. Does not learn skills, recharge already-empty uses or directly increase skill levels. |
| **Pupuru Stats & Leveling / Kuu Stats & Leveling** | Shows HP, base max HP, level and EXP. **Fast Leveling on EXP Gain** uses normal level-up processing; select a target level from 1–99 (default 99). |
| **Fast Equipment Evolution (Next EXP Gain)** | Accelerates eligible equipment evolution when the next native EXP event occurs. |
| **Money (Gold)** | Edit the current gold amount. |

For an easier story run, **Memory Leak Fix**, **God Mode**, **Reveal Entire Minimap** and optionally **One-Hit Kill** are a good starting point. Use the other features only as needed.

One-Hit Kill does not bypass every scripted immunity, miss or zero-damage event. Merchants are included among regular monsters; shop dialogue, special encounters and boss phases can still require normal interactions. Disable it if an encounter stalls. For fast leveling, let the game award EXP normally rather than directly editing the current level; with unusual encounters or crashes, try a lower target.

### Inventory and item tools

Open **Inventory & Item Tools → Item Tools (Enable First)**.

1. Select an item under **Item Picker**, or a live inventory slot under **Select Carried Item (Live Slots)** for actions on existing items.
2. Double-click **Action (Select Once; Reopen Inventory)** and select the desired action once.
3. Return to the game and open **My Items** in town or the inventory in a dungeon. Close and reopen it if necessary to refresh the display.
4. Check **Last Result**. The action returns to Idle once processed. Do not freeze it.

The item picker has a master list and separate categories for equipment, consumables, magic, curry ingredients, materials and collectibles. All those pickers share the same selected item ID.

| Action | Notes |
| --- | --- |
| Create selected item | Adds one selected item through the game's inventory routines. |
| Create Transport Book / Jump Spice / Pupuru Doll | Quick access to common utility items. |
| Duplicate selected carried item | Adds one or up to three copies, limited by available slots. Copies retain enhancement, seals, curse and identification data; the equipment flag is cleared on the copy. |
| Identify all / Remove all curses | Works on carried items, including equipped items, even when the inventory is full. Curse removal targets normal curses. |
| Set / increase / decrease equipment enhancement | Works with weapons, staves and shields. Set a value from −99 to +99 or adjust by one. Re-equip if derived stats do not refresh. This does not change the item's evolution tier. |
| DELETE carried slots / DELETE all carried items | Permanently removes eligible unequipped items. Protected/flagged equipment and special story items are skipped. |
| Fill free slots with Summon Scrolls | Useful for manual monster collection or farming. |
| Fill with books/tomes for missing skill levels | Adds only the copies estimated to be needed for unlearned or not-maxed skills, taking copies already carried into account. |
| Create next missing Book item / Populate missing Book items | Creates missing item-collection entries for the selected scope. |

**About slots:** the 1–24 slot numbers refer to the game's internal live inventory order, not necessarily the sorted order or pages on screen. Re-select the item after withdrawing, picking up, using, sorting or deleting items. Duplication and enhancement work on carried items, so withdraw items from storage first.

**Be careful with DELETE.** The page-sized actions cover internal slots 01–08, 09–16 or 17–24. They can remove ordinary utility items, including Pupuru Dolls. There is no undo. The actions do not clear storage or existing Book registration.

<details>
<summary>Maxing spells and techniques</summary>

1. Free some carried slots and select **Fill with books/tomes for missing skill levels**.
2. Open My Items and read the generated books and tomes normally.
3. Repeat until no additional skill books are needed.

The action covers the 30 standard teachable books/tomes, including skills not yet learned. It creates a bounded quantity per skill (at most five copies per family) and skips already-maxed skills or those with enough copies carried. Ancient Scrolls and skill flags are not modified. Unlimited Spell Uses is a separate feature.

If the action stops with a validation error, expand **Last Action Details → Skill Population Diagnostics** and check the status before retrying.
</details>

### Dungeon navigation

#### Jump ahead within a dungeon

1. Enter a dungeon and wait until the current floor has loaded.
2. Under **Dungeon Navigation**, enable **Jump Ahead on Next Staircase**.
3. Select **Destination Floor (Current Dungeon)**. Only valid forward floors of the same dungeon are listed.
4. Use the normal staircase in-game.

The script changes the next valid stair transition rather than teleporting immediately. Special entrances or invalid routes are rejected and use the normal route. Set the destination again when needed.

#### Choose a dungeon entry floor from town

1. Return to town and enable **Choose Dungeon Entry Floor (World Map)**.
2. Select either an explicit destination or **Top of selected dungeon (repeat)**.
3. Confirm an ordinary dungeon entry on the world map.

Explicit destinations are consumed once. Top mode stays selected across entries until reset to **Normal entrance** or the script is disabled. This allows quick access to the last floor of a dungeon but still requires completing it in-game. Use it carefully, particularly before completing the story, as the game may expect events from earlier floors.

This is not a general-purpose in-dungeon warp, town teleport or quest completion switch. Return to town before selecting a different dungeon. Save first and disable the override if a destination is rejected or unexpected.

### Collection and achievement progress

The **Collection & Achievement Progress** section shows read-only counters for items and monsters registered, adventures, defeated monsters and knockouts.

Tick **Toggle to Open Full Book Checklist** to see a snapshot of missing items, monsters and characters. The tested database contains 731 item entries, 131 monsters and 14 characters. The window also shows progress toward the following long-term achievements:

| Objective | Target |
| --- | ---: |
| Adventures | 100 |
| Monsters defeated | 10,000 |
| Knockouts | 50 |

Click **Refresh** after gameplay changes. Use **Export checklist** to save a text list, if desired. Close the window or uncheck and recheck its entry to reopen it.

This is a read-only tracker, not a Steam achievement unlocker. Use the relevant in-game actions to record progress.

#### Complete the item Book and Theater

1. Open the Full Book Checklist and check which items are missing.
2. Under Item Tools, set **Missing Book Item Scope** to **Regular items only (recommended)**.
3. Choose **Create next missing Book item** or **Populate missing Book items (selected scope)**, then open the inventory.
4. Make room and repeat until the regular-item checklist is complete.

After finishing the story, use **Valuables & quest items only (postgame)** to fill missing special items, or **All Book items (postgame)** if appropriate. These scopes may include story-related items and are not recommended during the main story.

Most valuables are routed by the game into a separate container and do not occupy a carried slot. The batch can add up to 64 missing items per action, while regular items remain limited by carried capacity. Divinity Proof uses a normal carried slot. The checklist identifies any entry that needs to be collected normally.

**For Theater completion:** turn in the relevant valuables and view the skits in-game. The checklist tracks registration of the 49 Theater-related valuables, not the number of skits viewed. Registering them alone does not complete the Theater.

#### Academia costume missions

The **Academia Missions (15 Clears)** group tracks the five repeat-clear objectives for Rock-Hard Cavern, Flaming Volcano, Madadel Ruins, Grain-y Wilds and Curry Tower.

1. After completing the story, enable **Fast 15-Clear Missions (Next Clear)**.
2. Enable **Choose Dungeon Entry Floor** and select **Top of selected dungeon (repeat)**.
3. Enter and complete each relevant dungeon normally.
4. Return to the Academia and claim the mission rewards.

On a qualifying clear, the matching native mission counter reaches 15 if it was previously below that target. It does not directly unlock costumes or inflate the global number of adventures.

### Monster farming

For the 10,000-defeated-monsters objective, use a weapon with multi-direction or area-attack seals; a wider attack covers more nearby enemies per turn.

1. Enter a normal dungeon floor with room for monsters to appear. Enable the Memory Leak Fix before the run.
2. Open **Collection & Achievement Progress → Monster Farming**.
3. If desired, enable **Choose Monsters (Summons and Monster Houses)** and choose **Random (normal Summon Scroll)** or a particular regular monster. Random is a good choice for kill-count farming.
4. Enable **Auto Farm (Summon & Attack)** and focus the game. No hotkey is required.
5. Monitor **Monsters Defeated**. Uncheck Auto Farm when finished.

Auto Farm enables **God Mode** for both characters, **One-Hit Kill**, **No Regular Monster Drops**, **Auto Summon Near Pupuru** and **Auto Attack**. Boss inclusion remains a separate choice. Stopping Auto Farm stops summoning and attacking, restores the prior no-drop setting, and leaves God Mode and One-Hit Kill enabled to prevent accidental deaths.

<details>
<summary>Manual selection and advanced farming settings</summary>

- **Choose Monsters** supports manual Summon Scrolls and regular monster spawning. The next-missing options use the monster Book and fall back to a random member of the selected category if complete.
- **Next missing merchant** and **Next missing boss**, or explicit merchant/boss IDs, are for **manual Summon Scrolls only**. Use one scroll at a time. Special monsters summoned outside their intended encounters are experimental.
- **Merchants:** if normal attacks open the shop dialogue, use an offensive spell to defeat them. Their normal hostility and dialogue rules are not removed.
- **Auto Summon Near Pupuru** defaults to every turn, with a maximum of 15 active monsters and the automatic spawn animation skipped. The game retains normal free-slot, placement and event checks; full or restricted floors may reject attempts. Manual Summon Scrolls are separate from this automatic limit.
- **Auto Attack** can be used independently. It sends native combat inputs, pauses when the game loses focus, and avoids opening Kuu's skill menu during injected attacks. Normal manual interaction still works; it does not automatically change Pupuru's facing.
- **No Regular Monster Drops** suppresses ordinary death loot and gold from regular monsters, regardless of whether they spawned naturally or were summoned. It does not remove existing floor items, map-generation loot, special/merchant/boss drops or carried/stolen-item recovery.
- **Frequent Monster Houses** is an alternative spawning method; do not use it together with Auto Summon, as they use the same event scheduler.

Start at normal speed and increase speed gradually using Cheat Engine's speedhack if desired. During testing, 5×–20× was more practical than 50×, which can outpace native animation and respawn processing. Do not leave farming unattended until you have confirmed it works on your setup.
</details>

### Knockout farming and returning to town

To earn the 50-knockout achievement or leave a farming run:

1. Stop Auto Farm.
2. If you want to retain your carried items, make sure you have a **Pupuru Doll** before continuing. You can create one through Item Tools.
3. In the dungeon, enable **Knockout on Next Hit (No Doll = Item Loss)** under Collection & Achievement Progress.
4. Let a monster land a damaging hit on Pupuru.

The script disables conflicting protection, frozen Pupuru HP and farming/attack options. It uses the normal game knockout path rather than freezing HP at zero, so the game handles return to town, the Doll and the knockout count.

The switch can stay enabled across consecutive adventures when farming knockouts. **Uncheck it before resuming normal gameplay.** Give Up in the game menu does not count toward the knockout achievement. Without a Doll, normal knockout inventory-loss penalties apply.

If Pupuru cannot move and nearby summoned monsters appear invulnerable, stop farming, restore normal game speed and try Knockout on Next Hit if combat still processes damage. If the game is fully softlocked, reload your town save; the table cannot guarantee recovery.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| Memory Leak Fix won't activate | Start a fresh game process at the main menu, attach to the correct process and check that another copy of the fix is not already active. Do not remove instruction-byte assertions. |
| Memory still increases or the game crashes | Ordinary fluctuations are expected. The fix is specific to one diagnosed source of growth. If problems persist, test without other gameplay scripts, save regularly, and retain the crash dump and any memory observations. |
| A gameplay script won't stay enabled | Load a save or enter a normal dungeon first as appropriate. Disable conflicting scripts and older tables. Right-click the script in Cheat Engine to check the error when available. |
| A value displays `??` | Enable its parent script first and allow the relevant game state to load. Do not freeze unresolved addresses. |
| Item action stays pending | Return to the game and reopen My Items. In town this also triggers the command. Wait for Idle and check Last Result before selecting another action. |
| Duplication or enhancement fails | Re-select the actual live carried slot, confirm free capacity for duplication, and expand Last Action Details. A previously selected slot may now contain something different. |
| Missing item or skill population stops | Check free slots and the selected scope. Expand Last Action Details and the relevant Native Item Routing or Skill Population Diagnostics group. Refresh the checklist after the command succeeds. |
| Selected destination is rejected | Check the current dungeon, destination floor and Last Result; use normal stairs or return to town and reselect the entry destination. |
| No monsters spawn or Auto Attack seems idle | Confirm the game is focused, Pupuru is on an active floor, the active monster limit has not been reached, and Frequent Monster Houses is off. Try lowering the game speed or using manual Summon Scrolls. |
| A knockout does not trigger | Ensure God Mode, Extra HP Protection and frozen HP remain off after enabling Knockout on Next Hit. Let an enemy land a normal damaging hit and check Knockout Status and Forced Lethal Hits. The latter counts qualifying hits, not confirmed knockouts. |
| An achievement has not unlocked | Confirm the native counter or Book progress and complete the required in-game event (e.g. turn in a quest, view a Theater skit, defeat an enemy or finish a dungeon). Some progress only updates after returning to town or saving. |

## Compatibility and disclaimer

Both tables were developed for the Windows Steam release, using Cheat Engine 7.5. The memory fix underwent an extended playtest, and the gameplay table was refined during a successful 100% achievement playthrough. Not every feature, combination, dungeon or hardware configuration has been exhaustively tested.

Game updates may change memory layouts and invalidate scripts. Keep the built-in compatibility checks enabled. This table uses runtime patches; it does not replace your executable or directly unlock Steam achievements. Gameplay actions and manual value edits can affect your saved progress.

Save regularly in town and keep backups of important saves. This is an unofficial, independent project and is not affiliated with the game's developers or publisher. Use it at your own risk.

