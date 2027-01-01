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
| HA Panel, a touch panel for Home Assistant, from the box to an AI agent: its seven tabs, your entities, notices and sounds, security, checks and limits (2026-12-28) | [13:45](https://www.youtube.com/watch?v=gE4GsYc86Cs) | [14:17](https://www.youtube.com/watch?v=kAg0CeIkCDk) |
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
| [copper-and-code-link](https://github.com/Copper-And-Code/copper-and-code-link) | WiFi and Bluetooth for a board that has neither, through a Raspberry Pi Pico W on a UART. Experimental: tried on one STM32H7_CORE V1.3 with one Pico W |
| [copper-and-code-studio](https://github.com/Copper-And-Code/copper-and-code-studio) | The visual GUI builder, with simulator and MCP server |
| [copper-and-code-studio-web](https://github.com/Copper-And-Code/copper-and-code-studio-web) | The GUI builder in the browser |
| [copper-and-code-enclosures](https://github.com/Copper-And-Code/copper-and-code-enclosures) | Parametric, 3D-printable cases for the boards |
| [stm32h7-boards-docs](https://github.com/Copper-And-Code/stm32h7-boards-docs) | Photos, schematics and notes on low-cost STM32H743 boards |
| [velxio](https://github.com/Copper-And-Code/velxio) | A fork of [Velxio](https://github.com/davidmonterocrespo24/velxio) that runs the board firmware on emulated chips |

Built on [omnipython-lvgl](https://github.com/PyDevices/omnipython-lvgl) (contributor:
[#6](https://github.com/PyDevices/omnipython-lvgl/pull/6),
[#58](https://github.com/PyDevices/omnipython-lvgl/pull/58),
[#60](https://github.com/PyDevices/omnipython-lvgl/pull/60)). The Studio and the Studio Web 0.10.2,
the firmware v0.1.20 of the MCU boards and the `main` of the Linux boards build PyDevices' release
[v9.6.4](https://github.com/PyDevices/omnipython-lvgl/releases/tag/v9.6.4) of 2026-12-28
(`4e54885`), from PyDevices' repository and unchanged: it has both fixes of ours that the fork was
kept for ([#58](https://github.com/PyDevices/omnipython-lvgl/pull/58) and
[#60](https://github.com/PyDevices/omnipython-lvgl/pull/60), merged on 2026-12-14). The Studio and
the Studio Web up to 0.10.0 and the firmware up to v0.1.19 were on the one before, PyDevices'
release 9.6.3 taken from [the Copper-And-Code
fork](https://github.com/Copper-And-Code/omnipython-lvgl) (`2e14f26`), which adds the first fix.

## What works with what

The current releases, checked on 2027-01-01 in the files named under the table, at the tag of each
release (the Linux boards have no release: their `main`).

| | Studio | MCU firmware | Linux boards | `CONTRACT` | MicroPython | Binding (omnipython-lvgl) | LVGL |
|---|---|---|---|---|---|---|---|
| Studio 0.10.2 | 0.10.2 | Install Firmware and the four kits: v0.1.20 | | 1 | v1.29.0 | `4e54885`, PyDevices' `v9.6.4` | 9.6.0 |
| Studio Web 0.10.2 | runs the core of 0.10.2 | Install Firmware: v0.1.20; it has no kits | | 1 | v1.29.0 | `4e54885`, PyDevices' `v9.6.4` | 9.6.0 |
| MCU boards v0.1.20 | | v0.1.20 | | 1 | v1.29.0, with one fix of MicroPython's backported | `4e54885`, PyDevices' `v9.6.4` | 9.6.0 |
| Linux boards, `main` | | | no release yet | 1 | v1.29.0 | `4e54885`, PyDevices' `v9.6.4` | 9.6 |

The Studio 0.10.2 gives a board its firmware in two ways, and both give v0.1.20. Install Firmware,
in the desktop Studio and in the Studio Web, downloads it. The four kits, which are files of the
desktop Studio's release, hold it: those of the ESP32-4848S040 and of the JC1060P470C-I-W-Y, and
the two drafts, of the STM32H7_CORE and of the RP2350-Touch-LCD-4. The Studio Web has no kits. So
a board that takes its firmware from the Studio is on 9.6.4, as the simulator is.

With v0.1.20, Install Firmware and a kit were tried on one board, the ESP32-4848S040, by the author
on 2027-01-01, from a desktop package built for the trial before the tag. Not tried: the other
three kits, Install Firmware on their boards, and Install Firmware of the Studio Web on any real
board.

The firmware
[v0.1.20](https://github.com/Copper-And-Code/copper-and-code-mcu-boards/releases/tag/v0.1.20) came
out on 2026-12-31, the same day as the Studio 0.10.1, which still offered v0.1.18; the Studio
installs it since 0.10.2, of the day after. It moves the binding to 9.6.4 and corrects the STM32
boards' display after a program stops the panel. One of its eight images, V13LINK, is experimental
since v0.1.19: the STM32H7_CORE V1.3 with WiFi and Bluetooth through a Raspberry Pi Pico W, with the
modules of the [Copper and Code Link](https://github.com/Copper-And-Code/copper-and-code-link)
0.7.0.

The binding moved to 9.6.4, with the same LVGL, on the MCU boards on 2026-12-29
([#29](https://github.com/Copper-And-Code/copper-and-code-mcu-boards/pull/29)), and on the Studio
([#38](https://github.com/Copper-And-Code/copper-and-code-studio/pull/38)) and the Linux boards
([#6](https://github.com/Copper-And-Code/copper-and-code-linux-boards/pull/6)) on 2026-12-31.
What was tried with it, as those three pull requests say:

- **MCU boards:** the eight images build. On five boards, the STM32H7_CORE V1.3 and V1.0, the
  RP2350-Touch-LCD-4, the ESP32-4848S040 and the JC1060P470C-I-W-Y: LVGL after 19 soft resets in a
  row, Ctrl-C 60 of 60 in three situations, 15 minutes with 0 errors, speed as before, LVGL out
  of memory, and colours, touch and an LVGL button by hand
  ([log](https://github.com/Copper-And-Code/copper-and-code-mcu-boards/blob/main/docs/log/opl-9.6.4-2026-12-29.md)).
  Not tried: the DEV190806042 and the FK743M5-XIH6.
- **Studio:** on a PC, with runtimes built from clean clones: 2055 tests, with the browser ones in
  Chromium and the Windows runtime under Wine; the self-test, 127 of 127; 78 pages of the examples
  drawn by the old and the new runtime, the same pixels. Not tried on a real Windows or on a board.
- **Linux boards:** built with the SDK and for a PC, where the smoke test, the host tests and the
  Ctrl-C test pass with a stand-in for the screen. Not tried on the boards yet.

The firmware releases before v0.1.20 already had both our fixes, through the fork and a patch. Of the
other corrections of 9.6.4 the Studio's changelog names one that a board has only with a firmware
built on 9.6.4, v0.1.20 or later: `set_style_transition(None)` and `set_transition(None)` remove the
transition.

Earlier releases: the Studio 0.10.1 and 0.10.0 and the Studio Web 0.10.0 offered the firmware
v0.1.18 with Install Firmware, and the Studio v0.1.15 and v0.1.16 in its kits (the Studio 0.10.1
with the simulator already on 9.6.4, the 0.10.0 of both on our fork; there is no Studio Web 0.10.1);
the Studio and the Studio Web 0.9.12 and 0.9.11 v0.1.15, the Studio and the Studio Web 0.9.10
v0.1.14, the Studio 0.9.9 v0.1.12. The firmware from v0.1.12 to v0.1.19 is on our fork of 9.6.3
(`2e14f26`), with the second fix as a patch, and on the same MicroPython tag, LVGL and contract as
v0.1.20; up to v0.1.15 without the backported fix.

Sources:

- Studio 0.10.2: the version, `copper_and_code_studio/__init__.py`; the firmware of Install
  Firmware, `RELEASE` in `copper_and_code_studio/device/firmware.py`, where the profile of the
  JC1060P470C-I-W-Y is too; the firmware of each kit, `firmware` in `tools/kits/<kit>.json` and
  the table of the files in the notes of the release, which marks the two drafts; MicroPython, the
  binding and LVGL, `docs/target.md`; the contract, `docs/stack.md` (layer 4), all in
  [copper-and-code-studio](https://github.com/Copper-And-Code/copper-and-code-studio) at
  `v0.10.2` (`155d82d`). What was tried with its packages, on a board and on Windows, is in the
  notes of the release and in `docs/status.md` at the same tag; the firmware of the releases
  before it, in the `CHANGELOG.md`.
- Studio Web 0.10.2: its `upstream` submodule at the tag `v0.10.2` (`4a95c0b`) is the Studio at
  `v0.10.2` (`155d82d`), in
  [copper-and-code-studio-web](https://github.com/Copper-And-Code/copper-and-code-studio-web).
  GitHub records the site as deployed from that tag on 2027-01-01, and the site's service worker
  names `v0.10.2`. The firmware it offers, MicroPython, the binding, LVGL and the contract are
  those of the Studio core it runs; the notes of its release name the firmware v0.1.20 and
  omnipython-lvgl 9.6.4, and say what was not tried on a board. Its release has no files and its
  documents name no kit. Its `main` has the same submodule.
- MCU boards v0.1.20: MicroPython and the binding, `MPY_REF` and `OPL_SHA` in `scripts/build.sh`
  and `scripts/build_esp32.sh`; the backported fix, MicroPython's `7a7fac7`, in
  `patches/micropython/0006-gc-realloc-last-used-block.patch` and in the notes of the release v0.1.16;
  LVGL, `docs/target.md`; the contract, `CONTRACT` in `python/display_driver.py`, all in
  [copper-and-code-mcu-boards](https://github.com/Copper-And-Code/copper-and-code-mcu-boards) at
  `v0.1.20` (`2d30b65`). What was tried on a board is in the status of that repository's README and in
  the notes of the release: the images of the ESP32-4848S040, the JC1060P470C-I-W-Y, the
  RP2350-Touch-LCD-4 and the STM32H7_CORE V1.0 were tried in a build of 2026-12-29 that differs only
  by the build date; the V1.3 ran the same code without the correction of the panel; the images of
  the DEV190806042 and the FK743M5-XIH6 were not tried.
- Linux boards: MicroPython, the binding and LVGL, `MPY_REF`, `OPL_URL` and `OPL_SHA` in
  `scripts/build_mp135.sh`; the contract, `CONTRACT` in `python/linux/display_driver.py`, in
  [copper-and-code-linux-boards](https://github.com/Copper-And-Code/copper-and-code-linux-boards)
  at `main` (`e47ade4`). Its only tag, `mp135-v0.1`, predates omnipython-lvgl.
- The binding: the release
  [v9.6.4](https://github.com/PyDevices/omnipython-lvgl/releases/tag/v9.6.4) of
  PyDevices/omnipython-lvgl is the commit `4e54885`, and its notes name #58 and #60.
- What was tried with 9.6.4: the texts of the three pull requests linked above and the messages
  of their commits (`2d30b65`, `ae86e42`, `5588093`).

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

Copper and Code is a personal project by Nunzio Raciti. Its author works at
STMicroelectronics, which makes some of the chips used here; the project is not part of
that work and uses public documentation only. It is not sponsored or endorsed by ST or
by any other manufacturer of the boards and chips named here; their names only identify
the hardware. Opinions are the author's own.

It is not affiliated with or endorsed by MicroPython, LVGL, PyDevices or Velxio, whose
names belong to their owners.

Contact: copper.e.code@gmail.com
