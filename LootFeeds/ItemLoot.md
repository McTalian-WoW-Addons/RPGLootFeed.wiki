RPGLootFeed's Item Loot feed shows you all the items you loot, including equippable items, consumables, crafting reagents, and more.

## Item Loot Options

<img src="./LootFeeds/ItemLoot_Options.png" alt="A screenshot of the Item Loot section of RPGLootFeed options panel." width="800"/>

The Item Loot page has the **Enable Item Loot in Feed** switch, **Show Item Icon** and the background override. The rest of the options are pages in the tree on the left, under Item Loot:

* **Item Count Text**
* **Item Secondary Text Options**
* **Item Quality Filter**
* **Item Type Durations**
* **Item Highlights**
* **Item Loot Sounds**
* **Item Text Style Overrides**
* **Item Loot Deny List**

Turning Item Loot off greys out all of them.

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

## The Equipment Row

Gear you can equip shows its equipment type on the secondary row, such as `[Head - Plate]` or `[Staves]`, along with any tertiary stats or sockets.

* The type is **red** when this character cannot use that kind of item: armor you can't wear, a weapon type you haven't got the skill for, a shield, or another class's relic. It is **white** when you can. RPGLootFeed asks the item's own tooltip, so the answer matches what the game itself would tell you. A level requirement does not turn it red.
* **Grey (poor quality) gear** only shows its type if you could wear it and have nothing in that slot, since that's the one case it's worth a look. Otherwise it's junk, and the row shows what it sells for instead (see **Prices for Sellable Items**).

## Item Highlights

**Item Highlights** makes a row glow around its icon when an item is worth noticing. Each reason has its own switch and its own **Color**, so you can tell them apart at a glance.

| Reason | Highlights | Default | Default color |
| --- | --- | --- | --- |
| **Highlight Mounts** | Mounts | On | Purple |
| **Highlight Legendary Items** | Legendary items | On | Orange |
| **Highlight Items Better Than Equipped** | Gear that is an upgrade over what you wear | On | Green |
| **Highlight Items with Tertiary Stats or Sockets** | Gear with a tertiary stat (such as Speed or Leech) or a socket | On | Cyan |
| **Highlight Quest Items** | Quest items, and items that begin a quest | Off | Gold |
| **Highlight New Transmog Items** | Items whose appearance you haven't collected | Off | Pink |

An item that matches more than one reason uses the first one in the table. On Retail, new transmog highlights use the game's own effect, so the **Color** doesn't apply to them.

## Sounds, Text Style and the Deny List

* **Item Loot Sounds** plays a sound of your choice when you loot a mount, a legendary item, an item that is better than what you have equipped, or a new transmog. Each has a switch and a sound to pick.
* **Item Text Style Overrides** gives quest items their own text color. Turn on **Override Text Style for Quest Items** and pick the **Quest Item Color Text**. It replaces the item quality color of the link.
* **Item Loot Deny List** hides items you never want to see. **Ignore Item IDs** takes a comma-separated list of item IDs.

[General Features]: ./GeneralFeatures

