RPGLootFeed can open the containers in your bags for you: clams, sacks, crates, coin purses, and anything else that doesn't need a key. It does this quietly in the background, and the loot you get shows up in your feed like any other loot. This feature is **off by default**.

Open Containers replaces [Open Sesame](https://github.com/Gogo1951/Open-Sesame), whose features were merged into another addon. The list of known containers started from Open Sesame's data (MIT licensed, with credit to Gogo1951).

## Open Containers Options

<img src="./OpenContainers_Options.png" alt="A screenshot of the Open Containers page of RPGLootFeed options panel." width="800"/>

Open Containers has its own page at the top level of the options panel. It is a global setting, not a per-frame one, because it does not show anything in a feed.

* **Enable Open Containers**: Turns the feature on. Off by default.
* **Minimum Free Bag Slots**: Pauses opening when you have fewer free general bag slots than this (default 4). Slots in specialty bags such as herb bags don't count.
* **Item Lists**: Shows how many items are on your Allow List and Block List, and opens the editor with **Edit Item Lists**.

## When It Opens Things (and When It Doesn't)

Open Containers waits, and tries again, whenever any of these is true:

* You are in combat, casting, or stealthed.
* You have a vendor, mailbox, bank, auction house, trade, quest, gossip or loot window open.
* Your free bag slots are below the minimum.

It opens one container at a time and waits for the loot to arrive before opening the next. If the game refuses to open an item three times in a row (for example because it is a holiday item out of season), that item is set aside until you next log in or level up.

## The Allow List and the Block List

Two lists decide everything. There are no hidden rules.

* **Allow List**: items that are opened automatically.
* **Block List**: items that are never opened. **Block wins** if an item is on both lists.
* An item on neither list is left alone.

The first time the feature loads on a character's game version, both lists are filled for you from the built-in container data. Containers that are usually worth more left sealed (for example raid gem sacks, containers holding quest items, and bind-on-pickup gear in tradeable boxes) start on the Block List, and everything else that needs no key starts on the Allow List. After that, the lists are yours: nothing in them changes unless you change it, and new containers added in future releases are added without overriding your choices.

### The Item Lists editor

<img src="./OpenContainers_ItemLists.png" alt="A screenshot of the Item Lists editor window with the Allow List on the left, the Block List on the right, and move buttons between them." width="800"/>

**Edit Item Lists** opens a window with the Allow List on the left and the Block List on the right.

* Tick one or more items, then use **>>** to move them to the Block List or **<<** to move them to the Allow List.
* **Remove** takes the ticked items off both lists.
* Type an item ID, or shift-click an item link, into **Add Item** and press Enter to add it to the Allow List.
* **Restore Defaults** replaces both lists with the built-in defaults. You are asked to confirm first, because it discards your changes.

Item names are remembered after they have loaded once, so the lists always show names. An item whose name has not loaded yet shows as "Item 1234" until it does.

## Game Version Support

For now Open Containers works on **WoW Forever** only. It has been tested there, and we'd rather add other game versions once they have been tested too. It is not yet available on Retail, Classic Era, TBC Anniversary, or Mists of Pandaria Classic, and the options page tells you so on those. Container data for Classic Era and TBC is already included, so those versions are the likeliest to come next.

It does not yet open **locked** boxes (lockboxes). A box that is already unlocked can be added to the Allow List yourself.

## Good to Know

* If you also use another addon that opens containers automatically, turn one of them off so they don't both try.
* The Item Lists editor, like RPGLootFeed's other windows, can't be driven with a game controller. The game doesn't let addon windows take controller focus.
