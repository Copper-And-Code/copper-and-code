# Decisions

Decisions about this repository (the landing page), newest last, with the reason.

## 2026-12-08: the fixes after the audit

- **The binding is named with its fork.** The page and the README say that omnipython-lvgl by
  PyDevices is taken from the Copper-And-Code fork, with one fix on the Studio, the MCU boards and
  the Linux boards "to be proposed upstream". Reason: the build scripts of the three repositories say so
  (`scripts/build.sh` of the MCU boards, `docs/target.md` of the Studio,
  `scripts/build_mp135.sh` of the Linux boards), and the pull request upstream is not open yet.
  When it is, the words "to be proposed" become "proposed", with its link.
- **Windows is described by the last package a person started.** That is 0.6.1; the package of
  0.9.9 was not started on a real Windows (decision D6 of the owner; `docs/status.md` of Studio,
  row "Portable Windows package").
- **The table "What works with what" has one row per release, and one for the Linux boards at
  `main`.** Reason: the Linux boards have no release; their only tag, `mp135-v0.1`, is older than
  the binding they build now. Every cell names its file, read at the tag of the release.
- **The number of tests of the Home Assistant panel follows its guide.** The guide said 23 + 18
  on 2026-12-01 and says 23 + 21 on 2026-12-08: the page says 44.
- **The Linux boards are on LVGL 9.6.** Their pull request #2, merged on 2026-12-08, moved
  `scripts/build_mp135.sh` to `OPL_SHA=2e14f26` (`v9.6.3-cac.1`), the commit of the Studio and the
  MCU boards: the page and the table say so, read at `main` (`796b766`).

## 2026-12-15: the fix of the fork is merged upstream

- **"Proposed upstream" becomes "merged upstream".** PyDevices merged the fix of the fork
  ([#58](https://github.com/PyDevices/omnipython-lvgl/pull/58)) on 2026-12-14, and with it the
  patch of LVGL's TLSF pools that the MCU boards apply
  ([#60](https://github.com/PyDevices/omnipython-lvgl/pull/60)). Both are in the pre-releases
  v9.6.4.dev1 and dev2, in no release yet: the page says so, and the boards stay on the fork
  (`docs/decisions.md` of copper-and-code-mcu-boards, 2026-12-15).
- **The table takes the Studio 0.9.11 and the MCU boards v0.1.15**, read at their tags
  (`v0.9.11`, `1d01eed`; `v0.1.15`, `f0a4883`): the same binding, MicroPython, LVGL and contract.
  The Studio Web row stays 0.9.10, the version published; the Linux boards row is not read again.

## 2026-12-15: the Windows package of 0.9.11

- **The page names the package of 0.9.11 as the one not started on a real Windows.** It is the
  package of the Studio's release 0.9.11, built from a clean clone of the tag; the last package a
  person started on a real Windows is still that of 0.6.1, as the entry of 2026-12-08 says (the
  Studio's `docs/status.md` says so in both of its Windows rows since the same day).

## 2026-12-15: the Studio Web row is 0.9.11

- **The entry above kept the Studio Web row at 0.9.10 as "the version published": that was no
  longer so.** The Studio Web has the tag `v0.9.11` (`8ec945c`, 2026-12-14), with its `upstream`
  submodule at the Studio's `v0.9.11` (`1d01eed`), and its `docs/status.md` records the site as
  deployed by the push of that tag the same day, with the published worker answering `v0.9.11`.
  The row now says 0.9.11 and the firmware v0.1.15, as the Studio's row.
- **Not checked for this entry:** the site as it is online. It shows no version on its page, so
  the row rests on the tag and on the Studio Web's own record of the deploy.

## 2026-12-17: the section "Why it exists"

- **A section on the problems the project solves, right after the hero.** The owner asked for it
  to be in view. Reason: the page said what the project is (a retrocomputer, six layers, one
  engine) and not why someone would need it. It changes the decision of 2026-12-01, which put
  the Home Assistant panel right after the hero: the panel is now the second section, and the
  link "New" of the hero still jumps to it.
- **Two obstacles only.** "No toolchain to install", and "You describe an interface, you do not
  compile it": the second title is the owner's, who had the MCP server in mind. Sharing, agents
  and Home Assistant keep their own sections.
- **Each card says what is usual, what is here, and what is still needed or what it costs.**
  "Usually" describes the common route in general words: no product is named and no price of
  another tool is given, because the page could not give a source for them.
- **The claims are those of the Studio's documents**, read at its `main` (`aeb5f29`, release
  0.9.11): `docs/getting-started.md` (the packages need neither Python nor a compiler; older
  Linux from the sources, with a compiler), `docs/manual.md` (the MicroPython compiler is in the
  package; the single-file executable; F5), `docs/boards.md` (esptool comes with the IDE,
  dfu-util does not), `docs/mcp.md` and `docs/mcp-demo.md` (a weather station from one sentence,
  in 24 calls), `LICENSING.md`. The six boards are the firmware files of the release `v0.1.15` of
  the MCU boards.
- **Two reserves are written in the cards**, as `docs/status.md` of the Studio has them: Install
  Firmware has not been tried on a board (the owner asked for this one to be written), and the
  board tools of the MCP server have not been tried on hardware.
- **"About 30 euros (December 2026)"** for the ESP32-S3 board with the 480x480 touch screen is
  the owner's figure, given on 2026-12-17. It has no source in a repository.

## 2026-12-19: the videos, and the facts of the releases of that day

- **The two videos are shown under the two cards of "Why it exists".** The owner asked for the
  YouTube channel and its first two videos to be on the page. They sit there because they are the
  proof of that section: the short one has "without fighting the toolchain" in its title, the long
  one starts with the chapter "Why". The short one comes first: it asks for less time.
- **Covers as pictures in the page, links to YouTube, no embedded player.** The page loads nothing
  from other sites, and a player would. The four covers (two videos, two languages) are the
  owner's files, reduced to 640x360 WebP: about 52 KB in all, 70 KB as text in the page. A line
  above them says that nothing comes from YouTube until a link is followed.
- **Each language links its own video**, with its own cover and length; the channel is in the
  footer and the two playlists under the covers. The videos were public on 2026-12-19: the pages
  of the four videos answer, and the two playlists list them.
- **The covers are kept out of the CC BY 4.0 licence of the page**, in the footer and in the
  README. They carry the logo, and the owner has not decided its licence: leaving them out can be
  undone, a licence given cannot. It is the owner's to confirm.
- **A date on each video, and one sentence in the README: a video says what was true on its day.**
  The long video says 51 tools in the MCP server; the page says 57, as the Studio 0.9.12 does.
- **Seven boards, 57 tools.** The firmware `v0.1.16` has seven images: it adds the
  JC1060P470C-I-W-Y (ESP32-P4, 7" 1024x600, 60.8 fps in the README of the MCU boards). The table
  has its row, with "not in a release of Studio yet": the Studio 0.9.12 has no profile for it and
  offers `v0.1.15`; its `main` has both. The RP2350 row says 57.8 fps, as measured on `v0.1.16`.
- **Install Firmware: what its code did, and what its window did not.** The Studio's
  `docs/status.md` says that the code, without its window, downloaded `v0.1.16` and wrote it on a
  JC1060P470C-I-W-Y, and that the window is not tried on any board. The card says both.
- **The Windows sentence names no latest version any more**: "none of the later ones has been
  started there yet". It was corrected at each release (0.9.9, 0.9.11). The Studio's status lists
  as started by a person only the packages of 0.6.0 and 0.6.1; it has no sentence on the package
  of 0.9.12, which its first lines say is published.
- **Boards without LVGL: one sentence in the layer of the Studio**, for the desktop only and with
  the one board it was tried on, a Raspberry Pi Pico. The Studio Web has them on its `main`, not on
  its site, so the page does not say it of the browser.
- **The binding is named as the owner's rule of 2026-12-15 asks**: "Built on omnipython-lvgl" with
  its link, and "contributor: #6, #58, #60" with theirs. #58 and #60 are in PyDevices'
  pre-releases v9.6.4.dev1 to dev3, checked against their merge commits; the last final release is
  v9.6.3.
- **Not done:** the enclosures are still only in the README; the hero keeps its illustration and
  its "New" link to the Home Assistant panel; the menu has no entry for the videos, which have
  the address `#videos`.

## 2026-12-23: the table takes the MCU boards v0.1.17

- **The MCU boards row is v0.1.17**, read at its tag (`39d3060`): the same binding, MicroPython with
  the same backported fix, LVGL and contract as v0.1.16. It corrects the display driver: a Ctrl-C
  that could be lost, and on the ESP32 boards a screen that could stop.
- **The other rows were read again the same day** and have not changed: the Studio and the Studio
  Web 0.9.12, which offer the firmware v0.1.15, and the Linux boards' `main` (`43ceac9`).
- **The page does not change.** Its frame rates are still those in the README of the MCU boards, and
  "Firmware since v0.1.16; not in a release of Studio yet" is still true of the JC1060P470C-I-W-Y.

## 2026-12-23: "open source", not "completely open source"

- **The headline, the description of the page, the text of the social card and the first line of
  the README say "open source", without "completely".** The owner asked for it: the firmware
  images of the releases hold parts of others that are not open source in the usual sense. The
  lede keeps "open source from the display registers up", as the owner asked.
- **One sentence under the licences, in "For evaluators", says which parts.** Read on 2026-12-23
  in copper-and-code-mcu-boards at `main` (`b3bb697`): the "License" section of its README, the
  folder `licenses/` and `scripts/licenses.py`.
  - In the four STM32 images: STMicroelectronics' USB device library (MicroPython's
    `ports/stm32/usbdev`), under the MCD-ST Liberty SW License Agreement V2 (SLA0044). Its clause 4
    lets it run only on devices made by or for ST; its clause 5 keeps it out of open-source terms.
  - In the image of the ESP32-4848S040 (ESP32-S3): Espressif's Wi-Fi, PHY and Bluetooth libraries.
    That README gives their licence, Apache-2.0. That they come as binaries without source is in
    Espressif's own repositories: `esp32-wifi-lib` ("binary libraries ... provided under ... the
    Apache License 2.0", "Object" form), `esp-phy-lib` and `esp32-bt-lib` ("precompiled
    libraries"). The image of the ESP32-P4 board links no radio library: its Wi-Fi runs on the
    ESP32-C6 of the board (`scripts/licenses.py`).
  - Every other part that README lists is under MIT, BSD, Apache-2.0, Zlib, ISC or the SIL OFL.
- **"The code we publish is open source: MIT, GPL-3.0-or-later or AGPL-3.0"**, and not "MIT or
  GPL-3.0". The licences of the repositories, read the same day: MIT for the MCU boards, the Linux
  boards, the code of the enclosures and the texts and photos of stm32h7-boards-docs;
  GPL-3.0-or-later for the Studio and the Studio Web, with MIT for the code they generate; AGPL-3.0
  for the fork of Velxio. A few patches follow the licence of the file they change (Apache-2.0 for
  esp-nimble, GPL-2.0 for one of the Linux kernel). "We publish", because the source of the native
  apps is not public yet, as the page says. The models of the enclosures and this page are not
  code: CC BY 4.0.
- **The social card is made again, as in pull request #7**: Chromium (Playwright) with a window of
  1200x630, the page in English, the hero without the navigation, the language buttons, the news
  link, the buttons, the fine print and the caption. The same steps on the page before the change
  give the old card, pixel for pixel. One step more: the headline is three lines and not four, so
  the hero is shorter than the card and the title of the next section showed at the bottom. What
  follows the hero is left out, and the hero takes the height under the top bar with its content
  centred. The PNG has only the chunks IHDR, IDAT and IEND: no metadata.
- **Searched in the repository**: "completely", "completamente", "fully open", "100% open", and
  also "entirely", "interamente", "del tutto", "totalmente". After the change none is in the page
  or in the README; "entirely" stays in the two texts of the SIL Open Font License.
- **One sentence says what the project is, the same everywhere.** It is the owner's: "A visual GUI
  builder and firmware for low-cost touch boards, written by directing AI agents, with every claim
  checked on real hardware." / "Un GUI builder visuale e il firmware per schede touch economiche,
  scritti dirigendo agenti AI, con ogni affermazione verificata sull'hardware vero." It is the
  first line of the README, the start of the description and of `og:description`, and a subtitle
  under the headline, above the lede, in both languages. It is not in the social card: the owner
  asked that the image keep only the headline, so the card is made with the subtitle left out.
- **2027-01-01: the end of that sentence changes.** The owner's, again: "A visual GUI builder and
  firmware for low-cost touch boards, written by directing AI agents and checked on real hardware."
  / "Un GUI builder visuale e il firmware per schede touch economiche, scritti dirigendo agenti AI
  e verificati sull'hardware vero." "With every claim checked on real hardware" promised too much:
  the page itself lists things that were not tried, in "What is not there yet" (the published
  Windows files were not started on Windows, the Home Assistant panel has run for half an hour).
  It is in the same four places. The description is now 143 characters and `og:description` 187;
  under 520 px the subtitle takes three lines and not four, in both languages. The social card
  never had the sentence: made again from this page, it is the same file.
- **The description is that sentence and "MicroPython and LVGL."**, 157 characters: the owner asked
  for about 160, and "Open source." did not fit with it. `og:description` has more room and keeps
  "MicroPython and LVGL, a simulator and an MCP server. Open source." (201 characters).
- **The subtitle on a phone.** At 400 px of width the hero is about 110 px longer: the last of the
  three buttons ends 789 px from the top in English and 813 px in Italian, where it ended at 678
  and 701. Under 520 px the subtitle has the size of the text, so that the Italian takes four
  lines and not five.
- **Not done:** the README of the MCU boards does not say that Espressif's libraries are binaries:
  that is another repository.

## 2026-12-31: the binding is 9.6.4 on `main`, the releases are on our fork of 9.6.3

- **The page no longer says that everything builds the same commit of the binding without saying
  where.** Read on 2026-12-31: PyDevices released omnipython-lvgl v9.6.4 on 2026-12-28 (`4e54885`);
  its notes name our #58 and #60, and both merges are ancestors of the tag. The `main` of three
  repositories builds it, from PyDevices' repository and unchanged: the MCU boards since
  2026-12-29 (`2d30b65`, `OPL_SHA` in `scripts/build.sh` and `scripts/build_esp32.sh`; the folder
  `patches/omnipython-lvgl/` is gone), the Studio (`ae86e42`, `runtime/build.sh`) and the Linux
  boards (`5588093`, `scripts/build_mp135.sh`) since 2026-12-31. The releases are older: the
  Studio and the Studio Web 0.10.0 (2026-12-23, 2026-12-24) and the firmware v0.1.19 (2026-12-24)
  have `2e14f26`, our fork of 9.6.3. So the page says both: in the releases the simulator, the
  desktop programs, the web pages and the MCU boards build one commit; on `main` the Studio, the
  MCU boards and the Linux boards build a newer one, in no release yet.
- **The Linux boards are named only with `main`.** They have no release, and their `main` moved to
  9.6.4: who builds them today has a newer binding than the Studio 0.10.0 has.
- **The Studio Web is not named with `main`.** Its `main` has the Studio 0.10.0 as a submodule
  (`5b65e41`), so it is not on 9.6.4.
- **"The main branch" in the page, `main` in the README.** The page has no style for code.
- **The table is on the Studio 0.10.0, the Studio Web 0.10.0 and the MCU boards v0.1.19**, read
  at their tags (`5b65e41`, `d4ceea2`, `0e54038`). The Studio 0.10.0 offers the firmware v0.1.18
  (`RELEASE` in `device/firmware.py`) and has the profile of the JC1060P470C-I-W-Y. The firmware
  v0.1.19 adds one image, V13LINK, experimental; its patches of MicroPython are those of v0.1.17.
  The Linux boards' row has `4e54885`.
- **What was tried with 9.6.4 is in the README, not in the page**, in the words of the three pull
  requests (MCU boards #29, Studio #38, Linux boards #6), read again on 2026-12-31 with the
  messages of their commits. The first version of the paragraph said that a firmware up to
  v0.1.19 "does not have what 9.6.4 corrects": too wide, since the firmware releases have both our
  fixes through the fork and the patch. It now names the one correction that the Studio's
  changelog ties to a firmware built on 9.6.4, `set_style_transition(None)`.
- **The table tells Install Firmware from the kits.** The Studio 0.10.0 does not give one
  firmware: Install Firmware downloads v0.1.18 (`RELEASE` in `device/firmware.py`), while the kits
  in its release keep theirs: v0.1.15 for the ESP32-4848S040, v0.1.16 for the JC1060P470C-I-W-Y
  (`tools/kits/*.json` at `v0.10.0` and the notes of the release). The two other kits, of the
  STM32H7_CORE and of the RP2350-Touch-LCD-4, are drafts and have v0.1.15: they are in the
  paragraph, not in the row. The Studio Web has Install Firmware and no kits: its release has no
  files, and its README and `docs/status.md` at `v0.10.0` do not name one.
- **The JC1060P470C-I-W-Y: "in Studio since 0.10.0", and "rev. 3 or later, older chips are not
  supported".** The changelog of the Studio 0.10.0 has its profile, its firmware in Install
  Firmware and its kit. The revision: `docs/jc1060p470.md` of the MCU boards says that the image
  is for ESP32-P4 revision 3 or later (`REV_MIN_300`) and that the boards with an older P4 are not
  supported; the notes of the Studio 0.10.0 say "revision 3 or later" of its kit too. The owner
  asked for these words in place of "(rev. 3)", which is how the table of that README has it.
  They are a small line under "ESP32-P4", 8rem wide at most: without the limit the column grew and
  the cells of the other columns went on two lines. With it only that row is taller.
- **Install Firmware: its window was tried on one board.** The page said "the window itself has
  not been tried on a real board yet" (entry of 2026-12-17). `docs/status.md` of the Studio at
  `v0.10.0`: on 2026-12-23 the author, from the trial AppImage of 0.10.0, downloaded the firmware
  v0.1.18 with the window and wrote it to an ESP32-4848S040, and the board works. Not tried, in
  the same row: esptool on the JC1060P470C-I-W-Y from the window, dfu-util on the STM32 boards,
  the copy to the RP2350 drive, Restart in Bootloader, Windows. The page says: one board, an
  ESP32-4848S040, and not the others. It came out while reading the same status page; the owner
  kept it.
- **macOS, as an experiment, in "What is not there yet".** The Studio 0.10.0 is built from its
  sources on a Mac, and there is no package. The words are those of the Studio's README at
  `v0.10.0` (`README.md`, `README.it.md`): "It passes its tests on GitHub's Macs with Apple's
  chip, macOS 15 and 27, and nobody has tried it on a real Mac yet." The source is
  `docs/status.md` at the same tag, the row "macOS, experimental": on GitHub's Macs with Apple's
  chip, a part of the suite on macOS 15 and 27, 446 passed, none failed, 18 skipped for what is
  not there; a real Mac is in its column of what was not tried. The sentence before it said
  "Studio runs on Linux and Windows x86-64 only", which the new one would contradict: it now says
  that the Studio has packages for those two only.
- **Seven boards, eight images.** v0.1.19 has eight images for seven boards: V13LINK is the
  STM32H7_CORE V1.3 with a Pico W. "Seven boards" in the page and in the README stays.
- **Not done:**
  - copper-and-code-link is public since 2026-12-24 and is not in the table of the projects: the
    owner wants it in a pull request of its own;
  - the description of this repository on GitHub still says "completely open source".
- **2026-12-31, later:** the owner changed the description of this repository on GitHub that day,
  and it no longer contains "completely open source". Read on 2027-01-01, it begins "The landing
  page of Copper and Code: a modern retrocomputer whose code is open source".

## 2026-12-31: the Copper and Code Link

- **A row in the table of the projects of the README.** copper-and-code-link is public since
  2026-12-24, with its release 0.7.0 (`fa71e30`, sources only). The row says what its README
  says: WiFi and Bluetooth for a board that has neither, through a Raspberry Pi Pico W on a UART;
  experimental, tried on one STM32H7_CORE V1.3 with one Pico W. It is under the two repositories
  of the boards, because "The same for Linux boards" has to stay under the row it refers to.
- **One sentence under the boards table of the page, in both languages**, with the same facts and
  two more: the firmware of the Pico W is built from the sources (the release of the Link has no
  files, and the notes of the firmware v0.1.19 say that it is not published built), and it is not
  entirely open source, because its radio stack is under its owners' terms (the "License" section
  of the Link's README: BTstack and the CYW43 driver only with Raspberry Pi's hardware, the radio
  chip's own firmware a binary). The headline of the page says "open source", so the sentence that
  names the Link says this limit too. The words "its owners' terms" open that "License" section
  (`#license` of the repository's page), which has the table of the parts and their terms.
- **The sentence under the licences does not change.** It is about the firmware images of the
  releases: V13LINK is an STM32 image, already covered, and the firmware of the Pico W is in no
  release.
- **Small text, not a section and not a row of the table.** The Link is an addition to one board,
  tried on one pair of boards: the seven rows of the table and "seven boards" stay.
- **The README names the Link where it names V13LINK**: that image holds the modules of the Link
  0.7.0 (the notes of the firmware v0.1.19).
- **"Raspberry Pi Pico W" is written in full**, as the name of the board the firmware runs on. The
  notice at the foot of the page already says that the project is not affiliated with the makers
  of the boards and chips.

## 2026-12-31: the Studio 0.10.1 and the firmware v0.1.20 are on 9.6.4

- **The page no longer says that 9.6.4 is in no release of ours.** Both releases came out in the
  evening of 2026-12-31, the firmware v0.1.20 (`2d30b65`) and then the Studio 0.10.1 (`e11c211`), and
  both build `4e54885` (`OPL_SHA` in `scripts/build.sh`; `runtime/build.sh`).
- **The page names the two that are still on our fork of 9.6.3**, since "the same commit" is not
  true of them: the Studio Web 0.10.0, whose `upstream` submodule is the Studio 0.10.0 (`5b65e41`),
  and the firmware v0.1.18, which Install Firmware downloads (`RELEASE` in `device/firmware.py` at
  `v0.10.1`). Who installs a board from the Studio has a simulator on 9.6.4 and a board on 9.6.3.
- **The table is on the Studio 0.10.1 and the MCU boards v0.1.20**, read at their tags. The kits of
  0.10.1 are those of 0.10.0 (the notes of the release).
- **Windows: the last package a person started on a real Windows is that of 0.9.10**, on 2026-12-14
  (`README.md` and `docs/status.md` of the Studio at `v0.10.1`), not that of 0.6.1, as the page said.
  The package of 0.10.1 has far fewer files and has not been started there yet.
- **To change when they come out:** the Studio Web on 0.10.1, and an Install Firmware that gives
  v0.1.20.

## 2027-01-01: one notice about the author and ST in every repository

- **The notice at the foot of the page and in the README has the words of the other repositories.**
  The owner chose one text, from that of copper-and-code-mcu-boards: what ST makes here, that the
  project uses public documentation only, that ST and the other manufacturers do not sponsor or
  endorse it. From one repository to another, what ST makes changes, and so do the names of the
  projects it is not affiliated with.
- **"Uses public documentation only" is the author's own statement**, confirmed on 2027-01-01:
  nothing internal to ST was used for this page or for the Studio.
- **Two things stay as they were here:** "a personal project by Nunzio Raciti", without
  "experimental" and "for makers", and "Opinions are the author's own".
- **The page names ESPHome, Nabu Casa and Home Assistant too**, as before: HA Panel is in the page
  and not in the README.
- **Not the same everywhere yet:** Studio and Studio Web take the text after the release 0.10.2, and
  stm32h7-boards-docs says "uses no information from it" in place of the public documentation.
- **2027-01-01, later:** the Studio (its pull request #49) and the Studio Web (with its release
  0.10.2) have the formula since this day. One exception is left: stm32h7-boards-docs, as above.

## 2027-01-01: the Studio and the Studio Web 0.10.2, and the video of the HA Panel

- **The page and the README take the Studio 0.10.2** (`155d82d`, 2027-01-01). Its Install Firmware
  and its four kits give the firmware v0.1.20, where 0.10.1 gave v0.1.18, and v0.1.15 and v0.1.16
  in the kits (`RELEASE` in `device/firmware.py`, `firmware` in `tools/kits/<kit>.json`, the
  changelog). So "One engine" no longer names the firmware that the Studio installs among those on
  the binding before: it says that the firmware the Studio offers to a board is v0.1.20.
- **The Studio Web 0.10.2** came out the same day (`4a95c0b`; its `upstream` is the Studio at
  `v0.10.2`; GitHub records the site as deployed from the tag, and its service worker names
  `v0.10.2`). There was no Studio Web 0.10.1. Its simulator is on omnipython-lvgl 9.6.4 and its
  Install Firmware gives v0.1.20 (the notes of its release). So every release is on 9.6.4 now, and
  the sentences of layer 1 and of "One engine" that kept "the Studio in the browser, 0.10.0" apart
  are gone: layer 1 says "Studio 0.10.2, on the desktop and in the browser", and "One engine" has
  the Studio in the browser in its list. The owner asked for one pull request for the two
  releases.
- **"Offers", not "installs", for the firmware from the browser.** The notes of the Studio Web say
  that its Install Firmware has not been tried on a real board. The README says so, next to what
  was tried from the desktop.
- **Windows.** The Studio's `docs/status.md` at `v0.10.2` says that the package of 0.10.2, built
  for the trial, was started by the author on Windows 11 23H2 in a virtual machine on 2027-01-01:
  Studio starts, and so does the example Bricks exported by it. The notes of the release say that
  the published files, built again from the tag, were not run on Windows. The page says both, and
  keeps that the last package started on a real Windows is that of 0.9.10. The line of "Why it
  exists" under the two cards said only "has not been started on a real Windows yet": it now says
  the same as this one, in short, and names the release, so that the next one finds it.
- **The reserve on Install Firmware stays as it is**: the window was tried on one board, the
  ESP32-4848S040, now also with v0.1.20; the README says what was and was not tried with it.
- **One more video, HA Panel**, of 2026-12-28, in English and in Italian. The owner chose it among
  the three published after 19 December; the other two, the connectors of the ESP32-4848S040 and a
  New Year greeting, are in the playlists only. Its card is the first of the row, the newest
  first, and the row has three columns above 860 px. The two covers are YouTube's copies of the
  owner's pictures (1280x720), reduced to 640x360 WebP as the other four: 13.6 and 13.4 KB. The
  lengths are those YouTube gives in seconds, 825 and 857. The text of the card is from the
  description of the video.
- **Two buttons in the HA Panel section, the video on YouTube first** (the owner's choice): "Watch
  the video on YouTube", which opens the video of each language, then "Watch a one-minute clip",
  the link that was there as "Watch the video": the scripted replay of 65 seconds on the Studio's
  site. The label names YouTube, so that a reader knows where the link goes before following it.
