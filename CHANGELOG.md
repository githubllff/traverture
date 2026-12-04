# traverture Changelog

## Unreleased

### Added

### Changed

### Fixed

- Relative verse lists such as `v3,4` now create links for each listed verse.

### Removed

____
## [3.4.0] - 2026-07-24
### Changed

- Note metadata is excluded from document parsing

## [3.3.2] - 2026-07-19
### Fixed

- Fix Original column display

## [3.3.1] - 2026-07-18
### Fixed

- Fixed issue with clicking just before/after a reference

## [3.3.0] - 2026-07-18
### Fixed

- Fixed issue with callout icons

## [3.2.3] - 2026-07-16
### Added

- Added support for Cebuano, Estonian, Haitian Creole, Hungarian, Romanian, and Tagalog

## 3.1.2 - 2026-07-13
### Added

- Added **ASL** as output language, with links to videos

### Changed

- Added source and output language options to View mode right-click menu

## 3.0.2 - 2026-07-03

- **Major release**
  - Includes **auto-linking** in both Edit and View modes
    - `{{` `}}` delimeters are only used for *forced* detection of scriptures that would otherwise not be auto-detected (see README)
  - Many fixes and improvements

## 2.0.2 - 2026-06-25

### Added

- Implemented study notes pane and tooltips for cross-references/footnotes

### Fixed

- Various fixes for Edit/View mode linking

### Removed

- Removed clear cache preference
  - the verse cache expires automatically after 1 hour and is cleared on Obsidian exit, so no need for a manual trigger

## 1.2.1 - 2026-06-24
### Added

- Added **right-click in View mode** (Parse selection/document)
- Added **link previews in Edit mode**

### Changed

- Allow unchecking all but last column
- Rename "LIST" to "REFS" - to quickly enable only the 4 columns with references

## 1.1.0 - 2026-06-23
### Changed

- Clean up for official release

## 1.0.6 - 2026-06-23
### Changed

- Add [SECURITY (and Privacy)](https://github.com/erykjj/traverture?tab=security-ov-file#) info page to allay concerns about warnings in on Obsidian Community plugin repo

## 1.0.5 - 2026-06-22
### Changed

- Simplify CSS to reduce false-positive warnings

## 1.0.4 - 2026-06-22
### Changed

- Various minor fixes to pass review

## 1.0.0 - 2026-06-22

- Initial Obidian Community release

____
[3.4.0]:https://github.com/erykjj/traverture/releases/tag/3.4.0
[3.3.2]:https://github.com/erykjj/traverture/releases/tag/3.3.2
[3.3.1]:https://github.com/erykjj/traverture/releases/tag/3.3.1
[3.3.0]:https://github.com/erykjj/traverture/releases/tag/3.3.0
[3.2.3]:https://github.com/erykjj/traverture/releases/tag/3.2.3
