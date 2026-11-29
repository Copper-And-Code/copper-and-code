# Copper and Code

The landing page of Copper and Code: a modern retrocomputer, completely open source. MicroPython
and LVGL on low-cost touch-screen boards, a visual GUI builder with a simulator, and an MCP server
for AI agents.

**Site: <https://copper-and-code.github.io/copper-and-code/>** (English and Italian; add `#it` or
`#en` to the address to choose).

## The projects

| Repository | What it is |
|---|---|
| [copper-and-code-mcu-boards](https://github.com/Copper-And-Code/copper-and-code-mcu-boards) | MicroPython + LVGL firmware for ESP32-S3, RP2350 and STM32 boards |
| [copper-and-code-linux-boards](https://github.com/Copper-And-Code/copper-and-code-linux-boards) | The same for Linux boards |
| [copper-and-code-studio](https://github.com/Copper-And-Code/copper-and-code-studio) | The visual GUI builder, with simulator and MCP server |
| [copper-and-code-studio-web](https://github.com/Copper-And-Code/copper-and-code-studio-web) | The GUI builder in the browser |
| [velxio](https://github.com/Copper-And-Code/velxio) | A fork of [Velxio](https://github.com/davidmonterocrespo24/velxio) that runs the board firmware on emulated chips |

The firmware is built on [omnipython-lvgl](https://github.com/PyDevices/omnipython-lvgl) by
PyDevices.

## This repository

`index.html` is the whole page: one self-contained file with both languages, its styles, its
script and its two typefaces. It loads nothing from other sites and sets no cookies. To change the
page, edit that file; each text is a pair of `<span lang="en">` and `<span lang="it">`.

Every number on the page comes from the README or the documentation of one of the repositories
above. When a number changes there, change it here.

## Licence

The page (text, layout and illustrations) is © 2026 Nunzio Raciti, licensed under
[Creative Commons Attribution 4.0 International](LICENSE).

The embedded typefaces, VT323 and Atkinson Hyperlegible Next, are under the SIL Open Font License
1.1: see [OFL-VT323.txt](OFL-VT323.txt) and
[OFL-Atkinson-Hyperlegible-Next.txt](OFL-Atkinson-Hyperlegible-Next.txt).

The names of other projects, products and companies belong to their owners and are not covered by
this licence.

## About

Copper and Code is a personal project by Nunzio Raciti. It is not affiliated with or endorsed by
MicroPython, LVGL, PyDevices, Velxio or the makers of the boards.

Contact: copper.e.code@gmail.com
