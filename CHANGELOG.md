# Changelog

All notable changes to rsg-bathing. Newest first.

## 3.1.1

### Removed
- Unused core object in `client/client.lua`.

## 3.1.0

### Added
- Deluxe bath: the player now chooses a female helper (E) or a male helper (G). Previously the script picked one from the character's sex.
- `license 'GPL-3.0-or-later'` in `fxmanifest.lua`.

### Changed
- `rsg-bathing:server:canEnterDeluxeBath` now takes `helper` (`'female'` or `'male'`); `rsg-bathing:client:StartDeluxeBath` now takes `(town, helper)`.
- Locale key `prompt_luxury_bath` replaced by `prompt_luxury_female` and `prompt_luxury_male`.
- `DOCS.md` rewritten to the standard layout.

## 3.0.0

### Documentation
- `DOCS.md`: added a generated technical reference (dependencies, database, configuration, exports, callbacks, events, commands, items, locales) with code examples, read straight from the source.
