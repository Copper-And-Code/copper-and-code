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
