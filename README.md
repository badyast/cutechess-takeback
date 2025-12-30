# Cute Chess - Modified Version with Takeback Feature

> **Note:** This is a modified version of [Cute Chess](https://github.com/cutechess/cutechess) with additional features.
> All modifications are released under the same GPLv3+ license as the original project.

## Added Features

### Takeback Move Functionality
This version adds the ability to take back moves during gameplay:

- **Keyboard Shortcut:** `Ctrl+T`
- **Menu:** Game → Takeback Move
- **Smart Takeback:** When playing against an engine, automatically takes back both moves (your move + engine response)
- **Unlimited:** Can take back multiple times to the start position
- **Human Turn Only:** Takeback is only available when it's the human player's turn

This feature is particularly useful for:
- Testing chess engines in an interactive way
- Exploring different variations without restarting the game
- Learning and experimenting with positions

---

# Original Cute Chess README

![GitHub CI](https://github.com/cutechess/cutechess/workflows/build%20cutechess/badge.svg)

Cute Chess is a graphical user interface, command-line interface and a library
for playing chess. Cute Chess is written in C++ using the [Qt
framework](https://www.qt.io/).

## Installation

### Binaries

See the [Releases](https://github.com/cutechess/cutechess/releases) page.

### Building from source

Cute Chess requires Qt 5.15 or greater, a compiler with C++11 support and `cmake`.
Cute Chess depends on the following Qt 5 modules:

* qt5-widgets
* qt5-svg
* qt5-concurrent
* qt5-printsupport
* qt5-testlib (optional: unit tests)

Run these commands:

    $ mkdir build
    $ cd build
    $ cmake ..
    $ make

Documentation is available as Unix manual pages in the `docs/` directory.

For detailed build instruction for various operating systems, see the
[Building from source](https://github.com/cutechess/cutechess/wiki/Building-from-source)
wiki page.

## Running

The `cutechess` program is the graphical user interface of Cute Chess.
It can be run either from command-line or from your desktop environment's
application launcher.

The `cutechess-cli` program is the command-line interface for playing
games between chess engines. For example, to play ten games between two Sloppy
engines (assuming `sloppy` is in PATH) with a time control of 40 moves in 60
seconds:

    $ cutechess-cli -engine cmd=sloppy -engine cmd=sloppy -each proto=xboard tc=40/60 -rounds 10

See `cutechess-cli -help` for descriptions of the supported options or manuals
for full documentation.

## License

Cute Chess is released under the GPLv3+ license except for the components in
the `projects/lib/components` and `projects/gui/components` directories which
are released under the MIT License.

## Credits

Cute Chess was written by Ilari Pihlajisto, Arto Jonsson and [contributors](https://github.com/cutechess/cutechess/graphs/contributors)

### Modifications

Takeback feature added by badyast (2025)
