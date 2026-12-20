<p align="center">
  <img src="seed-viewer.svg" width="112" alt="Seed View">
</p>

<h1 align="center">Seed View</h1>

<p align="center">The map of a Minecraft world from its seed: biomes, terrain, caves, ore veins, structures</p>

Seed View draws the map of a Minecraft world (Java and Bedrock Edition, 1.18 to 26.x) from its
seed: the biomes and the exact terrain height, the map at any depth with the noise caves and
the large iron and copper ore veins, the scattered ores block by block (diamonds, redstone,
gold…), the structures (villages, mansions, monuments, ancient cities, strongholds,
mineshafts…), the surroundings of a position with an ore vein in 3D, and places of your own. It runs on your computer only: a window of its own (Edge, Chrome or Chromium),
nothing leaves the machine.

> **PL.** Mapa świata Minecrafta z jego ziarna (Java i Bedrock, od 1.18): biomy i dokładna
> wysokość terenu, mapa na dowolnej głębokości z jaskiniami, żyłami rud żelaza i miedzi oraz
> rudami rozproszonymi blok po bloku (diamenty, czerwony kamień, złoto…), struktury, otoczenie
> pozycji z żyłą w 3D, własne miejsca. Działa tylko na tym komputerze.
> Podręcznik: docs/podrecznik.md.

![Seed View: biomes with relief, structures and a place](img/screenshot.png)

## What it shows

**Underground, at any depth.** The rock at the height of the slider: the noise caves in
black, the carved caves and ravines, water and lava of the aquifers, the large ore veins.

![The map at y −20: rock, noise caves (black) and iron veins](img/glebokosc.png)

**Scattered ores, block by block.** At the closest zoom each ore block at the slider's height:
diamond, redstone, lapis lazuli, gold, iron, copper, coal and emerald (in the mountains). Below:
Bedrock, y −50.

![Diamonds (turquoise), redstone, lapis lazuli and gold at y −50](img/rudy.png)

**What is near you.** From a position (`x y z`): the nearest ore veins, diamonds and other
ores, caves and structures, with the way and the distance.

![The Nearby panel: the nearest iron veins, caves and structures](img/otoczenie.png)

**In 3D.** A vein whole, turning, with its blocks and centre of mass; or the ground around a
position see-through, with the caves under it like roots.

![Surroundings in 3D: the see-through ground with a pit, the caves under it like roots](img/otoczenie-3d.png)

**The Nether.** Its biomes, nether fortresses, bastion remnants and ruined portals, in Java and
Bedrock alike.

![The Nether: its biomes, fortresses (N) and bastions (B)](img/nether.png)

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/Seed-View-release/releases/latest); each carries everything it needs (Node.js
included):

| system | file | how |
|--------|------|-----|
| Windows 10/11 | `seed-viewer-<version>-win64-setup.exe` | run it: installed for you, no administrator rights, a Start menu entry. Not signed: SmartScreen asks once, **More info → Run anyway** |
| Windows, portable | `seed-viewer-<version>-win64.zip` | unzip anywhere, run `seed-viewer.exe` |
| Debian, Ubuntu | `seed-viewer_<version>_amd64.deb` | `sudo apt install ./seed-viewer_<version>_amd64.deb`; the menu entry, `seed-viewer` on the command line |
| any Linux | `seed-viewer-<version>-x86_64.AppImage` | `chmod +x` and run it |
| macOS (Apple silicon) | `seed-viewer-<version>-macos-arm64.zip` | Seed View.app: drag it into Applications; not signed by Apple, so the first time System Settings › Privacy & Security › Open Anyway. For the Terminal: `…-macos-arm64.tar.gz` with `./install.sh` |

The SHA-256 of every file is in the notes of the release. The manual as PDF:
[Seed-View-manual.pdf](https://github.com/ArkadiuszRaj/Seed-View-release/releases/latest/download/Seed-View-manual.pdf),
[Seed-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/Seed-View-release/releases/latest/download/Seed-View-podrecznik.pdf).

## Updates

Seed View looks for a newer release by itself and offers it at the bottom right: **Upgrade**
fetches it, checks it and installs it. **Later** and **Skip this version** keep it as it is.

## Running it

```
seed-viewer [seed] [--app] [--port N] [--host H] [--no-open]
```

The seed is a number or a text, as in the game. `--app`: a window of its own (Edge, Chrome or
Chromium), else a tab of the default browser. Closing the window ends the program.

## Using it

- **The seed** in the toolbar, **Java** or **Bedrock** beside it, the version in
  **World › Version** (Bedrock 26.60+ covers 26.70).
- **Wheel** zooms, **drag** pans; **G** goes to coordinates, **Home** to the spawn. The tip by
  the cursor: X, Y, Z, the biome, the chunk, a structure; resting there, the vein ore below.
- **D**: the map at a depth (the slider): rock, the noise caves in black, the carved caves
  and ravines in brown, water and lava of the aquifers, the iron and copper ore veins
  (**Map › Ore veins** chooses which).
- **N**: the surroundings of a position (`x y z`): the nearest ore veins, caves and structures
  with the way and the distance; **3D** by a vein shows it whole, turning, with its centre of
  mass and its blocks; **3D** at the top of the panel shows the ground see-through and the
  caves under it like roots.

![A vein of iron in 3D](img/zyla-3d.png)

- **P**: a place of your own; the **Places** panel lists them, kept per world.
- The panels fold section by section (click a title) and have a **Filter…** field at the top:
  type `village` or `diamond` to keep only what matches.
- **F1**: the manual (English, polski).

Exact: the biomes, the terrain height, the noise caves, water and lava underground, the large
ore veins, the structures' positions (checked in the game on Bedrock 26.70). Carved caves and
ravines: exact in Java, in Bedrock only the ravines. The scattered ores: Java's from the
game's own rules (not yet checked in a Java game); Bedrock's worked out anew, emerald included, and checked against worlds of
Bedrock's dedicated server and in the game (about 90 % of the blocks shown are right for
diamond and redstone, less for the ores near the surface). The details:
docs/walidacja.md.

## Licence

Freeware: free to use, also commercially, and to pass on unchanged (`LICENSE`). The engine of
the map is built on cubiomes (MIT); the components of other authors and their licences are in
THIRD-PARTY-NOTICES.txt of each package.

## Licencja / License

Freeware: free to use, also commercially, and to pass on unmodified; no warranty. Program bezpłatny, także do użytku komercyjnego; bez gwarancji. The full text: [LICENSE](LICENSE).
