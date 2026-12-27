# TurretGirls (御炮少女) — Cheat Engine Table

A customizable Cheat Engine table for single-player runs and private, BOT-only matches in **TurretGirls**.

Steam lists this game as **TurretGirls** (one word) in English and **御炮少女** in Traditional Chinese. If searching for “Turret Girls” brings up another game, use the [Steam store page](https://store.steampowered.com/app/3029750/) or search for **3029750**.

Sorry for the long list of entries! I built this table while working toward 100% completion. You can play normally with a little extra protection, speed up specific objectives, or customize individual stats. Most runs only need a few switches.

| Release information | |
| --- | --- |
| Table version | v1.0 |
| Platform | Windows x64 (Steam, IL2CPP) |
| Required tool | Cheat Engine (64-bit) |
| Download | [TurretGirls_v1.0.CT](./TurretGirls_v1.0.CT) |

[Usage](#usage) · [Day 1 win](#day-1-win) · [Title badges](#title-badges) · [Repeat matches](#repeat-matches) · [Troubleshooting](#troubleshooting)

## Usage

1. **Back up your save.** Badge credit, shop currencies and lifetime stats can persist after you disable the table.
2. Launch TurretGirls, open the downloaded CT file in Cheat Engine and attach to the TurretGirls game process.
3. Tick a section to reveal its controls. Tick the scripts you want and double-click a **Value** cell to change a setting.
4. **Before starting a run**, set any wave-start or lobby options you need. **During an active wave**, enable run-specific scripts. Some switches won't activate from the main menu or lobby.
5. Finish the run and let the game save. Disable active scripts before switching modes, loading another table or closing the game.

## Common setups

### Day 1 win

For a quick single-player clear, combine **100% starting charge** with **God Mode**.

1. Before starting Day 1, open **Wave charge and lobby setup → Charge at wave start**. Leave the mode on **Set percentage of full charge** and the target at **100**.
2. Open **Single-player modifiers and stats**. Enable **Player God Mode** and both **Generator God Mode** switches. The second generator switch covers forced destruction, including the Stage 4 boss attack.
3. Start a normal run. You should enter the first wave fully charged and be able to finish on Day 1. If you enabled charge after the wave started, it will apply at the next wave.

For a slower pace, lower the percentage or multiply your existing charge. A 2× multiplier turns 30% into 60%, capped at 100%.

### Title badges

1. Host a private lobby with one or two BOTs. Start the match and wait until you're in an active wave.
2. Enable **BOT practice** and check that **BOTs detected** shows 1 or 2.
3. Enable **Choose my title**. Double-click the **Title** value and select the title you need. Leave the advanced scoring controls alone.
4. If you're working on a No BOT requirement, enable **No BOT badge credit** directly below the selector. This optional switch changes how the local profile records qualifying results. Leave it off for normal badge accounting.
5. Enable **My last result** before the match ends. Finish the match, then check **Recorded title** and **Badge progress**.

| ID | Title | In-game label |
| --- | --- | --- |
| 1 | Slayer | 屠殺者 |
| 2 | Terminator | 終結者 |
| 7 | Handler | 指揮官 on the results screen, 操控者 in the badge list |
| 11 | Survivor | 倖存者 |

**A defeat can count.** The selector changes your personal title when the game builds an award. The game still needs to record an eligible result. The selector doesn't grant MVP or save a match you quit early.

### Repeat matches

The table can select BOTs and end a match. **For unattended repeats, you'll also need a separate auto-clicker** to advance through the results and start the next game. You can click through manually instead.

1. Enable **Wave charge and lobby setup → Auto-select BOTs** before the lobby refreshes. Leave **BOT count** at 1 unless you want two. This works when you're the only person in the host lobby.
2. Follow the [title setup](#title-badges) first. For play count alone, leave title selection off.
3. Disable God modes. Under **BOT practice → Quick defeat and revive**, enable **Auto-down BOTs** and then **Auto-down me**. Leave **Revive and repeat** off.
4. Complete one full loop manually. Confirm that the relevant badge counter increased and the next lobby selected the right BOT count.
5. Set your auto-clicker to click the result, continue and start buttons in the order you just used. Allow time for loading and saving. Watch a few loops before leaving it running.

Stop based on **Badge progress**. At 34/50 Handler titles, you need 16 more credited matches. **Awards overridden** can increase several times per match.

### Hands-free generator upgrades

Play as Mami with BOIN55. Under **Generator upgrades**, enable **Auto-upgrade → No aim** to target the first living, idle generator below max level. Enable **Upgrade speed** for 100× speed and **Repeat upgrades** to keep the generator at its current level. **Full HP on upgrade** fills the extra HP gained when the level increases.

<details>
<summary>More features and stat editors</summary>


- **Current run** shows money, current charge and the amount needed for 100%. Open **More run stats** for the one-time solo charge editor, day, stage, kill and purchase counters.
- **BOT practice** includes separate player, generator and BOT protection. Advanced scoring and match diagnostics are optional. The experimental revival loop is for repeated downs within a wave.
- **Saved data** contains shop tokens and character-specific lifetime stats. For outfit objectives, check whether the requirement uses current-run or lifetime counters. Avoid freezing lifetime stats.

</details>

## Troubleshooting

| Problem | What to try |
| --- | --- |
| A script won't stay enabled | Start a run and wait until you can play in a wave. For BOT scripts, enable **BOT practice** first. If it still fails, disable older tables and right-click the script to check the error. |
| BOTs detected stays at 0 | Confirm you're hosting, every teammate is a BOT and the wave has started. |
| Charge didn't change | Enable the script before the next wave. Check **Waves charged** and confirm you're using percentage mode if you want a fixed starting amount. |
| A value shows `??` or `-1` | Wait for the relevant screen or run to load. An empty BOT slot shows `-1`. Shop and character values can take a few seconds to appear. |
| A title didn't count | Check that **Results captured** increased and read **Recorded title**. The translation log includes other players. Verify the correct regular or No BOT badge counter before repeating. |
| Shop tokens haven't updated | Reopen the shop. If a token is missing, earn it in-game once so the game creates its entry. |

## Compatibility and disclaimer

Use only in single-player or private matches you host with BOTs as your only teammates. Disable the table before joining other players. Game updates may change memory addresses and break scripts. Keep the built-in compatibility checks enabled.

This is an unofficial, independent project. Use it at your own risk.
