# What we tested

[English guide](README.md) · [Инструкция на русском](README.ru.md)

We tested the O1 repair method in GTA V Legacy 1.0.3889.0, single-player. These counts describe the original repair experiments. They do not measure the reliability of every release of the browser tool.

| Vehicle | Original files | O1, one at a time | Original files restored |
|---|---|---|---|
| Pantsir | Crash on the first vehicle | 24 destroyed without a crash | Crash on the first vehicle |
| KamAZ 6350 | Crash on the first vehicle | 18 destroyed without a crash | Crash on the second vehicle |

We also destroyed 12 patched Pantsirs in four groups of three across two runs. One run used the object spawner without entering the vehicles. The other used the normal spawner with automatic entry, then the player exited before firing. All four chain reactions completed.

These trials support trying a table rebuild on vehicles with this symptom. A group of three is a single chain reaction. A vehicle with empty lists can also survive repeated explosions. The results do not isolate one specific list or explain every crash.

## Reproducing a result

1. Keep the original mod somewhere outside the game folder. Record the mod version, game build and spawn name.
2. With the original files, try the action that normally causes the crash. Note whether the player was inside and whether the crash occurred during destruction or later.
3. Close the game, change only the affected add-on and repeat under the same conditions.
4. If practical, restore the original and check whether the symptom returns. Avoid testing on a save you cannot afford to lose.

When reporting a problem, include how many attempts you made on each version. One successful attempt can be useful evidence, but an intermittent issue may take several tries.

## Browser checks for 1.4.0

Tested in Chromium 141 using a local HTML file with networking offline and a local HTTP server. No game files are included in this repository.

| Check | Result |
|---|---|
| Scan two add-on ZIPs together | One candidate with 74 empty lists and one unchanged archive |
| Repair the candidate | Two YFTs updated. The output DLC matched the SHA-256 recorded for the in-game O1 test. |
| Scan the repaired copy | No empty lists found |
| Direct RPF vs. ZIP input | Identical repaired RPF |
| Choose one of two eligible inputs | One patched, one excluded |
