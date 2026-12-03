# Changelog

## [Unreleased]

- Raised the minimum Unity version to 6000.3 (Unity 6.3).
- Updated the libsoundio dependency to 1.0.7 and the Burst dependency to 1.8.0.
- Added the `[Serializable]` attribute to the property binder classes to fix
  warnings.
- Removed legacy code paths for Unity versions earlier than 2021.2.
- Added changelog, documentation, and license URLs to the package manifest.
- Added `CHANGELOG.md` to the package.

## [2.1.8] - 2025-10-10

- Updated the libsoundio package to fix compatibility issues with macOS 26
  Tahoe.

## [2.1.7] - 2025-03-28

- Updated the libsoundio package to the latest version.

## [2.1.6] - 2022-01-28

- Updated the libsoundio package to fix an issue where the standalone player
  threw `DllNotFoundException` on Apple silicon (#46).

## [2.1.5] - 2021-08-18

- Added .NET Standard 2.1 support on Unity 2021.2.
- Added a workaround for a `ReadOnlySpan` compilation error on Unity 2021.2.
- Fixed an issue where Spectrum To Texture serialized the shader property ID.

## [2.1.4] - 2021-07-21

- Added Apple silicon support.
