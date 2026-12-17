# Changelog

## 0.11.2-lowspec.2 - 2026-12-17

- Sharp when still (`settle_res.rs`): under the low-spec profile the editor viewport
  draws at the "3D resolution" setting while the camera moves or a drag is on, and at
  100% once the view holds still for 0.35 s. `RUSTUDIO_SETTLE_RES=0` turns it off.
  The automatic quality governor ignores the full-resolution frames.
- Low-spec desktops with <= 5 GiB RAM cap part textures at 192 MiB and GUI/FX textures
  at 128 MiB (`lowspec::desktop_vram_caps`).
- Under the profile the live Join Surfaces highlight is skipped while dragging more than
  24 parts (`part_drag::skip_live_join_preview`); joints are still made on release.
- Desktop texture caps now have a tiny tier: <= 3.5 GiB RAM gets 128 / 64 MiB.
- Auto-Recovery interval defaults to 1 minute under the profile (5 otherwise); a saved
  setting wins. `tests/autosave.rs` expects the matching default.
- Package size: removed the captured probe screenshots and logs under
  `tools/parity_probe/` (`*.png`, `*.log`, 26 MB uncompressed). No build, test or
  workflow reads them; the `.luau`, `.py`, `.json` and `.md` probe sources stay.

## 0.11.2-lowspec.1 - 2026-12-16

Low-spec device profile for the Infinix Smart 10 Plus (Android) and the Dell
Inspiron 11 3180 (Windows 10, external USB drive). Defaults only; nothing removed.

- Added `rustudio_core::lowspec` (docs/LOWSPEC.md): on by `RUSTUDIO_LOWSPEC=1`, by a
  build with `RUSTUDIO_LOWSPEC_BUILD=1`, or on Windows and Android with <= 5 GiB RAM or
  <= 2 CPU threads. `RUSTUDIO_LOWSPEC=0` turns it off.
- Editor frame limit defaults to 30 FPS under the profile (a saved setting or
  `RUSTUDIO_PERF_FPS` still wins).
- The physics worker pool leaves one CPU thread free under the profile
  (`RUSTUDIO_PHYSICS_THREADS` still wins).
- Added `platform::total_ram_bytes()` (Windows, Linux, Android).
- Added manual workflows `lowspec-android.yml` and `lowspec-windows.yml`; `ci.yml`,
  `android.yml`, `ios.yml` and `web-check.yml` are unchanged.
- Added Windows portable launchers for a USB drive (`tools/windows/`).
