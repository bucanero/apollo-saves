# Apollo Save Game Database

[![License][img_license]][app_license]
![PS1 Titles](https://img.shields.io/github/directory-file-count/bucanero/apollo-saves/PS1?label=PS1%20Games&type=dir)
![PS2 Titles](https://img.shields.io/github/directory-file-count/bucanero/apollo-saves/PS2?label=PS2%20Games&type=dir)
![PS3 Titles](https://img.shields.io/github/directory-file-count/bucanero/apollo-saves/PS3?label=PS3%20Games&type=dir)
![PS4 Titles](https://img.shields.io/github/directory-file-count/bucanero/apollo-saves/PS4?label=PS4%20Games&type=dir)
![PSP Titles](https://img.shields.io/github/directory-file-count/bucanero/apollo-saves/PSP?label=PSP%20Games&type=dir)
![PSV Titles](https://img.shields.io/github/directory-file-count/bucanero/apollo-saves/PSV?label=PS%20Vita%20Games&type=dir)
![DC Titles](https://img.shields.io/github/directory-file-count/bucanero/apollo-saves/DC?label=Dreamcast%20Games&type=dir)

## Introduction

The online save database project is part of [Apollo Save Tool](https://github.com/bucanero/apollo-ps3):
 - [PlayStation 2](https://github.com/bucanero/apollo-ps2) version
 - [PlayStation 3](https://github.com/bucanero/apollo-ps3) version
 - [PlayStation 4](https://github.com/bucanero/apollo-ps4) version
 - [PlayStation Portable](https://github.com/bucanero/apollo-psp) version
 - [PlayStation Vita](https://github.com/bucanero/apollo-vita) version
 - [SEGA Dreamcast](https://github.com/bucanero/apollo-dc) version

#### Contents:

 - [Introduction](#introduction)
 - [Exporting a save](#exporting-a-save)
 - [Uploading a save](#uploading-a-save)
 - [Advanced](#advanced)
    - [Database structure](#database-structure)
    - [Uploading a save by pull request](#uploading-a-save-by-pull-request)
    - [Dreamcast saves](#dreamcast-saves)
 - [License](#license)

## Exporting a save

To start, I'll assume you already have the latest version of Apollo installed. You'll also need a USB drive (FAT32) connected to your PS3 to save the exported `.zip` file.

**Steps:**

 - Within the app, browse your HDD/USB saves
 - Select the save-game you want to export
 - From the options, select `Export save game to Zip`
 - Next, select to which USB port you want to save (USB 0 or 1).
 - Wait for the `.zip` export file to be generated.

If everything went well, you'll have the exported `.zip` file ready on your USB storage device here:
`/PS3/EXPORT/XXXXXXXX.zip`

In the `EXPORT` folder you'll also find a `saves.txt` file, listing all exported `.zip`s with their Title-IDs and the save-game names.

## Uploading a save

To upload the zipped save file and share it with the community:

The simple way is to create a [GitHub issue](https://github.com/bucanero/apollo-saves/issues/new/choose) with the provided template, then you can write down the save description and upload the Zip file directly there (just drag&drop the `.zip`): https://github.com/bucanero/apollo-saves/issues/new/choose

### Alternative

If you don't know about GitHub (forks, pull requests, etc.), don't worry. Just upload the `.zip` file you created to [Mediafire](http://www.mediafire.com) or any other file-sharing service, then just send me [a message here](http://www.bucanero.com.ar) with the link and information/description so I can add it.

## Advanced

### Database structure

The database structure is simple:
 - There is one folder per platform: `PS1`, `PS2`, `PS3`, `PS4`, `PSP`, `PSV` (PS Vita) and `DC` (Dreamcast).
 - Each game has a folder, named with its ID:
    - PS3, PS4, PSP, PS Vita: the TITLE-ID (e.g. `BLUS12345`, `CUSA12345`)
    - PS1, PS2: the disc serial (e.g. `SLUS20278`)
    - Dreamcast: the disc product number (e.g. `MK-51064`, `T-9702N`), see [Dreamcast saves](#dreamcast-saves)
 - game saves are stored in `.zip` files inside the game's folder.
 - The Zip filename must be `XXXXXXXX.zip`, where **X** can be a number from `0` to `9`. (`.zip` extension lowercase). Dreamcast saves keep their original file names.
 - The Zip file must contain the save-game folder and data. (e.g. `MYGAME-DATA/*`)
 - Each folder has a `saves.txt` file that lists the available saves, with the description.
 - Each platform folder has a `games.txt` file that lists all the games/title-id's available.

**Note:** if the explanation is a bit confusing, please [browse the database](https://github.com/bucanero/apollo-saves/) and it should be self-explanatory.


### Uploading a save by pull request

If you're an advanced GitHub user, you can also:
 - Fork the project https://github.com/bucanero/apollo-saves
 - Add your save `12345678.zip` to the `BLES00000` folder
 - Edit `saves.txt` in the folder, adding `12345678.zip` with a short description
 - Submit the changes with a Pull Request
 - Then I'll merge the changes and the saves will be available to every user.

### Dreamcast saves

The `DC` folder is generated: don't edit it by hand, as the next sync overwrites it.

 - The saves come from the [dreamcast-saves](https://github.com/bucanero/dreamcast-saves) repository (VMI/VMS pairs, one folder per game), included here as a git submodule in `_sources/dreamcast-saves`.
 - [`tools/gen_dc.py`](tools/gen_dc.py) converts them to the database layout:
    - each save becomes a `.zip` with its `.vmi` and `.VMS` files
    - `saves.txt` lines are `xyz.zip=(VMU_FILENAME) description`
    - `icon0.png` is the game's VMU icon
 - Game folders use the disc product number from the [Redump](http://redump.org/) Dreamcast datfile:
    - [`tools/dc_titles.tsv`](tools/dc_titles.tsv) maps each dreamcast-saves game folder to its product number and title. A game released in several regions uses its US number, else the Japanese one. Games not listed there keep their dreamcast-saves folder name.
    - [`tools/dc_regions.tsv`](tools/dc_regions.tsv) sends some saves to another release, by VMU file name or description (e.g. Japanese or European saves of a game).
 - The `Sync Dreamcast saves` workflow (Actions tab, run manually) updates the submodule to the latest dreamcast-saves, runs `gen_dc.py` and commits the result.

To add or fix Dreamcast saves, change the [dreamcast-saves](https://github.com/bucanero/dreamcast-saves) repository, then run the sync workflow. To change a game's ID or title, edit `tools/dc_titles.tsv` or `tools/dc_regions.tsv` and run the sync.

To generate the folder locally (needs [Pillow](https://pypi.org/project/pillow/)):

```
git submodule update --init
python3 tools/gen_dc.py _sources/dreamcast-saves DC
```

## License


[Apollo Save Tool](https://github.com/bucanero/apollo-saves/) Online Database - Copyright (C) 2020-2026 [Damian Parrino](https://twitter.com/dparrino)

This program is free software: you can redistribute it and/or modify
it under the terms of the [GNU General Public License][app_license] as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

[app_license]: https://github.com/bucanero/apollo-saves/blob/master/LICENSE
[img_license]: https://img.shields.io/github/license/bucanero/apollo-saves.svg?maxAge=2592000
