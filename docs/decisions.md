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
