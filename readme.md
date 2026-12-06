# Extra Battle Backgrounds

This is Yo-kai Watch 2: Psychic Specters mod that introduces extra battle backgrounds to PvP battles.

## Overview

This project focuses on letting people select more battle stages by allowing players to use backgrounds that normally appear in other parts of the game.
(And also removing restrictions to use other normal battle background that require to be unlocked in vanilla game)

The mod currently modifies the online battle stage-selection system to support additional MapIDs, stage names, and background music associations.

## Features

- Additional battle backgrounds available in PvP Battle mode.
- Custom stage names in the selection menu.
- Background music associations for added stages.

## Known Issues

- Added backgrounds do not yet have their own thumbnails in the stage-selection menu.
- The game may freeze when cancelling an online matchmaking search.
- Added backgrounds are currently available through the Battle app but not through the Friend List application.

See the [Issues](../../issues) page for details and progress.

## Repository structure

This repository is divided into two main directories:

- **`src/`** – Contains the files required to build and install the mod using YWML. This directory follows the structure expected by the tool.
- **`assets/`** – Contains the resources I've worked on, modified, or created during development. This includes XQ scripts, compiled scripts, images, and other game resources. These files are primarily intended for development and reference.

## Current Status

The mod is currently in an experimental testing stage.

| Feature | Status | Notes |
|---|---|---|
| Additional backgrounds in Battle app | Working | Backgrounds appear during online battles |
| Stage selection thumbnails | Not supported yet | Added backgrounds currently display placeholder icons |
| Cancelling matchmaking search | Being fixed | The game may freeze when returning from online search |
| Friend List battles | Not supported yet | Additional backgrounds are currently only available through the Battle app |

Please report any bugs or unexpected behaviour through the repository's [Issues](../../issues) page.


## Installation

This project uses [YWML](https://github.com/SuperTavor/YWML) for installation.

Information on how to install mods using YWML can be found on their GitHub page (link above).

The `src/` directory contains the files prepared for use with YWML.

## Development

The project includes XtractQuery source files, configuration resources, and documentation describing how to add additional battle backgrounds.

See [docs/ADDING-BACKGROUNDS.md](docs/ADDING-BACKGROUNDS.md) for technical instructions.

## Contributing

Suggestions, bug reports, and contributions are welcome!

Please open an issue before submitting major changes.

## Credits

- Hilwin – Project development and reverse engineering.
- YW Modding Zone – Tools, documentation, and research contributions.

## Disclaimer

This is an unofficial fan-made modification. Yo-kai Watch and its assets belong to their respective rights holders.