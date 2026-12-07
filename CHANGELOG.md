# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Dependencies

- ilyvion's Laboratory: v0.30.0

> [!IMPORTANT]  
> This release requires an update to ilyvion's Laboratory!

### Changed

- The 'loaded successfully' messages for the integrations with other mods (Colony Manager Redux, ReGrowth 2, Smart Farming, Vanilla Expanded Framework and Vanilla Plants Expanded - More Plants) are now only written to the log when RimWorld's 'Verbose logging' developer option is on.

### Fixed

- On RimWorld 1.3 and 1.4, loading a save no longer logs a 'No bounds transferred from old game' warning for maps where global bounds were never used.

## [0.15.0] - 2026-11-25

### Dependencies

- ilyvion's Laboratory: v0.27.0

> [!IMPORTANT]  
> This release requires an update to ilyvion's Laboratory!

### Added

- Farming Hysteresis now works alongside the copy of Smart Farming bundled into ReGrowth 2, on RimWorld 1.6 and 1.7. It respects that copy's 'No petty jobs' zone setting, just like standalone Smart Farming's.

### Changed

- The mod now asks to be loaded after the RimWorld Core in the mod list.

### Fixed

- A Colony Manager Redux farming hysteresis job no longer stops working, and stops rotating crops, when one of its growers can't grow the current crop (for example a hydroponics basin while the crop needs soil). That grower is now left alone and named in the job's log, and the job keeps managing every other grower.
- When a growing zone or plant grower stops being managed by a Colony Manager Redux farming hysteresis job (because the job's grower selection changed or the job was deleted), sowing and harvesting are allowed on it again. It no longer stays stuck with whatever the job last set.
- A Colony Manager Redux farming hysteresis job now actually stops sowing on hydroponics basins and other plant-grower buildings, and stops harvesting on all of its growers, when its stock is high. Before, this only happened if the grower's own 'Enable hysteresis' toggle was on and the mod settings' hysteresis mode covered sowing or harvesting.
- With ReGrowth 2, a growing zone under hysteresis control no longer gets its Smart Farming sow mode switched to 'Off' when hysteresis stops sowing, which left the zone unsown even after hysteresis allowed sowing again. Smart Farming also no longer briefly turns sowing back on in such a zone while hysteresis has it off. If a zone in an existing save was already switched to 'Off' this way, click its Smart Farming sow button back to 'On' once.
- With Smart Farming, a growing zone under hysteresis control no longer briefly gets sowing turned back on by Smart Farming while hysteresis has it off.

## [0.14.0] - 2026-10-20

### Dependencies

- ilyvion's Laboratory: v0.26.0

> [!IMPORTANT]  
> This release requires an update to ilyvion's Laboratory!

### Added

- Support for RimWorld 1.7.

## [0.13.1] - 2026-10-10

### Fixed

- CMR-managed jobs with no growers selected no longer claim that none of the growers can grow the same plant; they now say that no growers are selected. The mixed-growers warning only shows when there actually are incompatible growers.
- Hydroponics basins and other plant grower buildings picked with 'Managed growers: Specific' in a CMR-managed job are no longer dropped from the job when you load a save.

## [0.13.0] - 2026-09-15

### Added

- The last crop in a CMR-managed job's rotation can now be marked 'Grow indefinitely': once none of the earlier crops need growing, it keeps growing forever instead of stopping once it reaches its own upper bound. Adding another crop below it automatically turns this back off, since it only applies to the last crop in the list.
- CMR-managed jobs can now turn on 'Limit sowing to computed need': instead of sowing every eligible cell as soon as the active crop's hysteresis allows sowing, it estimates how many cells are needed to close the gap to the crop's upper bound and only sows that many (favoring the most fertile cells first), inflated by an adjustable safety multiplier (a slider from 50% to 200%, in 10% steps, defaulting to 120%). Any cells left over aren't left idle - they're sown with the next crop in the rotation instead, cascading further down the rotation if that crop's own need is covered too. This is only ever an estimate - it can't account for blights, fires, cold snaps, or anything else the game throws at a growing crop before harvest - so it's off by default. If the job's switch mode is set to 'Switch immediately', cells sown ahead of need this way get cut down before they mature once their own turn in the rotation comes up, same as any other leftover - a warning explains this when both are on together. While this is on, each crop in the rotation list now also shows its estimated yield per cell, how many cells it's estimated to need, and how many cells are currently assigned to it.

### Fixed

- Fixed a CMR crop rotation bug where 'Wait for growth to finish' mode could protect every plant on a grower from being cut, not just the leftover crop it was meant to protect - so a completely unrelated plant left standing in an unsown cell wouldn't get cut to make room for the incoming crop.

## [0.12.1] - 2026-08-31

### Fixed

- Fixed CMR crop rotation's 'Wait for growth to finish' mode not protecting a leftover plant from the outgoing crop once that plant became harvestable: colonists would still cut it down to make room for the new crop instead of letting it grow to full maturity, still wasting most of its yield.

## [0.12.0] - 2026-08-26

### Added

- Farming Hysteresis now cooperates with Smart Farming's 'No petty jobs' zone setting instead of fighting over it: a zone with 'No petty jobs' turned on keeps deferring to Smart Farming's own sowing decision, whichever hysteresis engine (legacy or Colony Manager Redux) controls it.

### Fixed

- Deleting a growing zone or area assigned to a CMR-managed hysteresis job no longer leaves a stale reference behind, which previously caused a 'Could not resolve reference' warning in the log the next time you loaded that save.

## [0.11.0] - 2026-08-26

### Added

- Each Colony Manager Redux-managed hysteresis job now has its own 'Hysteresis mode' choice (Sowing / Harvesting / Both) in the crop rotation section, instead of sharing one mod-wide setting - so different jobs can control different things. Existing jobs get the old setting's value as their default.

### Changed

- The default hysteresis bounds and hysteresis mode used when creating a new Colony Manager Redux-managed job or crop are now configured in Colony Manager Redux's own settings tab (under the Farming Hysteresis manager job), rather than the mod's own settings tab. The mod's own settings tab keeps its own, independent copies, which only affect its older per-grower controls.

### Fixed

- The Farming Hysteresis manager job's default settings (under Colony Manager Redux's settings tab) now let you configure defaults for a new job's rotation priority (Priority / Round-robin) and rotation switching (Wait for growth to finish / Switch immediately) too, matching the other crop rotation options a new job already let you default. Previously only the hysteresis mode default was configurable, and it used a dropdown menu instead of the same checkmark row shown in the job itself; it now matches.
- Plant pots (and any other grower that can only ever grow purely decorative plants) are no longer offered by CMR-managed hysteresis's 'All growers'/area selection, since they can never produce anything for hysteresis to track.
- Fixed CMR crop rotation's 'Wait for growth to finish' mode not actually protecting a not-yet-mature leftover plant from the outgoing crop: if the grower's zone had 'Allow cutting mature plants' turned on, colonists would cut the leftover down anyway to make room for the new crop, instead of leaving it to mature and harvesting it normally. The new crop is still sown into any of the grower's other cells that are already clear while the leftovers from the old crop finishes growing.
- Fixed CMR crop rotation permanently allowing harvest on a grower if any non-rotation plant (e.g. a wild filler plant) happened to be standing on one of its cells. The grower's hysteresis latch is meant to keep blocking harvest once it's disallowed, and this mistakenly overrode that for good.
- The CMR crop rotation button now says 'Add crop…' when a job has no crops configured yet, instead of 'Add additional crop…', which had confused players into thinking a crop was already set up.

## [0.10.0] - 2026-07-22

### Added

- Optional integration with [Colony Manager Redux](https://github.com/ilyvion/colony-manager-redux) (CMR): if you have CMR installed, you can now hand hysteresis control over to a CMR manager job instead of configuring it grower-by-grower. The manager job covers a chosen area/zone selection, shows up in CMR's own manager tab, and unlocks the features below. Turning this on is optional and per-save — everything continues to work exactly as before if you don't use it, and it defaults to on only for new games with CMR installed.
- Crop rotation for CMR-managed hysteresis: set up an ordered list of crops for a job, and once the current crop's stock threshold is satisfied, growers automatically switch to the next crop in the list, cycling back around. Resolves [#6](https://github.com/ilyvion/farming-hysteresis/issues/6).
- CMR-managed hysteresis can now track a different item than the one it's actually growing — for example, sowing hops based on how much beer you have in stock, rather than how many hops. Resolves [#16](https://github.com/ilyvion/farming-hysteresis/issues/16).
- CMR-managed hysteresis jobs get a graph tracking stock against the lower and upper bounds over time, same as CMR's other manager jobs. Resolves [#17](https://github.com/ilyvion/farming-hysteresis/issues/17).
- Dual-crop plants from Vanilla Expanded Framework (e.g. mods adding a bonus secondary harvest alongside the main one) are now recognized by CMR-managed hysteresis, with a per-crop choice of tracking the primary product, the secondary product, or both. Resolves [#25](https://github.com/ilyvion/farming-hysteresis/issues/25).
- A one-time, dismissible message for players who don't use Colony Manager Redux, noting that future development is focused on the CMR integration above. It's purely informational — nothing changes and nothing is required if you'd rather not use CMR.
- A third 'Game' bounds option, alongside the existing 'Self' and 'Map' ones. Growing zones and hydroponics basins set to 'Game' share their hysteresis bounds with every other grower of the same crop across your _entire_ save, not just the map they're on — so the bounds now survive traveling between maps, including via Odyssey gravships. Resolves [#26](https://github.com/ilyvion/farming-hysteresis/issues/26).
- The old 'global' bounds option has been renamed 'Map' to make clear it's shared per-map, not across your whole save. Existing zones and basins using it are carried over automatically; no action needed.
- The bounds-source setting is now a single button that opens a menu with all three choices (Self / Map / Game), replacing the old on/off checkbox.

### Changed

- In the mod settings, options that only matter for the mod's older per-grower controls are now greyed out and explained as such once Colony Manager Redux has taken over hysteresis control, rather than sitting there looking like they still do something.
- Reduced the overhead of hysteresis's grower lookups, which run repeatedly as colonists search for jobs. Shouldn't be noticeable except possibly in colonies with a very large number of growing zones and plant pots.
- The per-grower hysteresis inspect tab no longer recomputes the harvested item's stockpile count every frame it's open, only when actually displaying it.

### Fixed

- Growing zones and hydroponics basins using 'Map' bounds now always check against the bounds of the map they're actually on, instead of whichever map you currently have open.
- Fixed a crash that could permanently disable hysteresis on a grower if its harvested-item count happened to land exactly on the lower bound the very first time it was checked (e.g. right after loading a save or enabling hysteresis).
- If a third-party mod ever registers a grower type that's already handled by another mod, the game now shows a load-time error naming the conflicting defs instead of crashing during play.
- Fixed harvesting staying permanently blocked on a growing zone or plant grower after turning hysteresis off for it, if harvesting happened to be latched shut at the moment it was disabled.
- Fixed the wrong bounds getting carried over when switching a grower to 'Map' or 'Game' bounds for the first time for that crop; the lower bound could silently get clamped down to whatever the (still-default) upper bound happened to be.
- The Hysteresis main tab's bound entry fields now stop you from typing in an invalid combination (lower bound above upper bound, or a negative bound), matching how the per-grower bound entry already behaved.
- Simply opening the Hysteresis main tab no longer permanently saves default bounds for every crop into your save. Previously, this silently defeated the 'carry over the old bounds' behavior described above the first time a crop's Map or Game bounds were viewed on that tab.
- The mod settings' default lower/upper bound fields now stop you from typing in an invalid combination (lower bound above upper bound, or a negative bound), matching how the per-grower and main tab bound entries already behaved.
- Fixed a possible crash if another mod ever sets a growing zone or plant grower's plant-to-grow to something that isn't actually a plant.
- The Hysteresis main tab now refreshes its 'Map' bounds list if you switch maps while it's still open, instead of continuing to show and edit the map you had open when the tab was opened.
- The Hysteresis main tab's crop search box now matches regardless of capitalization on RimWorld 1.3-1.5, matching how it already worked on 1.6. Previously, typing e.g. 'Rice' with a capital letter wouldn't find anything on those versions.

## [0.9.2] - 2025-07-20

### Fixed

- Forgot to handle a case where the plant-to-grow has been set to null.

## [0.9.1] - 2025-07-16

### Fixed

- Gracefully handle the case where the plant-to-grow has been set to null. This does not happen normally, but some mods do it, such as "Progression: Agriculture."
- Restored compatibility with Vanilla Plants Expanded - More Plants.

## [0.9.0] - 2025-06-30

### Added

- Rimworld 1.6 support.

## [0.8.2] - 2024-05-25

### Added

- Added a dialog to get people to add a future dependency. Since Rimworld doesn't have a good mechanism to automatically add new dependencies, we need to be a little in-your-face about it.

## [0.8.1] - 2024-05-22

### Fixed

- Type checking code was a bit too narrow, causing exceptions where they weren't appropriate.

## [0.8.0] - 2024-05-22

### Added

- Added compatibility with Vanilla Plants Expanded - More Plants' custom aquatic and sandy growing zones.
- Added filtering to hysteresis tab.
- Added a setting for counting all items on a map instead of only items in storage.

## [0.7.0] - 2024-05-21

### Added

- Added a setting to hide the Hysteresis tab from the game.

### Changed

- Removed farming hysteresis text from inspect strings as well as the "configure hysteresis" gizmo and related dialog. Both concepts were unified into an inspect tab that is now added instead.

## [0.6.1] - 2024-04-24

### Added

- Added support for versions 1.3 and 1.5.

### Fixed

- Harvest control logic wasn't working properly for growing zones since I had misunderstood the logic of "allow cut" on growing zones.

## [0.6.0] - 2023-01-04

### Added

- Added support for choosing which aspect of farming gets controlled. The default setting is sowing, the behavior that was hardcoded in the past, but now it also allows controlling harvesting instead, or even both.
- Moved the configuration of hysteresis parameters from command buttons to a dialog. This gives better control over the bounds, including the ability to type the numbers in directly. A setting was also added to bring back the command buttons, if you prefer those.

### Fixed

- The checkbox "Growing zones and hydroponic basins enable hysteresis upon placement" was incorrectly wired to the "Use global hysteresis values by default" value, so it wasn't possible to disable hysteresis being on by default.
- Some texts had accidental newlines that have been removed.
- The mod now properly supports interacting with multiple selected growing zones.

## [0.5.1] - 2023-01-02

### Fixed

- Updated About.xml appropriately

## [0.5.0] - 2023-01-02

### Added

- Norwegian translations added.
- Main tab for hysteresis configuration added.
- Support for hydroponics added.

## [0.4.1] - 2022-10-24

### Fixed

- Only support for 1.4. Fixes bug when selecting growing zones.

## [0.4.0] - 2022-10-23

### Added

- Mod settings to let the default hysteresis values be configurable by the player.
- Mod settings for enabling hysteresis by default and for using global hysteresis values by default.

### Changed

- Declare support for 1.4.
- Using hysteresis is now enabled by default.
- Using global hysteresis values is now enabled by default.

## [0.3.2] - 2021-07-23

### Changed

- Declare support for 1.3.
- Changelog file modified to adhere to the [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) pattern.
- Modified build files so the project folder must be outside the RimWorld folder, and files are copied in instead.

## [0.3.1] - 2021-04-03

### Added

- Manifest.xml for use with ModManager now included.

### Changed

- 'Growing' changed to 'sowing' in description of what the mod does.

### Fixed

- Whether or not to allow sowing only got updated on a latch mode change, which meant that if the zone was set to not allow sowing manually, and then was set to use hysteresis, sowing would not be enabled until there was a change in hysteresis state.

## [0.3.0] - 20201-03-26

### Added

- There is now a Japanese translation of the mod, courtesy of Proxyer.
- You can now set map-global hysteresis bounds, which lets you make it so that all zones that grow the same product share the same values.

### Changed

- Show main multiplier modifier keys in the increment/decrement button descriptions

## [0.2.0] - 2021-03-21

### Changed

- Now uses the same adjustment multiplier as production bills to allow more fine-grained bound configuration. (These modifier keys are the Ctrl and Shift buttons by default.)
- Only show GUI buttons when selecting a single zone. Otherwise, you'd get a set of buttons for every zone selected, which was messy.

### Fixed

- Latch mode didn't get calculated on enable, so the growing zone description could show the current state as "Unknown." This value is now calculated on enable (in addition to being regularly calculated every in-game hour), to avoid this.

## [0.1.0] 2021-03-21

### Added

- First implementation of the mod.

[Unreleased]: https://github.com/ilyvion/farming-hysteresis/compare/v0.15.0...HEAD
[0.15.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.14.0..v0.15.0
[0.14.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.13.1..v0.14.0
[0.13.1]: https://github.com/ilyvion/farming-hysteresis/compare/v0.13.0..v0.13.1
[0.13.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.12.1..v0.13.0
[0.12.1]: https://github.com/ilyvion/farming-hysteresis/compare/v0.12.0..v0.12.1
[0.12.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.11.0..v0.12.0
[0.11.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.10.0..v0.11.0
[0.10.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.9.2..v0.10.0
[0.9.2]: https://github.com/ilyvion/farming-hysteresis/compare/v0.9.1...v0.9.2
[0.9.1]: https://github.com/ilyvion/farming-hysteresis/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.8.2...v0.9.0
[0.8.2]: https://github.com/ilyvion/farming-hysteresis/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/ilyvion/farming-hysteresis/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/ilyvion/farming-hysteresis/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.5.1...v0.6.0
[0.5.1]: https://github.com/ilyvion/farming-hysteresis/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/ilyvion/farming-hysteresis/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/ilyvion/farming-hysteresis/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/ilyvion/farming-hysteresis/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/ilyvion/farming-hysteresis/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/ilyvion/farming-hysteresis/releases/tag/v0.1.0
