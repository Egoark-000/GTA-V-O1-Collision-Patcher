# O1 Collision Patcher — GTA 5 Legacy vehicle explosion crash fix

**[Open the patcher in your browser](https://egoark-000.github.io/GTA-V-O1-Collision-Patcher/)** · **[Download O1 1.4.0 for offline use](downloads/O1-Collision-Patcher-1.4.0.zip?raw=true)** · [Русская инструкция](README.ru.md) · [Test results](TESTING.md)

If GTA V crashes when a particular add-on vehicle explodes, even though deleting it with a trainer works, try scanning its original files with O1. It checks for empty lists of collision vertex indices in supported YFT models and can rebuild the tables in a separate copy.

[Why does GTA 5 crash when an add-on vehicle explodes?](https://egoark-000.github.io/GTA-V-O1-Collision-Patcher/vehicle-explosion-crash/) See how to test a `dlc.rpf` and compare the results for the Pantsir and KamAZ 6350.

![O1 Collision Patcher in English](assets/preview-en.png)

## Quick start

1. Extract the patcher ZIP. Open `O1_Collision_Patcher_1.4.0.html` in a recent desktop version of Chrome or Edge. You can use it offline.
2. Select the add-on ZIP or an installed `dlc.rpf`. Use the installed file to keep any local changes. Extract RAR and 7z files first.
3. Choose **Scan only** to review the results and select archives for repair. **Check & repair** processes every eligible archive in one go.
4. Download the repaired RPF or extract the results ZIP. Check `FILES.txt` when several mods have the same filename.
5. Close GTA V. Back up the entire mod outside the game folder, then replace the matching archive. Keep the original filename and folder. Test in Story Mode. To undo, close the game and restore your backup.

A typical location is `mods\update\x64\dlcpacks\<mod folder>\dlc.rpf`. A separate `vehicles.rpf` belongs inside its original DLC. Never use it to replace `dlc.rpf`, and do not add an O1 output folder to `dlclist.xml`.

## What the results mean

- **Empty lists found.** A repair is worth trying if the vehicle already crashes. Stable vehicles can also have empty lists.
- **No empty lists.** This only covers the models O1 could read. Other causes of crashes and respawn freezes need separate investigation.
- **Skipped.** Keep the original. Rebuilt tables must fit in the available space. The repair step checks fit and verifies the output before offering a copy.

O1 is the name we gave the full octant table rebuild during testing. The collision mesh uses eight lists of vertex indices, one per octant. If a supported YFT has an empty list, O1 uses `VerticesShrunk` to rebuild all eight lists for every type 4 mesh in its main physics LOD. It checks the standard and high-detail models. YFT files without empty lists stay unchanged.

## Compatibility

- **GTA V Legacy, Story Mode.** The method was tested on 1.0.3889.0. Other builds and Enhanced are unverified.
- Standard unencrypted ZIP, open RPF7 and supported Legacy RSC7 v162 models. Select a mod ZIP, `dlc.rpf` or `vehicles.rpf`. Standalone YFT files are unsupported.
- Up to 60 input files, 512 MiB per ZIP, 256 MiB per RPF and 1 GiB of output RPFs. See the in-app guide for nested archive and model limits.
- A desktop browser with Web Workers, Web Crypto and raw DEFLATE support. The patcher runs locally without a game plugin.

## Reporting a problem

Open an issue with the mod page, exact game build, browser, scan result and what happened before and after the patch. Please keep game archives, saves, memory dumps and personal paths out of public issues. Reports may contain file names, archive paths and checksums.

## Credits and background

AI was used extensively to investigate the issue and implement the patcher. Reproduction and in-game comparison tests were performed manually.

- [FiveM issue #3401](https://github.com/citizenfx/fivem/issues/3401) discusses the same class of collision data.
- [CodeWalker collision structures](https://github.com/dexyfex/CodeWalker/blob/master/CodeWalker.Core/GameFiles/Resources/Bounds.cs) provide technical background.
- [pako](https://github.com/nodeca/pako) by Vitaly Puzrin and Andrei Tuputcyn. The embedded copy includes its license and zlib notices.

## License

O1 Collision Patcher is available under the [MIT License](LICENSE). Keep the copyright and license notices when sharing copies or substantial portions of the code. The bundled pako library retains its own notices. This license does not cover third-party vehicle mods.
