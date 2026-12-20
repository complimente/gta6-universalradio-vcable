# Changelog

All notable changes to this project are documented in this file.

## v1.0.1 — 2026-12-20

Repository housekeeping release — no changes to the mod binary or its default configuration.

### Changed

- README: removed the duplicated project title block.
- README: fixed the broken placeholder link to the original GTA VI Spotify Radio project.
- README: added release and license badges, a table of contents and a License section.
- README: the configuration example now matches `vi_radio.toml` exactly.
- README: removed claims about published source code that this repository does not contain.

### Added

- `.gitignore` for Windows, macOS, editor and build artifacts.
- This changelog.
- Annotated Git tags `v1.0.0` and `v1.0.1`.
- GitHub repository topics.

## v1.0.0 — 2026-12-20

First public release.

### Added

- VB-CABLE virtual audio capture (`capture_device`).
- Playback without Spotify — any Windows audio source works.
- `vi_radio.toml` options: `volume_db`, `pause_on_start`, `continuous_playback`, `normalize_local_files`, `album_art`, `controller_skip`, `world_radios`.
- English and Russian documentation.
- Initial GitHub release (tag `gta6`).
