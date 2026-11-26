RPGLootFeed allows you to override or disable various Blizzard UI features that may cause redundant information or unwanted screen clutter.

* **Enable Auto Loot**: This option attempts to set a CVar to enable auto-loot so that new characters will have auto-loot enabled by default.
* **Disable Loot Toasts**: Certain loot events will trigger a toast notification, by default in the bottom center of the screen. This option will disable those notifications.
* **Disable Money Alerts**:  Certain money events will trigger a toast notification, by default in the bottom center of the screen. This option will disable those notifications.
* **Disable Boss Banner Elements**: When defeating a boss, a banner will appear at the top center of the screen. There are various "stages" of this banner and you can disable each of them individually. The options are:
  * **Do not disable BossBanner**: This will keep the default Blizzard UI boss banner enabled.
  * **Disable All BossBanner**: Disables the entire boss banner.
  * **Disable All BossBanner Loot**: Disables all of the loot (keeps the defeated banner).
  * **Only Disable My BossBanner Loot**: Disables only the loot for your character (keeps the defeated banner and group loot).
  * **Disable Party/Raid Loot**: Disables the loot for your party or raid members (keeps the defeated banner and your loot).
* **Chat**: These buttons will disable the chat messages for the various loot events in ALL Chat windows. If you are interested in RPGLootFeed managing a single "Loot" tab for you, please let me know so I can add that feature. The options are:
  * **Disable Loot Chat Messages**: Disables item loot chat messages.
  * **Disable Currency Chat Messages**: Disables currency loot chat messages.
  * **Disable Money Chat Messages**: Disables _most_ Money-related chat messages (some seem to still show and I haven't figured out how to intercept those yet).
  * **Disable Experience Chat Messages**: Disables experience gain chat messages.
  * **Disable Reputation Chat Messages**: Disables reputation gain chat messages.
  * **Disable Skill Chat Messages**: Disables profession skill gain chat messages.

If there are more Blizzard UI features related to loot that you would like to configure, please let me know and I will do my best to add them.

## Group Loot

* **Disable Loot History Auto-Open**: Stops Blizzard's Loot History window from opening by itself when loot drops from a boss. Typing `/loot` still opens it whenever you want.
* **Hide Blizzard Loot Roll Windows**: Hides Blizzard's Need/Greed/Pass windows for rolls RPGLootFeed is showing in the feed. It needs the [Loot Rolls] feature enabled on a frame and row interaction turned on. Any roll the feed doesn't show still gets Blizzard's window, and so does a row with **Show Roll Buttons** turned off (a results-only row), since there would be nothing in the feed to click.

## Blizzard UI Options

<img src="./BlizzardUI_Options.png" alt="A screenshot of RPGLootFeed options for overriding and/or disabling various Blizzard features." width="800"/>

[Loot Rolls]: ./LootRolls
