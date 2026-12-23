# Copper and Code

A visual GUI builder and firmware for low-cost touch boards, written by directing AI agents, with every claim checked on real hardware.

The landing page of Copper and Code: a modern retrocomputer, open source. MicroPython
and LVGL on low-cost touch-screen boards, a visual GUI builder with a simulator, and an MCP server
for AI agents.

**Site: <https://copper-and-code.github.io/copper-and-code/>** (English and Italian; add `#it` or
`#en` to the address to choose).

## Why it exists

Between an idea and a board with its screen on there are usually two obstacles. The page says in
full how the project takes them out of the way, and what is still needed:
[Why it exists](https://copper-and-code.github.io/copper-and-code/#why).

- **No toolchain to install.** The Studio starts from one package, with no Python and no compiler
  to install, or opens in the browser (experimental). The firmware of the seven boards with a
  microcontroller is already built, in the releases. An app goes to the board as bytecode.
- **You describe an interface, you do not compile it.** Draw it in the Studio and write the
  handlers in Python, or describe it to an AI agent, which works through the MCP server of the
  Studio; press F5 and it runs in the simulator. The software costs nothing: the Studio is
  GPL-3.0-or-later and the code it generates for your project is MIT.

## Videos

On YouTube, on the channel
[Copper and Code · Nunzio Raciti](https://www.youtube.com/@NunzioRaciti). Each video is in English
and in Italian.

| Video | English | Italiano |
|---|---|---|
| Edit a touch game without fighting the toolchain: the fifteen puzzle, from the designer to the board (2026-12-19) | [1:45](https://www.youtube.com/watch?v=mNyLDYIYDIU) | [1:46](https://www.youtube.com/watch?v=aRZs8wc4LxI) |
| Touch screens made easy: why the project exists, the repositories, the Studio, the AI agent, the Linux boards (2026-12-17) | [10:02](https://www.youtube.com/watch?v=KPLR7eTjJG4) | [10:40](https://www.youtube.com/watch?v=mn8C8u6VhzM) |

All the videos [in English](https://www.youtube.com/playlist?list=PLX_7o6D-9lD4) and
[in Italian](https://www.youtube.com/playlist?list=PLWEg_nz816jc). A video says what was true on
its day: the numbers of the page and of the repositories are the current ones.

## The projects

| Repository | What it is |
|---|---|
| [copper-and-code-mcu-boards](https://github.com/Copper-And-Code/copper-and-code-mcu-boards) | MicroPython + LVGL firmware for ESP32-S3, ESP32-P4, RP2350 and STM32 boards |
| [copper-and-code-linux-boards](https://github.com/Copper-And-Code/copper-and-code-linux-boards) | The same for Linux boards |
| [copper-and-code-studio](https://github.com/Copper-And-Code/copper-and-code-studio) | The visual GUI builder, with simulator and MCP server |
| [copper-and-code-studio-web](https://github.com/Copper-And-Code/copper-and-code-studio-web) | The GUI builder in the browser |
| [copper-and-code-enclosures](https://github.com/Copper-And-Code/copper-and-code-enclosures) | Parametric, 3D-printable cases for the boards |
| [stm32h7-boards-docs](https://github.com/Copper-And-Code/stm32h7-boards-docs) | Photos, schematics and notes on low-cost STM32H743 boards |
| [velxio](https://github.com/Copper-And-Code/velxio) | A fork of [Velxio](https://github.com/davidmonterocrespo24/velxio) that runs the board firmware on emulated chips |

Built on [omnipython-lvgl](https://github.com/PyDevices/omnipython-lvgl) (contributor:
[#6](https://github.com/PyDevices/omnipython-lvgl/pull/6),
[#58](https://github.com/PyDevices/omnipython-lvgl/pull/58),
[#60](https://github.com/PyDevices/omnipython-lvgl/pull/60)), taken from
[the Copper-And-Code fork](https://github.com/Copper-And-Code/omnipython-lvgl).
On the Studio, the MCU boards and the Linux boards it is PyDevices' release 9.6.3 with one fix of
ours, which PyDevices merged on 2026-12-14
([pull request #58](https://github.com/PyDevices/omnipython-lvgl/pull/58)), with a second one that
the MCU boards apply as a patch ([#60](https://github.com/PyDevices/omnipython-lvgl/pull/60),
merged the same day). Both are in PyDevices' pre-releases v9.6.4.dev1, dev2 and dev3, not yet in a
final release: the boards stay on the fork until one has them (`docs/decisions.md` of
copper-and-code-mcu-boards).

## What works with what

The current releases, checked on 2026-12-23 in the files named under the table, at the tag of each
release (the Linux boards have no release: their `main`).

| | Studio | MCU firmware | Linux boards | `CONTRACT` | MicroPython | Binding (omnipython-lvgl) | LVGL |
|---|---|---|---|---|---|---|---|
| Studio 0.9.12 | 0.9.12 | offers v0.1.15 | | 1 | v1.29.0 | `2e14f26`, tag `v9.6.3-cac.1` | 9.6.0 |
| Studio Web 0.9.12 | runs the core of 0.9.12 | offers v0.1.15 | | 1 | v1.29.0 | `2e14f26`, tag `v9.6.3-cac.1` | 9.6.0 |
| MCU boards v0.1.17 | | v0.1.17 | | 1 | v1.29.0, with one fix of MicroPython's backported | `2e14f26`, tag `v9.6.3-cac.1` | 9.6.0 |
| Linux boards, `main` | | | no release yet | 1 | v1.29.0 | `2e14f26` (`v9.6.3-cac.1`) | 9.6 |

The Studio 0.9.12 offers the firmware v0.1.15: it has no profile for the board that v0.1.16 added,
the JC1060P470C-I-W-Y. On the Studio's `main` the profile is there and Install Firmware gives
v0.1.16, in no release yet. The firmware v0.1.17 came out after both, on 2026-12-23, with two
corrections of the display driver; for now it is only on
[its release page](https://github.com/Copper-And-Code/copper-and-code-mcu-boards/releases/tag/v0.1.17).

Earlier releases: the Studio and the Studio Web 0.9.11 offered the firmware v0.1.15 too, the
Studio and the Studio Web 0.9.10 v0.1.14, the Studio 0.9.9 v0.1.12; the firmware from v0.1.12
to v0.1.16 is on the same binding, MicroPython tag, LVGL and contract as v0.1.17, up to v0.1.15
without the backported fix.

Sources:

- Studio 0.9.12: the version, `copper_and_code_studio/__init__.py`; the firmware it offers,
  `RELEASE` in `copper_and_code_studio/device/firmware.py`; MicroPython, the binding and LVGL,
  `docs/target.md`; the contract, `docs/stack.md` (layer 4), all in
  [copper-and-code-studio](https://github.com/Copper-And-Code/copper-and-code-studio) at
  `v0.9.12` (`ac5480f`). What its `main` has, the `Unreleased` part of its `CHANGELOG.md`.
- Studio Web 0.9.12: its `upstream` submodule at the tag `v0.9.12` is the Studio at `v0.9.12`
  (`ac5480f`), in
  [copper-and-code-studio-web](https://github.com/Copper-And-Code/copper-and-code-studio-web).
  Its `docs/status.md` records the site as deployed from that tag on 2026-12-19.
  The firmware it offers, MicroPython, the binding, LVGL and the contract are those of the Studio
  core it runs.
- MCU boards v0.1.17: MicroPython and the binding, `MPY_REF` and `OPL_SHA` in `scripts/build.sh`
  and `scripts/build_esp32.sh`; the backported fix, MicroPython's `7a7fac7`, in
  `patches/micropython/0006-gc-realloc-last-used-block.patch` and in the notes of the release v0.1.16;
  LVGL, `docs/target.md`; the contract, `CONTRACT` in `python/display_driver.py`, all in
  [copper-and-code-mcu-boards](https://github.com/Copper-And-Code/copper-and-code-mcu-boards) at
  `v0.1.17`. What was tried on a board with it is in the status of that repository's README: four
  of its seven images, not those of the STM32H7_CORE V1.0, the DEV190806042 and the FK743M5-XIH6.
- Linux boards: MicroPython, the binding and LVGL, `MPY_REF` and `OPL_SHA` in
  `scripts/build_mp135.sh`; the contract, `CONTRACT` in `python/linux/display_driver.py`, in
  [copper-and-code-linux-boards](https://github.com/Copper-And-Code/copper-and-code-linux-boards)
  at `main` (`43ceac9`). Its only tag, `mp135-v0.1`, predates omnipython-lvgl.

## This repository

`index.html` is the whole page: one self-contained file with both languages, its styles, its
script and its two typefaces. It loads nothing from other sites and sets no cookies. To change the
page, edit that file; each text is a pair of `<span lang="en">` and `<span lang="it">`.

Every number on the page comes from the README or the documentation of one of the repositories
above. When a number changes there, change it here.

## Licence

The page (text, layout and illustrations) is © 2026 Nunzio Raciti, licensed under
[Creative Commons Attribution 4.0 International](LICENSE). The covers of the videos, which the
page shows as pictures, are © 2026 Nunzio Raciti and are not under that licence.

The embedded typefaces, VT323 and Atkinson Hyperlegible Next, are under the SIL Open Font License
1.1: see [OFL-VT323.txt](OFL-VT323.txt) and
[OFL-Atkinson-Hyperlegible-Next.txt](OFL-Atkinson-Hyperlegible-Next.txt).

The names of other projects, products and companies belong to their owners and are not covered by
this licence.

## About

Copper and Code is a personal project by Nunzio Raciti. The author works at STMicroelectronics;
the project is not part of that work, and ST does not sponsor or endorse it. Opinions are the
author's own.

It is not affiliated with or endorsed by MicroPython, LVGL, PyDevices, Velxio or the makers of
the boards and chips, ST included.

Contact: copper.e.code@gmail.com
