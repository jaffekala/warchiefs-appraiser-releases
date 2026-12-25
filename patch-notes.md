## 1.3.0 (2026-12-25)

### Currency tab

- Added a Currency tab to the main window. It shows the prices of Currency Exchange items in Divine, Chaos and Exalted Orbs, as averages of the last full hour.
- Added a list for your own items on the "Prices" page, next to the most traded ones. Type an item's name to add it.
- Added a "Pairs and flips" page. Pick two items to see how much you get for one in the other, directly or through a third item.
- Added a list of flips that shows the profit, gold fees and trade volume of each one.
- The exchange rate button at the top of the price check now opens these prices, instead of a list of Divine Orb fractions.

### Price check

- Items on the Currency Exchange now show their exchange prices of the last full hour, instead of player listings from the trade site.
- Rare items now start with the mods ticked that top players have together on one item. This doesn't include jewels.
- Added a "Ticked mods" setting on the Price check tab, which replaces "Default all filters to enabled". Pick which mods are ticked when a price check opens.
- Added a line below the mods that shows how many rares of top players have all the ticked mods.
- Added a "Runes" window that replaces the old rune editor. Click a rune to see the item's price with it, search runes by name or effect, or see the runes that top players use most.
- Added a "Quality" window that replaces the old catalyst editor. Click a catalyst to see the item's price with it.
- Added lists of the mods that Bloodvials and desecration bones can give to each item type, and how many top players' items have each mod.
- Listings can now be sorted by every column except the seller. Click a column title to sort, and click it again to reverse the order.
- Added a "?" button at the top of the price check. Click it to see what to click first in the window.
- Listings now fade out and the Search button lights up when you change a filter, instead of the listings disappearing at once.
- Added a message that suggests unticking a mod when a search finds few or no items.
- Price checks now always search for instant buyouts.
- "Not Corrupted" is now a row under "More filters", instead of a button above the mods. Corrupted items have a "Corrupted" row instead.
- The value of an item's runes is now written out with the price of the runes and the cost of the Orb of Extraction, instead of a row of icons.
- Unknown items and mods are now looked up in the trade site's item list automatically, instead of with a button.
- The circle on the "Rate limiting" button is now green, turns orange at 75% and turns red when a limit is full.
- Removed the "Instant" menu above the listings, and its default settings for sellers, listing time, league and currency.
- Removed the saved runes that the app put into empty sockets.
- Removed the colored dots that showed whether a seller is online.

### Top players panel

- The top players panel now uses the gear of 4,507 top players instead of 3,813.
- Prefixes and suffixes are now in separate lists.
- The ascendancies that use a mod now open in a window next to the panel. Click a base type or a unique to see its ascendancies too.
- Added a "Duplicates" list for Mageblood that shows how many duplicate Legacies top players have.
- Weapons from all weapon sets are now included, instead of only the first set.
- The usual DPS of top players' weapons no longer includes weapons with less than half the DPS of the player's strongest weapon.
- Added animations that show what changed when you pick an ascendancy. Bars slide, rows move and the biggest changes light up.

### Start tab

- Added a list of features. Click one to open it.
- The item search now also finds 27 permanent bonuses from quests and Expedition, such as Medved's Boon. Type a name or an effect, such as Spirit, to see where to get it.
- Uniques opened from the item search now show their mods with the possible rolls. Tick a mod to search for a minimum roll.
- The item search now shows "can't drop" next to 11 uniques that no longer drop, such as Demigod's Virtue.

### Settings

- Settings are now grouped under titles, and most of them have an explanation below the name.
- Added a "Find a setting" search above the tabs. It also finds English words when the app is in another language.
- The keys for /hideout and /exit are now on the Hotkeys tab. Other chat commands still work if you gave them a key.
- "Clipboard delay" is now on the General tab instead of the Price check tab.
- "Click outside the app's windows to return to the game" is now on the General tab instead of the Appearance tab.
- "Read the game's log file" is now only on the Leveling tab, instead of on two tabs.
- The version list and title on the About tab now stay in place while you scroll the patch notes.
- Removed the Chat tab.
- Removed the Help tab and the tips. Hover over a button to see what it does.
- Removed the setting for switching stash tabs with Ctrl + mouse wheel, because the game does this itself.

### Appearance

- Added six darker color themes: Black and gold, Black and red, Iron, Night blue, Dark moss and Dark violet.
- Added your own color themes. Click "New theme", then pick a name, a panel color and a highlight color.
- Added a color picker with opacity for the shade over the game, instead of a text field for an rgba code.
- Added click sounds. Change their volume on the Appearance tab, or mute them with the speaker button at the top of the main window.
- Added an "Animations" setting to turn animations off.
- "UI scale" now sets the size of all text and windows in percent, instead of a font size in pixels.
- Changes on the Appearance tab are now saved at once, without the Save button.
- Buttons, tick boxes, hover notes and scroll bars now have the same look in every window.
- The Ember and Crimson themes now have different highlight colors, so they no longer look like warnings.

### Languages

- The price check now reads items in any supported game language, whatever language the overlay is set to.
- Added a language button below the tabs of the main window. It replaces the language setting on the General tab and works without the Save button.
- Added an "English item names" setting on the General tab, for a game in another language.
- The item search on the Start tab now finds items by their English name in every language.
- Added translations of all app texts in German, Spanish, French, Portuguese, Russian, Thai, Korean, Japanese and Traditional Chinese.

### Widgets

- Added a Widgets tab, where you turn each widget on or off with a tick box. A widget keeps its place and content while it is off.
- Added a "Map times" widget that shows the time of your current map, your last map and your average.
- Widgets now move by dragging their title bar, which also has the buttons to edit and hide them.
- The XP tracker now shows the monster level of your area and the monster levels that give full XP, instead of "Over".
- The XP tracker now says what is missing when it can't read the game's log file.

### Fixes

- Fixed Ctrl + Alt + D often not opening the price check on items with underlined words.
- Fixed Ctrl + mouse wheel over the stash skipping a tab.
- Fixed holding Shift + Space typing spaces into the item search.
- Fixed Shift + Space not closing the main window while you keep holding Shift.
- Fixed Bat Idol missing from the list of runes.
- Fixed runes for any weapon or any shield missing on most weapons and shields.
- Fixed wrong numbers on about 20 runes, such as Tecrod's Gaze.
- Fixed Mageblood searches for 2 duplicates with one ticked Legacy showing belts without those duplicates.
- Fixed the top players panel not marking the Legacies of your own Mageblood.
- Fixed the XP tracker showing level 1 after a restart until your next level-up.
- Fixed the XP tracker showing too much XP for characters above level 65. At level 97 in an area with monster level 81, it now shows 0.44% instead of 4.4%.
- Fixed the game's log file not being found when the game is on another drive than C.
- Fixed a new stopwatch starting with the time of a deleted one.
- Fixed pictures being added to the wrong image strip.
- Fixed tabs in the main window moving when you open another tab in German and other languages.
- Fixed the price check not opening for some skill gems when the game is in Thai.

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
