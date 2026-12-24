## 1.2.1 (2026-12-24)

- The item search on the Start tab now finds the new items of patch 1.0.1: Bat Idol, Bloodbound Essence, Essence of the Sanguar, Goldshaper, Gatecrasher, Zalatl's Ire, Anoint in Blood, Toxic Residue, Scattered Fragments, Enriched Crimson Amulet and Enriched Bloodstone Amulet.
- The price graph now shows a single point for items with only one day of prices, instead of no graph.
- The About tab now loads the patch notes from GitHub, and shows the notes of an available update before you install it.
- Fixed Bat Idol, Bloodbound Essence and Essence of the Sanguar being searched as normal listings instead of on the currency exchange.
- Fixed Runeforged versions of Redbeak, Bluetongue, Greentusk, Winter's Bite, Ancestral Arbalest, Viper's Pledge and Seske's Spoon being searched and priced as the normal versions.
- Fixed the price check failing for Runeforged versions of Gatecrasher and Edge of Confluence.
- Fixed the Corrupted Blood mods of the two new essences and two mods of Anoint in Blood not being recognized.
- Fixed missing pictures for Bat Idol and more than 100 other items, such as Tempered Runes, Zarokh's Reliquary Keys and many Runeforged and Runemastered armours.

## 1.2.0 (2026-12-24)

### Main window

- Shift + Space now opens the main window, which replaces the old menu and the settings window.
- The Start tab now has an item search. Type an item's name to see its price from poe.ninja, and click it to open the price check.
- The About tab now shows the patch notes of every version.
- The Save and Cancel buttons now only show after you change a setting.
- The main window is bigger than the old settings window and opens with a shorter animation.

### Top players panel

- The top players panel now uses the gear of 3,813 top players instead of 2,499.
- Added a class and ascendancy filter. Click the button next to "Ascendancies" to pick one or several.
- Added numbers to the ascendancy filter that show how many top players use your item type and how popular each ascendancy is on the whole ladder.
- Added a list of the ascendancies that use a mod. Click the mod to open it.
- Added top rolls for mods. Click "usual" above the rolls to see the roll that only 1 in 10 items with that mod reach.
- Added "More mods" at the end of the mod list, which opens the less common mods.
- Added pictures of base types and uniques.
- Added connecting lines to the list of base types and uniques, with the path to your item highlighted.
- Mods on your item are now always listed, even if few top players use them.
- Mods are now in a separate section below the base types and uniques.
- Percentages of base types and uniques are now a share of all used items of that type, such as all sceptres, instead of a share of the row above.
- Selecting "Unique" now shows how many uniques of that type top players use.
- The top players panel now keeps your selection when you check the same item again, until the app restarts.
- Removed the margin of error for percentages.

### Price check

- Added a total for Rarity of Items found, for items that have it from both an implicit and a mod.
- Added a total for attributes, for items with two or three of Strength, Dexterity and Intelligence.
- Added a circle to the "Rate limiting" button that fills up as you get close to the trade site's request limit. Hover over the button to see all limits.
- Item comparison now opens in a separate window that can be moved.
- Quality, required level, sockets and item level are now under "More filters" below the mods, instead of buttons above the mods.
- Required level can now be searched on every item that has one, instead of only on rares up to level 75.
- Totals now show "Imp" or "Aug" when an implicit or a rune is part of them.
- Mods that are part of several totals, such as "to all Attributes", now have one tick box for all of them.
- The button for the rune and catalyst editor is now next to the item's name.
- Hints and error messages in the price check no longer use small caps.
- Removed the "Collapse" button below the mods.
- Removed the count of selected stats above the mods.

### Stash searches and chat commands

- Stash searches are now copied to the clipboard instead of typed into the game. Press Ctrl + F and Ctrl + V in your stash to use them.
- The Stash searches tab now has a regex builder for Waystones. Click "Make a Waystone search", pick minimum numbers and mods to leave out, and copy the regex.
- The "Find in Stash" button is now called "Copy stash search".
- Chat commands no longer bring back your previous chat message after they are sent.

### Updates

- Most updates that need a restart now install without the installer. The app restarts by itself in about two seconds, once you have not used the overlay for a minute.
- Updates that need the installer can now install while the game is closed, instead of only when you close the app.
- The About tab now has an "Update automatically" setting. Turn it off to install updates yourself.
- Added messages in the top left corner that say when the app is about to restart, was updated or has an update to install.
- The message at app start is now smaller and in the top left corner instead of the bottom center of the screen.
- The setting for the start message on the General tab now also turns the update messages on and off.

### Fixes

- Fixed missing prices for unique flasks, Byrnabas and Splinter of Lorrata.
- Fixed nine uniques that were not recognized, including Reverie and Molten Tenet.
- Fixed damage per hit showing decimals on the item cards of trade listings.
- Fixed the "Query is too complex" error suggesting a setting that no longer exists.

## 1.1.1 (2026-12-23)

- The top players panel now only counts characters of level 97 and above.
- Holding Alt now also hides the overlay's background.
- Fixed the overlay flashing when returning to the game with Alt + Tab.
- Fixed Alt + F4 sometimes closing the game along with the overlay.

## 1.1.0 (2026-12-23)

First release, based on [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2) 1.0.104. These are the changes from that version.

### Price check

- Added a panel that shows the bases, uniques and mods top players use in that item slot.
- Added item comparison. Hold Shift over a listing, or click it, to compare it with your item.
- Added prices from your earlier searches.
- Added damage per hit for weapons, also as a search filter.
- Added an arrow to totals such as Armour, DPS and resistances that lists the mods behind them. Each mod can be searched on its own.
- Added a price trend for the last 1, 2, 3 or 7 days.
- Added a settings button to the title bar.
- Mods now take one line each, with their tier next to the numbers.
- The Base item tab is now available for items with 20% quality.
- Mods marked in the map check are now shown when you price check a Waystone.
- Greater and Perfect orbs now show converted prices.

### Item cards

- Added prefix, suffix and tier labels to mods.
- Added separate markings for fractured, desecrated, crafted and corruption mods.
- Added 649 missing pictures of uniques, base types and gems.
- Fire, cold and chaos text is now easier to read.

### Interface

- Added color themes in Settings > Appearance.
- Added a list of all hotkeys in Settings > Hotkeys.
- Added a list of the main hotkeys to the Shift + Space menu.
- Added a log file that can be opened from the tray icon.
- Most updates now load without restarting the app.

### Removed

- Removed the Path of Exile 1 leftovers: the Syndicate cheat sheet, the Delve grid, the Heist gem reader and three map mods.
- Removed the Item search window.
- Removed settings that had no effect.

### Trade site

- The app now sends fewer requests to the trade site.
- Fixed searches being sent too early after the trade site asked the app to wait.
- Fixed some searches and prices, such as chaos damage missing from total DPS.

### Fixes

- Fixed about 40 mods that were not recognized, including those on Greentusk.
- Fixed the price check staying blank after an item with a mod the trade site can't search for.
- Fixed several crashes, including one when the settings file could not be saved.
- Fixed a crashed overlay blocking all mouse clicks in the game.
- Fixed damaged settings files being overwritten. The app now keeps a copy.
- Fixed chat commands being sent repeatedly while the hotkey is held.
- Fixed chat commands being typed into other programs.
- Fixed the game coming to the front while another program is in use.
- Fixed Cancel in Settings not undoing a language change.
- Fixed the rune editor not allowing empty sockets.
- Fixed websites in your browser being able to connect to the app and change its settings.
