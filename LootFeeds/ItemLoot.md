RPGLootFeed's Item Loot feed shows you all the items you loot, including equippable items, consumables, crafting reagents, and more.

## Item Loot Options

<img src="./LootFeeds/ItemLoot_Options.png" alt="A screenshot of the Item Loot section of RPGLootFeed options panel." width="800"/>

## How Long Rows Stay

Each frame decides how long its rows stay before they begin to exit. Item Loot lets you override that in two ways. A duration of 0 means "no override".

* **Item Quality Filter**: Check which item qualities you want to show. Each quality also has its own **Show Duration**, in seconds. **Reset All Duration Overrides** sets them all back to 0.
* **Item Type Durations**: The same idea by item type, such as Consumable, Weapon, Armor, Recipe, or Quest items. Each type has its own **Show Duration** (in seconds). If both apply, the item type's duration is used. If it is 0, the quality duration is used, and if that is also 0 the frame's normal setting applies. **Reset Item Type Durations** sets them all back to 0. Item types the game version you are playing doesn't have are hidden.

## Item Count Text

**Enable Item Count Text** shows your total count of the looted item (bags, bank, and so on) after the item name. If you would rather see where those items are, turn on **Show Bag and Bank Counts** in [General Features] to replace the total with a count for your bags, your bank, and your warband bank.

## Prices for Sellable Items

**Prices for Sellable Items** chooses which price shows on the secondary row of items that can be sold: the vendor price, the auction house price, the highest of the two, or both (**Vendor Price then Auction Price** or **Auction Price then Vendor Price**), or none. The auction house price needs a supported auction house addon, chosen with **Auction House Source**.

* **Show Prices as Plain Text** shows prices as text (like `1g 2s 3c`) instead of coin icons, and **Color Code Plain Text Prices** colors the gold, silver and copper.
* **Show Source Icons On Combined Prices** puts the vendor and auction house icons in front of each price when you show both. Without it, the order alone tells the two prices apart. Off by default.

[General Features]: ./GeneralFeatures

