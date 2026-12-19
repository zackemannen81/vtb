# Thorium-based Chromium browser repository

This repository contains Thorium, a cross-platform Chromium fork, maintained
here as the `vtb` source fork. It is a browser source and build repository;
the repository name alone does not establish a different product name or
release identity.

The current Chromium revision selected by `version.py` is `159.0.8154.74`.
Thorium-specific overlays and patches are applied by the repository's setup
workflow. See the technical documentation before preparing or modifying a
Chromium checkout.

## Start here

- [Documentation index](docs/README.md)
- [Current repository status](docs/CURRENT_STATUS.md)
- [System and build overview](docs/SYSTEMDOC.md)
- [Linux build guide](docs/BUILDING.md)
- [Windows build guide](docs/BUILDING_WIN.md)
- [macOS build guide](docs/BUILDING_MAC.md)
- [Windows cross-build guide](docs/BUILDING_WIN_CROSS.md)
- [ARM and Android build guide](arm/README.md)
- [Patch inventory](docs/PATCHES.md)

The build guides describe checkout, synchronization, setup and build commands,
including operations that can change a Chromium checkout. Review the relevant
guide and script help before using those commands, especially when local source
work must be preserved.

## Repository license files

Both [`LICENSE`](LICENSE) and [`LICENSE.md`](LICENSE.md) are tracked, and their
license texts conflict. The repository-level license status is unresolved;
see [Current Status](docs/CURRENT_STATUS.md). This README does not resolve that
conflict.
