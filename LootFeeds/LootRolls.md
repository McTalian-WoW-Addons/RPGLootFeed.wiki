RPGLootFeed's Loot Rolls feed shows group loot rolls in the feed, so you can roll without the default roll windows and see who won.

While a roll is open, the row shows the item, buttons for each choice you have (Need, Greed, Transmog, Disenchant, Pass) and a countdown bar. When you choose, the buttons go away and your choice is shown. Once the roll is decided, the row shows the winner and stays for a while so you can read the result. Hover a roll to see everyone's rolls.

Loot Rolls can be enabled on any frame. You can even give rolls a dedicated frame by creating a new frame and enabling only Loot Rolls on it. It works on any game version that has group loot rolls.

## Loot Rolls Options

<img src="./LootFeeds/LootRolls_Options.png" alt="A screenshot of the Loot Rolls section of RPGLootFeed options panel." width="800"/>

The options are per frame, in three groups.

### Roll Buttons

* **Show Roll Buttons**: Shows the Need, Greed and Pass buttons on roll rows. Turn this off for a results-only row, where you roll with Blizzard's own window and RPGLootFeed just shows what happened. In that case Blizzard's window is never hidden for those rows, even if [Hide Blizzard Loot Roll Windows] is on.
* **Roll Button Size**, **Roll Button Spacing** and **Roll Button Padding**: How big the buttons are, the gap between them, and the distance from the right edge of the row.

### Roll Results

* **Results Display Time**: How many seconds a finished roll stays in the feed.
* **Show Waiting Count**: While a roll is open, shows how many players haven't rolled yet. Needs secondary row text turned on.
* **Show Current Leader**: While a roll is open, shows who is currently leading it.
* **Show Roll Numbers**: Shows the numbers in results, like `(Greed, 55)`.
* **Compact Winners**: Shows a winner as the name, an icon for the roll type and the number, like `Bob [dice icon] 55`, instead of `Bob won (Need, 55)`. Off by default.
* **Class Colored Names**: Colors player names in results by their class.
* **Win Color** and **Muted Color**: The colors for your own wins and winning rolls, and for passes and rolls that didn't win.

### Roll Display

* **Show Countdown Bar**: Shows the countdown bar on a roll while it is still open.
* **Show Roll Details Tooltip**: Shows everyone's rolls when you hover a roll row.
* **Condense Roll Tooltip**: On by default. In a big group the full list is huge, so the tooltip lists every Need roll in full and shows only a count for Greed, Transmog, Disenchant and Pass (like `Greed (8)`), plus your own choice. If nobody rolled Need, the Greed group is listed in full once the roll is decided. Turn this off to list every roll.

## Where Results Show

If [secondary row text] is turned on for the frame, roll results (the winner, who is leading, or "All passed") are shown on the secondary line, after "Waiting on N players" while the roll is still open. Your own choice stays on the primary line. If secondary row text is off, everything is shown on the right side of the primary line.

## Rolling Somewhere Else

You can still roll through Blizzard's own window, a macro, or anywhere else. RPGLootFeed notices, takes the buttons off the row, and shows your choice.

## Interactions

Whether the roll buttons can be clicked at all is controlled by **Roll Buttons** on the [Interactions] page (or a frame's own interaction override).

[Hide Blizzard Loot Roll Windows]: ./BlizzardOverrides#group-loot
[secondary row text]: ./Home#terminology---anatomy-of-the-loot-feeds
[Interactions]: ./GeneralFeatures#interactions
