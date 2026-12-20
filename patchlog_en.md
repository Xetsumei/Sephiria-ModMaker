# Sephiria ModMaker — Update history

## 2.5.42 — 2026-12-20

- Fixed players who subscribed to the same Workshop mods being unable to join each other because their session keys differed.
- Item, weapon and magic numbers are now decided only by the enabled mods. A mod whose numbers had been shifted before changes numbers once, so its items may appear different in a save in progress.
- Added *Include files that subscribers can translate* to Workshop info. When enabled, translation files for each language and a guide are added to the Workshop package.
- Fields left empty in a translation file now show the original text. Rarity names are included in translation files too.

After updating the editor, update the bundled runtime to **2.5.42** too. Before publishing Workshop mods, make sure the subscribed runtime has been updated to 2.5.42. In co-op, everyone needs 2.5.42.

## 2.5.41 — 2026-11-29

- Checked the runtime against Sephiria 1.1.4.
- Fixed random item grant effects giving Advanced artifacts whose combo requirement was not met.
- Fixed the Rarity manager rolling a rarity that only had Advanced artifacts left, leaving a reward slot empty.
- Fixed fewer than three Miracles being offered when many Miracles were banned with Vanilla ban.
- Motion speed now also applies to weapons that use their own weapon animation.

After updating the editor, update the bundled runtime to **2.5.41** too. Before publishing Workshop mods, make sure the subscribed runtime has been updated to 2.5.41.

## 2.5.40 — 2026-11-08

- Added **Russian, Polish and Spanish** to the editor UI. Select a language in Preferences.
- The three languages are also available as a mod’s base or additional language, for content names, descriptions, effects, criteria, rarity names and Workshop titles/descriptions.
- Split localization export now includes `lang_ru.json`, `lang_pl.json` and `lang_es.json`. Untranslated fields fall back to the base language; existing languages and custom locales are preserved.
- Vanilla reference text and built-in runtime stat labels and messages support the new languages too.

After updating the editor, update the bundled runtime to **2.5.40** too. Before publishing Workshop mods, make sure the subscribed runtime has been updated to 2.5.40.

## 2.5.39 — 2026-11-02

- **Sephiria ModMaker Runtime** is now on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3831844284). Mods exported for the Workshop link to it as a dependency automatically, so subscribers are told to get the runtime too. If the description is left empty, the default description includes a link to the runtime.
- The runtime installed into `WorkshopLocal` during export is for testing only. Do not upload it, as that would create a second item with the same name.

When using the Workshop, upload mods saved with this version after the subscribed runtime has updated to 2.5.39. Mods saved with this version require runtime 2.5.39 or later.

## 2.5.38 — 2026-11-02

- **Steam Workshop support.** Following Sephiria 1.1.0's Workshop mod system, the new **Export for Workshop** button creates a Workshop package in the game's `WorkshopLocal` folder. Test it from the Steam Workshop panel on the game's title screen, then publish it with **Upload to Workshop**. Mods made with ModMaker need the **Sephiria ModMaker Runtime** mod subscribed as well.
- **Project → Workshop info** in the left list sets the title, description (per language), thumbnail, tags and modId shown on the Workshop. Without a chosen thumbnail the default ModMaker image is used, and images over 1 MB are shrunk when chosen.
- Mods loaded from the Workshop are turned on, off and ordered in the game's Workshop panel; the "ModMaker info" window only lists them. The Workshop runtime keeps its records in `AppData\LocalLow\TEAMHORAY\Sephiria\ModMakerRuntime` and takes over the ID map and settings of the AddOns runtime the first time it runs.
- The AddOns runtime and the Workshop runtime cannot run together. Exporting asks whether to turn the AddOns one off; **Install to game** turns it back on.
- Mods with scripts must be rebuilt before they can be exported for the Workshop, and they go through the game's code review.
- Fixed **character bans** in Vanilla ban (dressing banned characters as another one) and the **fruit skewer exclusion** of combos (sapphire bonus fruit) not working after the game's 1.1 update.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.38 as well. When using the Workshop, **Export for Workshop** updates the runtime package too. Mods saved with this version require runtime 2.5.38 or later.

## 2.5.37 — 2026-10-15

- Fixed the **starting weapon** of mod-made characters not being applied. When several mods are installed or IDs overlap, a mod weapon's ID can be moved automatically, and the starting weapon ID written on the character did not follow the moved ID. It now follows it, and so does the starting weapon of costume patches.
- Fixed characters with a starting weapon being switched back to the ordinary starting weapon when they **leave the training room**, even with "starting weapon only" on. They now take their own starting weapon again.
- The starting item list is now split on `，`, `、` and `;` as well as commas, so a list written on one line is no longer read as a single item. The game log now records how many starting items were applied.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.37 as well. Mods saved with this version require runtime 2.5.37 or later.

## 2.5.36 — 2026-10-11

- Added **player stun grace** to the Mod info tab. After the player is stunned, they cannot be stunned again for the set number of seconds, which stops several stunning enemies from chaining stuns with no gap. Empty or 0 keeps the game's behaviour. The setting applies to every player in the game.
- Weapon **attack replacement** now has **Damage element** and **Physical share (%)**. Choose the replacing attack's element (physical, fire, ice, lightning) and blend physical and elemental attack power at any ratio.
- The monster picker now shows a small picture of each monster. Pictures appear after you run the game once to refresh the reference data.
- Only when **DungreedEnemies** is installed, its monsters' projectiles can be borrowed by attack replacement and fire-attack effects. Without that add-on they do not appear, and ModMaker contains none of its content.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.36 as well. Mods saved with this version require runtime 2.5.36 or later.

## 2.5.35 — 2026-09-29

- Fixed some costumes (for example, Deer) failing to open with the error "Several characters' frames for the same action are mixed". The game's costume contained one image from another character; it now opens using that costume's own images.
- Some error messages that only appeared in Korean are now shown in the language selected in the editor.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.35 too. Mods saved with this version require runtime 2.5.35 or later.

## 2.5.34 — 2026-09-29

- Fixed effects with the `On hit` trigger and a `Fire an attack` action **multiplying their shots without end**: every shot that landed fired the effect again. With the default setting (`Real attacks only`), hits from shots fired by a mod effect no longer count as attacks. Vanilla artifact and spell damage still count, as before.
- Added **Weapon attacks only** to `Counts as a hit`. It reacts only to hits dealt directly with your weapon, which suits items that fire extra shots on basic attacks. `Every hit I deal` still counts all damage, as before.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.34 too. Mods saved with this version require runtime 2.5.34 or later.

## 2.5.33 — 2026-09-27

- Added a **Rarity manager** tab (`Mod-wide features → Rarity manager`). Edit the game's rarities (Common · Uncommon · Rare · Legendary · Eternal) or create **new rarities**. The settings apply to the whole game, not just this mod's items.
  - **Drop chance**: choose Game chance as is · Game chance × multiplier · Fixed chance (%). Applies to level-up and combat rewards, merchants, the pocket dimension shop and miracles, with a preview of the chances at luck 0.
  - **Color**: set a name color and a gradient end color. The gradient is applied to item names in tooltips, horizontally (or top-to-bottom per letter).
  - **Wishing fountain cost**: change how many slots one item of each rarity takes.
  - **Where it appears**: items of the rarity do not appear in unchecked places among level-up reward · combat reward · merchant · pocket dimension shop · miracle · mystic pot · alchemy · wishing fountain · random grant from effects.
  - New rarities show up in the Items tab's rarity list right away. The `Base rarity` decides the icon frame, default price and default fountain cost. They never come out of the mystic pot and count as their base rarity when put in.
- Added **Keep out of the fruit skewer** to combos. The combo itself (effects, tooltips, journal) stays; it is only removed from the fruit skewer's fruit list, the sapphire bonus fruit and the skewer's drop weights.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.33 too. Mods saved with this version require runtime 2.5.33 or later.

## 2.5.32 — 2026-09-22

- Fixed `Tools ▾ → Dark mode` not actually switching to the dark theme. Only the menu's check mark turned on while the colours stayed light, and picking Dark in `Preferences → Appearance` did nothing either. The change now applies at once, including to windows that are already open.
- Fixed hover descriptions being **cut off at the right edge**. Long tooltips now wrap onto more lines so the whole text is readable.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.32 too. Mods saved with this version require runtime 2.5.32 or later.

## 2.5.31 — 2026-09-21

- Added a **dark theme** to the ModMaker window. Flip it from `Tools ▾ → Dark mode`, or pick Follow the system / Light / Dark in `Preferences → Appearance`. The default follows the system, and a change applies right away without a restart.
- Added **Restart the game** to `Preferences → ModMaker Runtime` and to `Tools ▾`. The game reads mods only at startup, so pressing this after `Install to game` shows your edits immediately. A run in progress resumes from the game's own save point.
- Fixed a negative value in the **Upgrade an item** effect action doing nothing at all. The enchant count can now go below zero, so the item's level really drops, and an artifact whose level falls below zero turns off. When an upgrade cannot be applied, the reason (max level is 0 · already fully enchanted) is written to `Player.log`.
- **Costume patches** can now remove a game character's stats. Turn on `Replace the original stats with the list below` and leave the list empty for a character with no stats at all, or press `Copy the original stats` and delete only the line you want gone. A value of 0 turns the effect off but the line still shows on the character select screen, so delete the line itself to remove it (for example the scholar lizard's `MP resonance`).
- Added the artifact option **Party unique**. Only one may exist in the whole party; while anyone carries it, it is dropped from everyone's rewards, shops, mystic pots, miracles, dimension pocket and alchemy candidates. The tooltip's `[Unique effect]` becomes `[Party unique]`.
- When **DungreedEnemies** is installed in the game, its monsters and assets are available too. The asset library lists `[Dungreed]` sprites and animations, the weapon hit sound picker offers its sound effects, and 121 monsters (18 bosses) appear in the enemy edit and enemy add lists. Nothing is added when it is not installed.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.31 too. Mods saved with this version require runtime 2.5.31 or later.

## 2.5.29 — 2026-09-18

- Fixed the **Upgrade an item** effect action raising only the enchant count without actually raising the item's level. This covers every case where the upgrade seemed not to trigger, such as an item upgrading itself on `Once on first acquisition`.
- Fixed items with `Disable wishing fountain` checked being taken into a run through the game's **presets** (applying, pasting, or editing the list in the preset window). They no longer appear in the preset window's list editor, and are not given at run start even if an already saved preset contains them.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.29 too. Mods saved with this version require runtime 2.5.29 or later.

## 2.5.28 — 2026-09-18

- The 23 stats the game reads **as on/off only** (`ABSOLUTE_EVASION`, `MP_SHIELD`, `INFINITY_MP`, `INFINITY_DASH` and others) now accept **0 (off) or 1 (on) only**. The game never looks at their size, so 2 and 5 both simply mean on. The `Input unit` column shows `On 1 / Off 0`, and values by level such as `0,0,1` still let a stat **switch on from a given level**.
- If an older `mod.json` has 2 or more in such a stat, the game clamps it to on (1) when loading and writes which mod and which stat to `Player.log`. Anything above 0 is on in the game, so behaviour does not change.
- Removed the stray `%` from the input unit of `EVASION_DISABLE` and `GOLD_HAND`.

## 2.5.27 — 2026-09-18

- Item descriptions with a use limit now show the **actual remaining uses**. A `(1 use)` produced by `First acquisition` becomes `(0 uses)` after use, and each item counts separately in the bag, on the floor and in sell lists. An open description updates right away.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.28 too. Mods saved with this version require runtime 2.5.28 or later.

## 2.5.26 — 2026-09-18

- Added **Mod-wide features → Vanilla ban**. Right below `Mod info` in the left list, check vanilla items, weapons, costumes, miracles and talents to hide them from players while their data stays in the game. They are left out of rewards, shops, choices, the journal and selection screens; items already owned and saves are not broken.
- The **Upgrade an item** effect action now upgrades the item instead of its slot. It enchants the chosen item as many times as the value (a negative value removes enchantments), so the upgrade follows the item when it is moved. Like the game's enchanting, it only applies to artifacts and only up to their max level.
- `Only show my room to players with the same mods` is now always on. The setting line in the `ModMaker Info` window was removed and `lockMultiplayer` in `config.json` is no longer read.
- Fixed `Create patch from selected item` in the Vanilla Reference jumping to a tab other than Item Patch.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.26 too. Mods saved with this version require runtime 2.5.26 or later.

## 2.5.25 — 2026-09-17

- The **Player size** and **Ranged projectile size** stats now apply wherever a stat can be granted, not only from artifacts: miracles, combos, talents, buffs, weapons, effects, party sharing and vanilla artifact patches. Stat amplification applies to them like any other stat.
- Checked that Ranged projectile size reaches every projectile fired by weapons, magic and artifacts. When a size is actually applied, a `크기 스탯 적용` (size stat applied) line is written to `Player.log` so it can be confirmed.
- Fixed the character's facing direction possibly flipping at the moment Player size changed.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.25 too. Mods saved with this version require runtime 2.5.25 or later.

## 2.5.24 — 2026-09-17

- Redesigned the **Asset library** window. It now opens as a thumbnail grid and can switch to a list view. Added per-type result counts, sorting, thumbnail size, zoom and background options, and shortcuts to other animations of the same subject. Scrolling stays smooth even with a very large library.
- Added **save backups and autosave**. Each save keeps the previous `mod.json` in the mod folder's `.modmaker-backups` (10 copies by default), and the editor now asks before the first save overwrites a folder that already contains a mod. Autosave can be toggled and its interval changed in Settings (10 minutes by default). Open backups from **Save backups** in the Tools menu.
- Fixed values oscillating endlessly when stat conversion fixed elemental damage or moved it to another element, interacting with the **Highest elemental damage** bonus.
- Fixed artifacts with an **on first pickup** effect still appearing unused after the effect had fired.
- Stats that potions grant without a duration are now applied the same way as vanilla potions. Fixed them disappearing after continuing a save or carrying over into the next run.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.24 too. Mods saved with this version require runtime 2.5.24 or later.

## 2.5.23 — 2026-09-17

- Choose which individual constant stats to share with your party. Shared rows receive a **Stat sharing** label in the game tooltip.
- Stat conversion and reservation now support maximum HP, maximum MP and related values, also available to activation criteria and damage formulas. Fixed several stats, including defense, critical damage and elemental amplification, being read as zero.
- Corrected usage-count tooltips for limited-use artifacts after dropping or selling them.
- Fixed **buff lost** effects being skipped when a buff linked to an item is removed as that item is lost. Applies to both normal and active artifacts.

After updating the editor, use **Install to game** to update the bundled runtime to 2.5.23 too. Mods saved with this version require runtime 2.5.23 or later.

## 2.5.22 — 2026-09-16

- Added an **asset library** to the vanilla browser. Read images, frame animations and original animation data from the installed game without launching it, then search, preview and import them.
- Image and animation browse buttons also open the library. Imports preserve image pivots, in-game scale, animation FPS and looping information.
- Search and preview sound effects and BGM, then select them for weapon attack sounds. The extraction tool is bundled; no separate Python installation is needed.

## 2.5.21 — 2026-09-16

- Updated the distribution files.


## 2.5.20 — 2026-09-16

- Fixed **trigger effects on active artifacts never running**. The editor let you author them, but the game dropped them entirely. Active artifacts now handle triggers exactly like normal ones.
- Updated the distribution files.


## 2.5.19 — 2026-09-16

- Fixed ModMaker-provided stats (merchant stock, merchant legendary stock, merchant money, potion drink speed, miniboss reward dice, and the existing size stats) showing in game only as **"(unknown stat)"** in 2.5.18. The stats were re-registered in the wrong order and dropped out of the game's stat table.
- Updated the distribution files.


## 2.5.18 — 2026-09-16

- Fixed item tooltips showing **another artifact's description**. A single stat name the game does not know kept the tooltip from refreshing at all; now only that one stat line is skipped.
- **Merchant stock, merchant legendary stock, merchant money, potion drink speed and miniboss reward dice** are now supported by ModMaker itself, so they work without any additional add-on.
- These stats ship with names and descriptions, and their **tooltip line writes itself** (for example, "Merchants in a new area stock 2 more artifacts") — no effect text needed.
- Stats registered by other add-ons are hidden from the stat list, because they do nothing for players who do not have that add-on. Mods already built with such a stat still save normally. (Run the game once to refresh the reference dump.)
- List rows now render color and bold tags in names **as they look**, instead of printing the tags as text.
- Updated the distribution files.


## 2.5.17 — 2026-09-16

- README and patch notes are available in the GitHub repository and are not included in release ZIPs.
- The editor checks for updates on every launch. A new version opens an update dialog; dismiss it to update later from the banner. Automatic dialogs respect disabled checks and skipped versions.

- Updated the distribution files.


## 2.5.16 — 2026-09-16

- Updated the distribution files.


## 2.5.15 — 2026-09-16

- Updated the distribution files.


## 2.5.14 — 2026-09-16

- Item effect descriptions can include values for each level, with a preview.
- Updated the distribution files.


## 2.5.13 — 2026-09-15

- Updated the included documentation.

## 2.5.12 — 2026-09-15

- Release update history is available in the `patchlog` files.

## 2.5.11 — 2026-09-15

- The editor checks for new releases at startup. Click Update now to download and restart it.
- Check manually under Tools → Check for updates. Automatic checks can be disabled, and individual versions can be skipped.
- Failed update checks no longer report that you are up to date.
- Updates preserve your mods and settings. If replacement fails, the original files are restored.
