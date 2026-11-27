This page contains summary information about the settings of RPGLootFeed that are not specific to any one loot feed. Each section below is its own page at the top level of the options panel, next to the per-frame pages. For more information about the various loot feeds, please visit the [Loot Feeds] page.

## General

The **General** page has two things: **Quick Actions** (toggle test mode, clear the feed rows, and toggle the loot history) and the minimap icon.

### Minimap Icon

The minimap icon can be enabled to allow quick access to the addon options and other features. Once enabled, you can drag the icon around the minimap to place it where you want.

<img src="./MinimapHover.png" alt="A screenshot of the tooltip when hovering over the RPGLootFeed minimap icon, it shows the addon version and left-click and right-click actions." width="400"/>

Left-clicking on the the icon will open the options menu. Right-clicking provides a menu with a few quick actions including clearing the feed, showing the loot history (if enabled), and showing addon notifications.

<img src="./MinimapRightClick.png" alt="A screenshot of the right-click menu of the minimap icon, it has a features." width="400"/>

## Feed Options

<img src="./FeedOptions.png" alt="A screenshot of the Feed Options page of RPGLootFeed options panel." width="800"/>

Settings that change how every feed shows its rows.

* **Show '1' Quantity**: If enabled, the quantity `x1` is shown for loot that has a quantity of 1. If disabled, single-quantity loot shows no quantity at all.
* **Hide All Icons**: Hides all icons in the loot feed.
* **Show Bag and Bank Counts**: Replaces the total item count with where the items are: an icon and number for your bags, your bank (including the reagent bank), and your warband bank, leaving out places that hold none. For example `[bag] 12  [bank] 30`. This only applies to [Item Loot], and only when the item count text is enabled for the frame. A legend under the option shows which icon means what. The bag and bank icons are [Twemoji](https://github.com/twitter/twemoji) graphics (CC-BY 4.0), also credited on the in-game About page. Off by default.

## Loot History

<img src="./GeneralFeatures/LootHistory_Options.png" alt="A screenshot of the Loot History page of RPGLootFeed options panel." width="800"/>

While there is a [Loot History] feature in RPGLootFeed, having a chat tab for loot can be enough for some players. If you prefer to see the loot history in the RPGLootFeed style, though, you can enable the Loot History feature on its page in the settings. Once enabled, you can specify the number of rows of history to store.

When Loot History is enabled, by default a "spellbook" icon will be visible to the bottom left of each frame's feed and clicking on it will toggle history mode. You can disable this "tab" in the settings if you prefer to not have it visible, but then you can only show history by using the minimap icon (if enabled) or the command `/rlf history`. The tab can also be freely positioned and resized.

Loot History can also be opened by scrolling the mouse wheel over the "scroll wheel target", an area that matches the main feed's size by default. To avoid accidental triggers you can require a double scroll within a time window. You can also change the target's width, height, anchor and offsets, and optionally show a border when you hover it so you can see where it is.

## Tooltip Options

<img src="./TooltipOptions.png" alt="A screenshot of the Tooltip Options page of RPGLootFeed options panel." width="800"/>

You can enable showing tooltips when hovering over item or currency rows in the feed with **Enable Item/Currency Tooltips**. Once enabled, you can also choose to only show them while holding the SHIFT key with **Show only when SHIFT is held**.

If all interaction with rows is disabled (see below), tooltips can't show and the page tells you so.

## Interactions

<img src="./Interactions.png" alt="A screenshot of the Interactions page of RPGLootFeed options panel." width="800"/>

The feed's mouse interaction behavior is configured on the **Interactions** page of the options panel.

* **Disable All Interaction With Rows**: Turns off all mouse interaction with loot rows: loot rolls (Need/Greed/Pass), item tooltips, item clicks, right-click to dismiss, hover highlights, and locking a row on hover. You are asked to confirm first.
* **Disable Mouse Interactions In Combat**: When enabled, all loot feed rows become fully click-through during combat. This prevents the feed from intercepting mouse clicks that would otherwise interfere with camera rotation, targeting, or other gameplay inputs. Icons stay visible; they just stop receiving the mouse. Rows are automatically made interactive again once combat ends. This setting is enabled by default.
* **Lock Rows On Hover**: Locks a row's position while the mouse is over it so it doesn't shift when other rows exit.
* **Item Clicks**: Allows clicking an item to open its link, dress up, or link it in chat.
* **Right Click To Dismiss**: Allows right-clicking anywhere on a row to dismiss it. While on, the whole row captures clicks, so the camera can't be dragged over empty row space. Turn this off to let clicks and camera drag pass through; rows can then only be dismissed by waiting.
* **Roll Buttons**: Allows clicking the Need, Greed, and Pass buttons on loot roll rows.

Each frame can override these settings for itself with **Override Global Interaction Settings** in the frame's own options.

## Secondary Row Text

Secondary row text can be enabled for each frame with **Enable Secondary Row Text** in that frame's [Styling] settings. For more information on Secondary row text, please see the [Terminology] section of the [Home] page.

[Loot History]: ./LootHistory
[Loot Feeds]: ./LootFeeds
[Item Loot]: ./ItemLoot
[Styling]: ./Styling
[Home]: ./Home
[Terminology]: ./Home#terminology---anatomy-of-the-loot-feeds
