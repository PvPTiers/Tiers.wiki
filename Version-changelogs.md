# Tiers version changelogs

To better acknowledge in-depth changes, see [invividual commits](https://github.com/Flavio6561/Tiers/commits/master/)

#### Version 0.1.0:
> - Initial version

#### Version 0.2.0:
> - Performance improvment: nametag building is only done if the player nametag changes
> - Modified mod icon
> - Modified pack icon

#### Version 0.2.1:
> - Fixed nametag bug: now text from other mods (as Totem Counter) will be appended and not ignored

#### Version 0.2.2:
> - Small fixes and improvments: added Middle East region, added screen scaling and moving related to the window scale (to improve), fixed showing retired tiers as peaks in result screen

#### Version 0.2.3 (unreleased):
> - Added branches to the repository and updated the namescheme to: version_'minecraft version range'

#### Version 0.3.0:
> - Added the option to modify all sorts of -text- colors with the texturepack

#### Version 0.3.1:
> - Fixed crash with not-standard player names
> - Modified MCTIERSIO's vanilla to "crystal"
> - Added DeBuff for SUBTIERSNET
> - Removed Iron Pot for SUBTIERSNET

#### Version 0.3.2:
> - Fixed crashes with old config files
> - Added 'Classic' styled texture pack
> - Re-ported for 1.20.1 / 1.20.4

#### Version 0.3.3:
> - Updated dependecies
> - Fixed crashes under certain conditions
> - Fixed requesting / fetching issues. Now players will be queued and timeouted a certain amount of times before being categorized as 'Timeouted' or 'Not Found'

#### Version 0.3.4:
> - Added keybinds to cycle between right and left selected gamemodes

#### Version 0.3.5 and 0.3.3.1_1.19-1.19.4:
> - Modified Mojang API from "https://api.mojang.com/users/profiles/minecraft/<player name>" to "https://api.minecraftservices.com/minecraft/profile/lookup/name/<player name>", because of an API 403 error ([Mojang API wiki](https://minecraft.wiki/w/Mojang_API) - [Mojira issue](https://bugs.mojang.com/browse/WEB/issues/WEB-7591))

#### Version 0.4.0:
> - Fixed all API issues
> - Modified PlayerSearchResultScreen to fit smaller GUI scales (to improve)
> - Added real and config-matching nametag on top of PlayerSearchResultScreen
> - Added player and nametag preview in ConfigScreen
> - Modified ConfigScreen options, buttons and layouts
> - Added auto-detect kit feature. Press a keybind to detect the current kit and set that as the active gamemode
> - Added custom UserAgent
> - Added "config" and "toggle" suggestions to the /tiers command
> - Code clarity improvments
> - Changed cache path to ".minecraft/cache/Tiers/"
> - Now /tiers suggests player names without case-sentisitive input

#### Version 0.4.1:
> - Removed autokit feature chat warning
> - Fixed subtiers minecart detecting
> - Introduced anonymous user agent -> modify anonymousUserAgent from false to true in .minecraft/config/Tiers.json
> - README changes
> - Updated dependencies
> - Now player images will be only downloaded on explicit /tiers requests
> - Dropped 1.21.5 support (No active user request and would require another separate version)

#### Version 0.4.2:
> - Updated dependencies
> - Updated mctiers.io url to pvptiers.com 
> - Removed user agent from tierlist requests: pvptiers is blocking Tiers requests, this is a temporary fix
> - Lowered user agent verbosity

#### Version 0.5.0:
> - Updated dependencies
> - Full PvPTiers rebranding
> - Player skin image rendering issue fixed
> - Texture pack changes: now there are 3 packs with different styles
> - Now if a player is not in the same world, the nametag won't remember colors / extra server stuff
> - Small fixes / improvements


#### Version 0.6.0:
> - Updated dependencies
> - Added the ability to change icons and colors directly in the config menu
> - Changed the way you change right and left providers
> - Now cycle buttons will dissappear if nothing is on that side
> - Added "Update" button in the player search result screen
> - Added a waring toast when the player name has been changed recently and Tiers displays old tiers
> - Added keybind to open the nearest player profile
> - Fixed a bug where invalid names would still open the search result screen for some frames
> - Now the config screen and player search result screen look good on high gui scale
> - Small fixes / improvements

#### Version 0.6.1:
> - Removed the anonymous user agent
> - Added auto kit detect feature
> - Changed position of the cycle profile button in the config screen
> - Changed default player profile to ItzRealMe (with "made up" tiers to better showcase the colors)
> - Now < 1.21.1 lunar versions display properly the nametag
> - Small fixes / improvements

#### Version 0.6.2:
> - Added 1.21.9 and 1.21.10 support
> - Updated dependencies
> - Now /tiers toggles the mod properly again (shows message)
> - Remove accidental debug log at launch

#### Version 0.6.3:
> - Updated dependencies
> - Added toggle tab feature: now you can see people's tiers on the tab screen
> - Added support for non-vanilla nametags: now Tiers works properly in servers like pvpclub and stray

#### Version 0.6.4:
> - Added 1.21.11 support. 1.20.1 and 1.20.3-1.20.4 are now discontinued. Updates will be only released for bugfixes
> - Updated dependencies
> - Tiers on tab is now on by default
> - Improved bug status (Tiers rendering tiers info on Text (floating server leaderboard for ex.) with multiple player names) (still to be fixed)
> - You can now reload your own profile if it did not load correctly on launch. (by clicking the error button on the config screen)
> - Modified "/tiers config" and "/tiers toggle" to "/tiers -config" and "/tiers -toggle"
> - Added "/tiers -clear" to clear player cache
> - Added "/tiers -help" to display info help and copy into the clipboard useful debug information

#### Version 0.7.0:
> - Added tiers in chat feature
> - Modified config screen buttons for various toggles
> - Now Tiers displays properly tiers without having to /tiers the player
> - Updated dependencies
> - From now on, releases will be version-independent. No more version ranges
> - Implemented Modrinth auto-publish with gradle
> - Renamed some settings and added a banner to let know about the version upgrade with some possibile config changes on first launch

#### Version 0.7.1:
> - In singleplayer players don't have double tiers anymore (changed the approach of modifying nametags)
> - Added some improvements to config upgrade from <=0.6.4
> - Switched to mctiers.com's V2 API

#### Version 0.7.2:
> - Fixed crash on start caused by having Turkish as global language
> - Renamed SUBTIERS_DIAMOND_SURVIVAL to SUBTIERS_DIAMOND_VANILLA
> - Fixed a bug where in some non-vanilla servers clients would crash due to 0.7.1 "new" nametag mixins
> - Updated dependencies

#### Version 0.7.3:
> - Fixed icons colors in chat: now they're not tinted if nearby Text is
> - Fixed out of memory error caused by a bug that made nametags bigger and bigger (full of " ") with time
> - Improved performance with the autokit detect feature
> - Improved performance when having the tablist open
> - Added a proper debug tool. "/tiers -debug" to create a debug report
> - Updated dependencies

#### Version 0.7.4+26.1+alpha:
> - Added -some- features coming in 0.8.0
> - Removed yarn mappings
> - Updated dependencies

#### Version 0.8.0:
> - Updated dependencies
> - Optimized various performance aspects
> - Added a profile recover system: if servers are down, Tiers will try, when the outage is gone, to automatically re-search previously failed requests. This should prevent any kind of bad cached players (no tiers are shown because joined world when services were down)
> - You can now request real-time tierlist profile updates (especially from PvPTiers) with the new 3 update buttons in the player search result screen
> - Added a new report button showing in the player search result screen in case of an API issue
> - added "/tiers -status": see requests stats
> - Now all tiers show properly under certain conditions

#### Version 0.8.1:
> - Removed MCTIERS and SUBTIERS. This is due to the recent MCTIERS situation. SUBTIERS will probably be re-added in a future update with tierlists such as the Italian Official Tierlist
> - Updated dependencies
> - Added NameMC button on the bottom right corner of the player search result screen

#### Version 0.8.2:
> - 26.2 support
> - Updated dependencies
> - Removed the disable PvPTiers display button, as for now the mod only supports PvPTiers

#### Version 0.8.3:
> - Updated dependencies
> - [#26](https://github.com/PvPTiers/Tiers/pull/26) merge. 26.2 shuts down properly: recovery threads are now daemon threads

#### Version 0.8.4:
> - Updated dependencies
> - Applied Modrinth Safety Change Request: src/client/java/com/tiers/TiersClient.java:430
> - Now opening your player search result screen loads the player skin correctly

#### Version 0.9.0:
> - Updated dependencies
> - 26.3 support
> - Multiple bug fixes
> - Config screen restyle with new icons
> - New reset settings button in config screen (and "/tiers -reset" command)
> - Added region display next to the tier
> - Added peak tiers (to show what rank a player peaked in the specified gamemode)

#### Version 0.9.1:
> - Updated dependencies
> - Added mctiers (with .net instead of .com) and subtiers support back
> - Improved error logs and fixed flooding
> - Added Discord profile button in player search result screen (taken from mctiers api)
> - Improved retry strategies when mctiers, pvptiers or subtiers are down

#### Version 0.9.2:
> - 26.4 (snapshot-10) support
> - Updated dependencies
> - Added better command suggestion when typing "-"
> - Separated "/tiers -help" and "/tiers -debug" into 2 different commands (instead of doing the same thing)

#### Version 0.9.3:
> - 26.4 & 26.4.1 support
> - Updated dependencies
> - Discord profile icon also appears with Subtiers profile available (instead of only MCTiers)
> - Adapted to new Subtiers bulk API
> - Now "/tiers ..." player suggestions do not contain duplicates
> - Dropped support for 1.21.10 and under. < 5% of all downloads