# Changelog

All notable changes to this project will be documented in this file.

## [0.12.1] - 2026-12-26

### 🚀 Features

- *(device)* Add support for MadDog GK150KN Neo (#62)

## [0.12.0] - 2026-12-18

### 🚀 Features

- *(device)* Add mapping for MadDog GK150K v3 (#57)
- *(device)* Add support for Exibel XF-A3503A (#58)
- *(device)* Add support for Anko Shortcut Dock (#59)

### 💼 Other

- *(just)* Fix permissions and add caching for cargo-zigbuild
- *(deps)* Bump mirajazz to v0.18.0
- *(deps)* Bump other dependencies, migrate to openaction v2

### ⚙️ Miscellaneous Tasks

- Typo
- A bit more logging

## [0.11.1] - 2026-08-10

### 🚀 Features

- *(device)* Add support for Streonor Stream Controller Standard S15 (#49)

### 💼 Other

- *(just)* Allow to set specific version for release command

### ⚙️ Miscellaneous Tasks

- Add AI_POLICY.md and AGENTS.md
- Issues and pull request templates

## [0.11.0] - 2026-08-01

### 🚀 Features

- *(device)* Add support for Mars Gaming MSD-ONE (0b00:1005)
- *(device)* Add support for Monstargear MonstarDeck TS115 (0400:1000) (#48)
- *(device)* Reset and rerender images on system wake

### 💼 Other

- *(deps)* Bump mirajazz to 0.16.2

### ⚙️ Miscellaneous Tasks

- Allow non camel case types in kind enum, rename REV2 kinds
- Queries length

## [0.10.0] - 2026-06-01

### 🚀 Features

- *(device)* Debounce flush, improving responsiveness (#39)

### 🐛 Bug Fixes

- *(device)* Change flush debounce wait to 50ms, log on flush

### 💼 Other

- *(deps)* Bump mirajazz to 0.11.2
- *(deps)* Bump mirajazz to 0.15.1

### ⚙️ Miscellaneous Tasks

- Remove `just prepare` from README
- Reformat

## [0.9.5] - 2026-02-27

### 🚀 Features

- *(device)* Add support for Womier D15 (#32) (#33)
- *(device)* Add support for Ajazz AKP153R (rev. 2) (#35)

## [0.9.4] - 2025-11-23

### 🚀 Features

- *(device)* Add support for Soomfon Stream Controller XF-CN001 (1500:3003) (#27)
- Move some debug logs to info

### 📚 Documentation

- *(readme)* Removed correction about Soomfon Stream Controller

## [0.9.3] - 2025-09-24

### 🐛 Bug Fixes

- *(device)* Fixed incorrect device mappings for akp153, again...

## [0.9.2] - 2025-09-19

### 🐛 Bug Fixes

- *(udev)* Removed unneeded udev rules, removed plugdev

### 💼 Other

- *(ci)* Added git cliff config
- *(just)* Added release command

### ⚙️ Miscellaneous Tasks

- Reduce log level to info

## [0.9.1] - 2025-09-17

### 🐛 Bug Fixes

- *(device)* Fixed incorrect mappings for akp153

## [0.9.0] - 2025-09-11

### 💼 Other

- *(deps)* Bump mirajazz to v0.9.0

### 🚜 Refactor

- Replace supports_both_states with pv 3

## [0.8.0] - 2025-09-10

### 💼 Other

- *(deps)* Bump mirajazz to v0.8.1

### 🚜 Refactor

- Migrate to protocol_version instead of is_v2 bool

### ⚙️ Miscellaneous Tasks

- Added soomfon studio control deck to readme

## [0.7.4] - 2025-08-30

### 🚀 Features

- *(device)* Add support for Mars Gaming MSD-ONE (#15)

## [0.7.3] - 2025-08-20

### ⚙️ Miscellaneous Tasks

- Replace HSV293 with HSV293S in icon and README
- Replace HSV293 with HSV293S in manifest

## [0.7.2] - 2025-08-16

### 🚀 Features

- *(device)* Added mappings for HSV293SV3_1005 (#11)

## [0.7.1] - 2025-08-10

### 🚀 Features

- *(device)* Added mappings for HSV293SV3 (#9)

## [0.7.0] - 2025-08-03

### 🚀 Features

- *(device)* Add support for Ajazz AKP153E (rev. 2) (#8)

### 💼 Other

- *(deps)* Bump mirajazz to v0.7.0

## [0.6.2] - 2025-07-16

### 🚀 Features

- *(device)* Add support for TMICE Stream Controller (#6)

## [0.6.1] - 2025-07-15

### ⚙️ Miscellaneous Tasks

- *(readme)* Added maddog gk150k to supported devices in readme

## [0.6.0] - 2025-06-29

### 🚀 Features

- V1 and v2 device support in kinds

### 🐛 Bug Fixes

- [**breaking**] Hardcode serial number for v1 devices, suffix id with the device type

### 📚 Documentation

- Document known issue about serial number

## [0.5.0] - 2025-06-28

### 🚀 Features

- Backport crosscompilation stuff from akp03

### 🐛 Bug Fixes

- Added missing udev rules for Maddog GK150K, fixes #4

### 💼 Other

- *(deps)* Bumped mirajazz to 0.6.2 to fix macOS issue
- Remove custom dockerfile since cargo-zigbuild updated docker image to rust 1.87.0

## [0.4.0] - 2025-06-17

### 🚀 Features

- Added Mad Dog GK150K mappings

### 🚜 Refactor

- [**breaking**] Akp03 changes backport step 1/4
- [**breaking**] Akp03 changes backport step 2/4
- [**breaking**] Akp03 changes backport step 3/4
- [**breaking**] Akp03 changes backport step 4/4

### ⚙️ Miscellaneous Tasks

- Update version information in readme

## [0.3.0] - 2025-05-14

### 🚀 Features

- Handle sigterm to properly shutdown device when OS shuts down

### ⚙️ Miscellaneous Tasks

- Rename release build file

## [0.2.0] - 2025-05-05

### 🚀 Features

- Device shutdown on close

### 🚜 Refactor

- Move device namespace to const in mappings

### ⚙️ Miscellaneous Tasks

- More detailed comment about DEVICE_NAMESPACE

## [0.1.0] - 2025-04-29

### 🚀 Features

- First version, mostly copy of akp03 plugin with input handling for akp153

<!-- generated by git-cliff -->
