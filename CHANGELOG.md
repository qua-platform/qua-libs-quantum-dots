## [Unreleased]

## [2026-12-15]

### Added

- `qualibration_graphs/README.md` parent doc so package README links resolve (matches superconducting / nv split layout).

### Changed

- Re-sync `qualibration_graphs/quantum_dots`, QCA, and `intro-to-qdac2` from `qua-platform/qua-libs` (`151494a8`); re-applied `qua_libs_core.telemetry` on Qualibration nodes and preserved QCA telemetry.

## [2026-12-10]

### Added

- Sync Loss-DiVincenzo qualibration graphs from `qua-platform/qua-libs` (`03389e83`, LossDiVincenzo first release): `qualibration_graphs/quantum_dots/` as installable workspace package `quantum-dots-calibrations` (Qualibrate v2, `quam-builder` v0.8.0).
- Instrument 36 Loss-DiVincenzo `QualibrationNode` scripts with `qua_libs_core.telemetry`.

### Changed

- Raise workspace Python requirement to `>=3.11,<3.13` for Qualibrate v2 calibration deps.
- Pin `qua-libs-core` to `>=0.5.2,<0.6`.
- Extend CI with calibration package `uv build` and pytest.

## [2026-09-28]

### Added

- Instrument QCA scripts with `qua_libs_core.telemetry`.
- Pin `qua-libs-core` to PyPI `>=0.3.0,<0.4`.
- `develop` integration branch, CI on `develop` and `main`, and a changelog check on merges to `main`.
