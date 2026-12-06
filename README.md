<div align="center">

# ImprovedUI Enhanced

Character creation and UI improvements for Baldur’s Gate 3 Patch 8.

**Maintained by [DeViLhoOD](https://github.com/Pav-Osmolski).**

[**Releases**](https://github.com/Pav-Osmolski/BG3ImprovedUI/releases) · [Installation](#installation) · [Compatibility](#compatibility) · [Djmr’s original ImprovedUI](https://github.com/TheRealDjmr/BG3ImprovedUI) · [Credits](#credits)

**Patch 8** · **v8.0.5.15**

<img src="docs/images/improvedui-enhanced.webp" width="1000" alt="ImprovedUI Enhanced banner with a gold d20 and a city gate">

</div>

## Why this fork exists

ImprovedUI Enhanced builds on bibsan’s [ImpUI_P8_Fork 8.0.5](https://www.nexusmods.com/baldursgate3/mods/16649) to improve the screens you use to create, level up and respec characters. It keeps the ImpUI module UUID and resource paths so mods that declare the original ImpUI dependency can recognise this package. bibsan granted permission to publish this fork.

### What’s new in 8.0.5.15

- **Compact class selection.** Character creation, level-up and respec have a denser class layout with keyboard and mouse. Multiclass choices use the same compact selector during level-up.
- **Spell preparation.** Character creation and level-up use scrollable spell preparation panels sized for keyboard and mouse or controller.
- **Controller feat selection.** Feat and feat-details tabs respond to whether a feat can be selected and whether the selected feat has details.
- **Scrollable hireling selection.** Longer hireling grids scroll so entries below the visible area can be reached with keyboard and mouse. Thanks to [AtilioA’s upstream contribution](https://github.com/valsan-azerty-boi/BG3ImprovedUI/pull/5).
- **Dice roll bonus icons.** The active roll screen resolves passive feature icons and supplies a fallback on keyboard and mouse and controller. The package includes the override for the alternate Clairmont controller layout.
- **Action resource icons.** Includes bibsan’s Patch 8 icon update for Ritual, Reaction and low-resolution Movement states. [Upstream change](https://github.com/valsan-azerty-boi/BG3ImprovedUI/pull/4)
- **Magic Mirror.** Registers the keyboard and mouse Change Appearance screen through the fork’s UI state machine.
- **Mod manager display.** The module appears as **ImprovedUI Enhanced**, with **DeViLhoOD** as author and a single-paragraph description.

## Installation

These steps use [LaughingLeader’s Baldur’s Gate 3 Mod Manager](https://github.com/LaughingLeader/BG3ModManager) on Windows.

1. Close the game. When upgrading from another ImpUI variant, move its old `.pak` out of the Mods folder and disable or unsubscribe from any in-game copy that would reinstall it.
2. Obtain the ImprovedUI Enhanced `.pak` from [Releases](https://github.com/Pav-Osmolski/BG3ImprovedUI/releases) and place it directly in `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods`.
3. Refresh BG3 Mod Manager, move **ImprovedUI Enhanced** to the active load order and place it before mods that depend on ImpUI. Export the load order with **File → Export Order to Game**, then launch the game.

## Compatibility

- **Game version.** Baldur’s Gate 3 Patch 8. The package runs without Script Extender and depends on `GustavDev`, which ships with the game.
- **ImpUI replacements.** Keep one package with UUID `26922ba9-6018-5252-075d-7ff2ba6ed879` installed at a time. This includes the original ImpUI, `ImpUI_P8_Fork` and Saigofu’s separate [Enhanced UI](https://www.nexusmods.com/baldursgate3/mods/25399), which uses the same UUID for compatibility.
- **Other UI mods.** Check for overlap when a mod replaces the same pages or state machines, especially character creation, level-up, hirelings and dice rolls.

## Development

`Mods/` contains the runtime metadata and UI resources. `Projects/` contains the matching Toolkit project metadata. In the Toolkit, open the console with **F11** and run `reloadUIs` to reload the interface while iterating.

## Credits

| Contributor | Work |
| --- | --- |
| **AlanaSP** | Published the original ImprovedUI. [Original mod credits](https://www.nexusmods.com/baldursgate3/mods/366) |
| **ShinyHobo** | Took over early development and added Picture Mode. [Original mod credits](https://www.nexusmods.com/baldursgate3/mods/366) |
| **Djmr** | Maintained ImprovedUI during Early Access and led the original project’s later releases. [Original ImprovedUI on GitHub](https://github.com/TheRealDjmr/BG3ImprovedUI) · [Nexus Mods](https://www.nexusmods.com/baldursgate3/mods/366) |
| **Zee** | Contributed to ImprovedUI from Patch 4 onward. [Original mod credits](https://www.nexusmods.com/baldursgate3/mods/366) |
| **bibsan** (`valsan-azerty-boi`) | Restored character creation features for Patch 8 and created the Djmr-authorised Patch 8 fork that this release builds on. Also contributed the action resource icon updates. [Patch 8 fork](https://github.com/valsan-azerty-boi/BG3ImprovedUI) |
| **NellsRelo** | Contributed controller UI fixes to the Patch 8 fork. [Upstream changelog](https://www.nexusmods.com/baldursgate3/mods/16649?tab=logs) |
| **AtilioA** | Contributed the hireling selection scrollbar. [Upstream pull request](https://github.com/valsan-azerty-boi/BG3ImprovedUI/pull/5) |
| **Saigofu (Sai)** | Created the separate Enhanced UI mod, which served as a reference for similar interface issues. [Enhanced UI](https://www.nexusmods.com/baldursgate3/mods/25399) |
| **DeViLhoOD** | Maintains ImprovedUI Enhanced and assembled the 8.0.5.15 update. [GitHub profile](https://github.com/Pav-Osmolski) |

Thanks to the contributors and testers across the ImpUI projects, to **Zerd** for the original README, and to **Norbyte** for [LSLib](https://github.com/Norbyte/lslib).

Baldur’s Gate 3 is developed and published by **Larian Studios**. ImprovedUI Enhanced is a community fan project. Baldur’s Gate 3 and related game assets and trademarks belong to their respective owners. Portions of the underlying materials are property of **Wizards of the Coast LLC** and used under its [Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy).
