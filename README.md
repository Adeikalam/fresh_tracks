# Fresh Tracks

New and renewed tracks for SSX Tricky. Fresh Tracks is a mod for [OpenTricky](https://github.com/GiZcesi/OpenTricky) 0.1.13, the PC version of SSX Tricky. This version adds a new track, Torres, and gives Garibaldi a modern look.

> **Made with AI.** The code, the Torres track and the new 3D models were made with an AI assistant (Opus 5.6), directed and playtested by me. The new announcer lines are AI-generated voices that imitate those in the game, the original performers had no part in them. Downloaded textures and models are not AI-made, see [Credits](#credits).

## What it adds

**Torres**, a new 4.6 km venue next to Garibaldi in the venue list, set in Torres del Paine:
- Turquoise lakes, dark granite, a lenga forest, a glacier and ice floes, with the three towers on the horizon
- Separate race and showoff versions, open from the start
- Glass boards that mark shortcuts, rails and trick lines
- 36 snowflakes in showoff, placed where only a full jump reaches them
- Its own announcer lines and music selection

![Torres: a jump above the lakes, with the three towers on the horizon](images/torres-1-towers.jpg)

| [![Torres: a rail beside the slope](images/torres-2-rail.jpg)](images/torres-2-rail.jpg) | [![Torres: the run down to the lakes](images/torres-3-lakes.jpg)](images/torres-3-lakes.jpg) | [![Torres: the glacier](images/torres-4-glacier.jpg)](images/torres-4-glacier.jpg) |
|---|---|---|

**Garibaldi**, redrawn with new terrain detail, trees, mountains, crowds, materials and lighting. The course, collisions and physics are unchanged.

![Garibaldi: just after the start](images/garibaldi-2-start.jpg)

| ![Garibaldi: a jump above the valley](images/garibaldi-1-valley.jpg) | [![Garibaldi: the first big drop](images/garibaldi-3-drop.jpg)](images/garibaldi-3-drop.jpg) | [![Garibaldi: the stadium](images/garibaldi-4-stadium.jpg)](images/garibaldi-4-stadium.jpg) |
|---|---|---|

The other tracks are as in the original. All pictures are from the game itself, in single races.

## Install

You need:
1. The mod: the zip under [Releases](../../releases). It is too big to be kept in the repository itself.
2. [OpenTricky 0.1.13](https://github.com/GiZcesi/OpenTricky/releases/tag/v0.1.13) for Windows. Other versions are refused.
3. Your own SSX Tricky disc image (USA, Xbox, `.iso`). It is not included.
4. About 2 GB of free space, plus room for the downloads.

Unzip OpenTricky and the mod, and put both folders and the `.iso` side by side in any folder:

```
Games/
├── OpenTricky-0.1.13-win64/        the official OpenTricky, unzipped
│   ├── OpenTricky.exe
│   ├── bin/
│   └── ...
├── Fresh-Tracks-Mod/               this mod, unzipped
│   ├── INSTALL.exe                 Windows installer
│   ├── install.py                  Linux installer
│   └── mod/                        must stay beside the installer
└── SSX Tricky (USA).xiso.iso       your disc image, any .iso name works
```

Some unzip tools add an extra folder around each of these. If so, move the inner folder up so it looks like the tree above.

**Windows:** double-click `INSTALL.exe` in the mod folder. If Windows shows "Windows protected your PC", choose More info > Run anyway.

**Linux / Steam Deck:** run `python3 install.py` in the mod folder.

Either way you get a new folder, "Fresh Tracks":

```
Games/
├── OpenTricky-0.1.13-win64/        unchanged
├── Fresh-Tracks-Mod/               can be deleted after installing
├── Fresh Tracks/                   NEW: the modded game
│   ├── OpenTricky.exe              start this one
│   ├── settings.ini
│   ├── README-MOD.txt
│   ├── CREDITS-TORRES.txt
│   └── bin/
│       ├── SSX Tricky.exe
│       ├── torres.pak
│       ├── garibaldi-next.pak
│       ├── torres/
│       ├── ui/
│       └── ...
└── SSX Tricky (USA).xiso.iso       keep it here, the game reads it
```

Start `OpenTricky.exe` in the "Fresh Tracks" folder. In Linux, run with `wine` or add `OpenTricky.exe` from the new folder to Steam as a non-Steam game and force a Proton version.

The original OpenTricky install is not modified.

## How to remove

Delete the "Fresh Tracks" folder.

## Known issues

- `INSTALL.exe` has only been tested through Proton/Wine, not on a real Windows PC.

## How it works

The mod does not include the game program or the disc. In the download, `mod/game.patch` and `mod/launcher.patch` hold only the differences from the original OpenTricky 0.1.13 programs, and the installer applies them to a copy. The new tracks, models and sounds are ordinary files in `mod/files`.

## Credits

- [OpenTricky](https://github.com/GiZcesi/OpenTricky), which this mod is built on
- Models and textures from [Poly Haven](https://polyhaven.com) (CC0) and terrain data from AWS Terrain Tiles. The full list is in `mod/files/CREDITS-TORRES.txt` in the download.
- SSX Tricky belongs to Electronic Arts. This is a fan project with no connection to EA, and Torres is a tribute, not a map of the real place.
