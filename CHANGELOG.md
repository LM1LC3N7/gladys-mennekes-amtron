# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of MENNEKES (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-05

### Added

- MENNEKES AMTRON 4You 400/500 and 4Business 600/700 chargers over local Modbus TCP (registers
  of the manufacturer's document, protocol 1.5): status, connector and charging state, vehicle
  plugged in, error, power, current and voltage per phase, energy meter (guarded: never 0, a drop
  or a jump held until "Accept the held index"), energy and duration of the session, current
  offered to the vehicle, current limit set.
- The device keyed on the serial number read on the web interface of the charger (PublicInfo).
- "Pause charging" (HEMS limit 0 A), never held back, kept and checked until the charger shows it.
- "Resume charging" and the charging current, off by default, 6 A to 16 A (the range of the
  manufacturer's document), bounded by the configuration and the minimum current of the charger.

[Unreleased]: https://github.com/LM1LC3N7/gladys-mennekes-amtron/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-mennekes-amtron/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-mennekes-amtron/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-mennekes-amtron/releases/tag/v0.1.1
