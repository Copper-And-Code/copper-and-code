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
