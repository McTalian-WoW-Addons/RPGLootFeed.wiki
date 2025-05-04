# Welcome to the RPGLootFeed wiki!

<a href="./Home"><img src="./RPGLootFeed_logo.png" alt="A seemingly magical wooden chest with the lid half open has glowing contents inside" width="400"/></a>

Thank you for checking out RPGLootFeed! Feel free to join the [Discord](https://discord.gg/czRYVWhe33) to ask questions, report bugs, or just chat the author or other users. You can also report bugs or request features on the [GitHub Issues page](https://github.com/Mctalian/RPGLootFeed/issues/new/choose).

This wiki includes information about the various features of RPGLootFeed and how you can configure the addon to meet your needs.

## Installation

Download RPGLootFeed from your favorite addon distribution site (if I'm missing one, please let me know!), or directly from GitHub. Once you've downloaded the zip archive, RPGLootFeed can be installed like any other addon by extracting the zip file into your WoW addons folder, or by using an addon client like CurseForge, WowUp, etc. Reach out to me on Discord if you're having trouble installing addons and I will do my best to help you.

### Recommended Additional AddOns

RPGLootFeed focuses on displaying your loot in a customizable way. With it, you no longer need your loot to show up in the default loot window. [Speedy AutoLoot](https://www.curseforge.com/wow/addons/speedyautoloot) allows you to loot items faster and more efficiently by bypassing the default loot window when you have auto-loot enabled. It is _highly recommended_ to use this addon, or another addon that bypasses the default loot window, in conjunction with RPGLootFeed for the smoothest experience.

If you'd like the game's default XP Gain text to stop showing in the middle of the screen for your leveling characters, you will need a combat text replacement addon. This text is not adjustable by addons without completely hiding all combat text on the screen using hidden or intentionally blank font faces. (I don't have a recommendation in this category, yet.)

## Terminology - Anatomy of the Loot Feed(s)



## Loot Feeds

RPGLootFeed doesn't just show you the items you looted! It supports multiple "data feeds" along with many customization options for each one.

- [Item Loot] - All actual "items" that you loot: equippable items, consumables, crafting reagents, etc.
- [Currency Loot] (Retail only, > Shadowlands) - Valorstones, expansion/patch-specific upgrade crests, profession specialization points, etc.
- [Money Loot] - Gold, silver, and copper gained (or lost).
- [Experience Gains] - XP gained from killing mobs, completing quests, etc.
- [Faction Reputation] - Reputation gained with factions including "Major Factions", "Paragon Factions", and Delve Companion Experience.
- [Profession Skill Gains] - When your skill in mining, fishing, enchanting, etc. increases.
- [Party/Group Loot] - Items that are looted by other players in your party or raid group.
- [Travel Points] (Retail only) - The Trading Post "Traveler's Journey" points that are earned by completing activities each month.

## Positioning, Sizing, and Styling

Currently there are two configurable "feed" frames/windows: The "Main Feed" and the "Party Feed" (if enabled, see [Party/Group Loot] for more details). Each frame can be positioned, sized, and styled independently.

[Positioning] can be set using numeric values and relative anchors, or by dragging the frame when the RPGLootFeed Options Window is showing (`/rlf`) or "Edit Mode" is enabled/active.

[Sizing] of each frame/window itself is determined by the number of rows and the height and padding (more like "margins" if you're familiar with CSS/HTML styling) of each row and the feed width.

[Styling] includes font customization, background colors, borders, and more.

## Loot History

While there is a [Loot History] feature in RPGLootFeed, having a chat tab for loot can be enough for some players. If you prefer to see the loot history in the RPGLootFeed style, though, you can enable the Loot History feature in the settings.

[Item Loot]: ./LootFeeds/ItemLoot
[Currency Loot]: ./LootFeeds/CurrencyLoot
[Money Loot]: ./LootFeeds/MoneyLoot
[Experience Gains]: ./LootFeeds/ExperienceGains
[Faction Reputation]: ./LootFeeds/FactionReputation
[Profession Skill Gains]: ./LootFeeds/ProfessionSkillGains
[Party/Group Loot]: ./LootFeeds/PartyGroupLoot
[Travel Points]: ./LootFeeds/TravelPoints
[Positioning]: ./Visual/Positioning
[Sizing]: ./Visual/Sizing
[Styling]: ./Visual/Styling
[Loot History]: ./GeneralFeatures/LootHistory

