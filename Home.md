Welcome to the Premade Groups Filter Wiki!

* :question: [[Frequently Asked Questions|FAQ]]
* :bookmark_tabs: [[Full list of keywords|Keywords]]
* :bulb: [[Examples|Examples]]
* :dizzy_face: [[Troubleshooting|Troubleshooting]]

## Change Log

**Version 7.4.x**
* Add option to show the group age next to the playstyle

**Version 7.3.x**
* Improvements to avoid tainting issues
* Fix Parhelion Plaza not being detected as bountiful
* Fix playstyle search expressions
* Improved traditional Chinese translation
* Fix RaiderIO showing VS/DR/MQD as one single raid progress

**Version 7.2.x**
* Midnight updates

**Version 7.1.x**
* Add new option to make list entries more compact (hide the playstyle)
* Rename playstyle keywords to learning, relaxed, competitive, carry

**Version 7.0.x**
* Support for Midnight
* Add support for Devourer Demonhunters

**Version 6.13.x**
* Add keywords eng, ger, fra, ita, spa, por, rus to filter for realm languages on EU realms

**Version 6.12.x**
* Update TOC

**Version 6.11.x**
* Update raid and dungeon list for Legion Remix and Midnight
* Remove fix for report advertisement

**Version 6.10.x**
* Update TOC

**Version 6.9.x**
* New delve filtering panel
* New keyword `hasleaver`
* New buttons to select all or none of the checkboxes

**Version 6.8.x**
* Preparation for TWW Season 3
* Support Mists of Pandaria and drop support for Cataclysm

**Version 6.7.x**
* Update locales
* Fix Dragon Soul filter not working

**Version 6.6.x**
* Preparation for patch 11.1.0
* Update rio keywords

**Version 6.5.x**
* New option to apply to groups continuously by automatically canceling the oldest application
* Fixes for changes in patch 11.0.7
* Fix matchingid for Nerub-ar Palace
* Update locales

**Version 6.4.x**
* Update locales

**Version 6.3.x**
* Remove fix for GetPlaystyleString and the corresponding chat message

**Version 6.2.x**
* Add option that allows to apply to declined groups
* Improve options panel with section headers and screenshots
* Fix hard declined groups being shown in yellow instead of red

**Version 6.1.x**
* Replace `blfit` and `brfit` checkboxes with a new `not declined` checkbox
* Change meaning of `declined` to `(softdeclined or harddeclined)`
* Fix text size of dungeon expression box

**Version 6.0.x**
* Add option to show specialization icons instead of class colors for dungeon groups
* Add option to show a crown above the leader for dungeon groups
* Add option to show a role icon for each empty slot for dungeon groups
* Replace reset button with an icon
* Add shortcut button to options panel
* Update translations

**Version 5.8.x**
* Update for The War Within raids, dungeons and M+ season
* Fix raids in Wrath version
* Update Italian translation

**Version 5.7.x**
* Support Pandaria Remix
* Add keywords for old raids

**Version 5.6.x**
* Make use of new advanced filters to get more relevant results
* Restore group age in tooltip
* Remove options for class circle, class bars and leader crown as they use a different order than the new UI
* Remove single dungeon warning, as it is now possible to search for a single dungeon and get relevant results
* Remove duplicate spec enumeration in group tooltip
* Fixes for Cata game version
* Improve sorting of applications, keeping them in a stable order on top

**Version 5.5.x**
* Support for Cata game version

**Version 5.4.x**
* Dragonflight Season 4
* Add italian translation from Grifo92

**Version 5.3.x**
* Support for specializations with keywords `<spec>_<class>s == 0` like `arms_warriors <= 2`
* Short keywords `augs` for `augmentation_evokers` and `discs` for `discipline_priests`, use with e.g. `augs == 0`

**Version 5.2.x**
* Add `uld` for Ulduar
* Add tier token filter
* Bumped TOC for 10.2.5

**Version 5.1.x**
* Strip DOTI prefix
* Add keywords for wrath raids
* Fix inconsistent results when sorting by multiple keywords

**Version 5.0.x**
* Supports Wrath and Retail game versions
* Refactored and rewritten a lot of code
* New default 'role' panel shown on quests or custom premade groups
* Automatically adapts to the current M+ season
* Bumped TOC for 10.2.0

<details>
<summary>Version 4</summary>

**Version 4.2.x**
* Fix error message on rio*kills
* Keywords rio*progress and rio*kills now always refer to the advertised dungeon
* New dungeon keywords `fall`, `rise`, `eb` and `tott`
* New raid keyword `atdh` for Amirdrassil
* Bumped TOC for 10.1.7

**Version 4.1.x**
* New keyword `doti` for Dawn of the Infinite
* Bumped TOC for 10.1.5

**Version 4.0.x**
* Suitable filter options for the respective premade category
* Dungeons: Checkboxes for current season dungeons
* Dungeons: Partyfit, BL Fit and BR Fit
* Live filtering of search results without refreshing the list
* Update locales

</details>
<details>
<summary>Version 3</summary>

**Version 3.8.0**
* Bumped TOC
* Added keywords asc (Aberrus), vp (Vortex Pinnacle), dfs2
* Added optional second parameter to macro function for sorting expression

**Version 3.7.4**
* Bumped TOC
* Update ruRU

**Version 3.7.3**
* Dialog is now fixated to dungeon finder window if option "Dialog Movable" is disabled
* Group leader is now shown in dungeon tooltips
* Prepared code for Season 2
* Update zhCN

**Version 3.7.2**
* Show class specialization in tooltip of premade dungeon groups
* Show hint and number of results in tooltip of PGF checkbox
* Update ruRU

**Version 3.7.1**
* Added keyword `hasbr` to check if a group has a battle rezz
* Update ruRU

**Version 3.7.0**
* Now shows applications in red if no slots left for role
* Added keyword `mymprating` holding the current player's M+ rating

**Version 3.6.1**
* Updated French, merci Machou !

**Version 3.6.0**
* Added keyword `softdeclined`

**Version 3.5.1**
* Bumped TOC

**Version 3.5.0**
* Add keywords `haslust`/`hasbl`/`hashero` to check if a group has Bloodlust/Heroism or similar (fixes #128)
* Prevent accidental one-click-sign-up when not the leader (fixes #138)
* Redirect report advertisement to the standard report dialog (fixes #95)

**Version 3.4.1 and 3.4.2-beta**
* Fixed possible error when queuing with multiple players (fixes #131 and #135)

**Version 3.4.0**
* Groups you applied to are now sorted to the top by default
* Added [application status keywords](https://github.com/0xbs/premade-groups-filter/wiki/Keywords#application-status) `appstatus`, `pendingstatus`, `appduration`
* Updated translations

**Version 3.3.4**
* Updated translations

**Version 3.3.3**
* New option to skip the sign-up dialog
* Updates for Dragonflight Mythic+ Season 1

**Version 3.3.2**
* Updated translations

**Version 3.3.1**
* Added new option 'Sign Up On Enter' which will focus the application note text box and confirm the application on enter
* Updated translations

**Version 3.3.0**
* Persists the 'note to the group leader' when signing up to different groups (can be disabled in options)
* Updated translations

**Version 3.2.0**
* Added one click sign up to groups (can be disabled in options)
* Role indicators and rating info are now hidden if text is shown
* Custom implementation of StaticPopup to avoid all taints

**Version 3.1.4**
* Added support for the Evoker class

**Version 3.1.4**
* Fixed a potential Lua error when determining the rating color
* Tried to reduce the amount of UI taints via StaticPopups

**Version 3.1.3**
* Updated translations

**Version 3.1.2**
* Updated translations
* Improve styling of colored class bars

**Version 3.1.1**
* Use appropriate colors for PvP rankings

**Version 3.1.0**
* Added account-wide options
* Add class indicators for dungeons groups (see options)
* Add leader indicator (default off, see options)
* Add leader Mythic+ and PvP rating to rated activities
* Updated screenshots

**Version 3.0.1**
* Updated and added translations
* Info button is now clickable and shows a link to the list of keywords

**Version 3.0.0**
* Updated for Dragonflight
* New keywords for Dragonflight dungeons
  * `voti` for *Vault of the Incarnates*
  * [Dragonflight Dungeons](https://github.com/0xbs/premade-groups-filter/wiki/Keywords#dragonflight)
  * [Dragonflight Season 1 Mythic+](https://github.com/0xbs/premade-groups-filter/wiki/Keywords#dragonflight-season-1-mythic)
* Replaced item level with Mythic+ and PVP rating
* Added a confirm dialog when clicking the Reset button
* Improved styling of dialog
  * Removed lock button, window is unlocked by default and can be reset by right-clicking on it

</details>
<details>
<summary>Version 2</summary>

**Version 2.9.2**
* Added new mythic plus dungeons
* Added keywords `gd`, `id`, `lkara`/`lowr`, `ukara`/`uppr`, `sls4` (all season 4 dungeons)

**Version 2.9.1**
* Fixed Raider.IO keywords (by juliana-zh)

**Version 2.9.0**
* New keywords regarding cross faction groups:
  * `horde` if group is a Horde group (leader is Horde)
  * `alliance` if group is an Alliance group (leader is Alliance)
  * `crossfaction` if group allows players from the other faction (only Horde/Alliance checkbox not ticked)

**Version 2.8.5**
* Fixed an issue regarding UI scaling with other addons
* Bumped toc for patch 9.2.5

**Version 2.8.3**
* Fixed an issue where the fix for tainting issues regarding GetPlaystyleString() was sometimes applied before player authentication data was fully available. Also now prints a message when the fix is not applied with hints how to resolve the issue.

**Version 2.8.2**
* Restored auto group text for players that do not have an authenticator attached to their account (fixes #86)

**Version 2.8.1**
* Fixed "attempt to index local 'affixIDs' (a nil value)" which can happen if mythic plus info was not yet loaded from the server (resolves #84)

**Version 2.8.0**
* Implemented keywords for information about the players affix and dungeon ratings:
  * `myaffixrating`: Current player's score of the current affix (tyrannical or fortified) of the listed dungeon. This can be used to e.g. filter all dungeons where you have a rating less than 125 which would be the required affix rating average for the keystone master achievement.
  * `mydungeonrating`: Current player's score of the listed dungeon. This can be used to e.g. filter all dungeons where you have a rating less than 250 which would be the required rating average for the keystone master achievement.
  * `myavgaffixrating`: Mean of current player's score of the current affix (tyrannical or fortified) of all mythic plus dungeons.
  * `mymedianaffixrating`: Median of current player's score of the current affix (tyrannical or fortified) of all mythic plus dungeons.
  * `myavgdungeonrating`: Mean of current player's score of all mythic plus dungeons.
  * `mymediandungeonrating`: Median of current player's score of all mythic plus dungeons.
* Added `myilvlpvp` for current player's PvP item level

**Version 2.7.2**
* Added aliases `strt` and `gmbt`

**Version 2.7.1**
* Fix some locale errors in zhCN
* Added keyword `agesecs` for the group age in seconds (`age` is minutes)

**Version 2.7.0**
* Added keywords `sfo` (Sepulcher of the First Ones), `tazs` (Tazavesh: Streets of Wonder) and `tazg` (Tazavesh: So'leah's Gambit)
* Internal code improvements: Switched from C_LFGList.GetActivityInfo to C_LFGList.GetActivityInfoTable, updated copyright year

**Version 2.6.2**
* Fixed ADDON_ACTION_BLOCKED due to protected function GetPlaystyleString() by overwriting some of Blizzard's functions. This breaks automatic group title generation.

**Version 2.6.1**
* Expert mode now features sorting by multiple arbitrary fields in ascending or descending order
* Info button (help tooltip) is now visible in expert mode as well

**Version 2.5.1**
* Fixed "attempt to compare number with nil" with new keywords, they are now properly initialized
* Added new keywords to help tooltip and removed some less-used ones

**Version 2.5.0**
* New keywords to filter by playstyle/goal:
  * `playstyle` - playstyle enumeration value (1-3)
  * `earnconq` - goal *Earn Conquest*, eq. `playstyle==1`
  * `learning` - goal *Completion/Learning/Progress*, eq. `playstyle==2`
  * `beattimer`/`push` - goal *Beat Timer/Increase Rating*, eq. `playstyle==3`
* New keywords for the group leader's PvP rating info:
  * `pvprating` - PvP rating of group leader
  * `pvptier` - PvP tier enumeration of group leader (0-8)
  * `pvptiername` - translated name of PvP tier
  * `pvpactivityname` - name of current PvP activity

**Version 2.4.0**
* Re-added keywords for legion dungeons because of time walking
* New keywords to filter dungeons and raid by expansion: `wod`, `legion`, `bfa`, `sl`

**Version 2.3.0**
* New boolean keyword `warmode` to check if the group leader has warmode on (true) or off (false)
* New keyword `mprating` for the group leaders overall mythic+ dungeon rating
* New keywords for the group leader's dungeon map score info
  * `mpmaprating` - rating for the dungeon
  * `mpmapname` - name of the dungeon
  * `mpmapmaxkey` - highest level done
  * `mpmapintime` - was completed successfully

**Version 2.2.0**
* Support for Sanctum of Domination (keyword `sod`) and Tazavesh, the Veiled Market (keywords `taz`, `taza`, `ttvm` all work the same)

**Version 2.1.2**
* Dummy release for testing new Github actions workflow to release to CurseForge and now also Wago

**Version 2.1.1**
* Adapted to changes in premade regions addon: removed usp, usm, usc, use and added la and chi instead
* Added synonym mists for mots (Mists of Tirna Scithe)
* Bumped TOC to game version 9.0.5

**Version 2.0.2**
* New keywords `plate`/`mail`/`leather`/`cloth` for number of chars with this armor type in group
* Fixed an issue with the `myrealm` keyword
* Bumped TOC

**Version 2.0.1**
* Update for Shadowlands
* New keywords `pf`/`dos`/`hoa`/`mots`/`sd`/`soa`/`nw`/`top`/`cn`
* Removed old dungeon keywords (BfA keywords still work)
* Fixed LUA error in Raider.IO plugin
* Improved Russian translation

</details>
<details>
<summary>Version 1</summary>

**Version 1.38**
* Compatibility with new Raider.IO interface

**Version 1.37**
* Added Raider.IO dungeon aliases `tos`, `yard` and `work`
* Changed 'Tomb of Sargeras' from `tos` to `tosg`

**Version 1.36**
* Added possibility to comment out lines in the advanced expression box using --
* Made the PGF dialog movable; position can be reset to default position next to LFG list by right-clicking on the Use-PGF checkbox
* Added a check button to toggle the movable mode
* Added buttons for enabled/disabling expert mode which will show only the advanced expression box

**Version 1.35**
* Updated Spanish translation

**Version 1.34**
* Updated translation for Spanish (EU)
* Simplified expression logic in code

**Version 1.33**
* New keyword `boss` (a table) which maps the localized boss name to a bool (true if encounter has been completed, false otherwise). This matches exactly the red colored encounter names in the group tooltip.

**Version 1.32**
* New keywords `nya`/`ny` for Ny’alotha, the Waking City
* New keywords `opmj` and `opmw` for Operation: Mechagon - Junkyard and Workshop

**Version 1.31**
* New keywords `myilvl` and `partyfit` thanks to romdeau23
* New keywords `rionormalprogress`, `rioheroicprogress`, `riomythicprogress`, `riomainprogress`, `rionormalkills`, `rioheroickills`, `riomythickills` and `rioraidbosscount` as requested by eyriewow

**Version 1.30**
* Support for the [Premade Regions addon](https://github.com/0xbs/premade-regions): new keywords `oce`, `usp`, `usm`, `usc`, `use`, `mex`, `bzl` and `region` thanks to rustyb0y

**Version 1.29-beta**
* Fixed #21: Instead of initializing all non-existing keywords to 0, only keywords which are really valid are initialized. This resolves a bug where all groups would match a filter expression when an invalid keywords was used as a boolean value. Because the non-existing keyword was initialized to 0, the filter would return 0 in some cases which evaluates to true in LUA. This fix also re-enables semantic error messages which were previously suppressed because all possible variables were existing.
* Fixed some uninitialized variables

**Version 1.28**
* Included keywords `ete`/`tep` for The Eternal Palace and `opm` for Operation: Mechagon thanks to Rhino
* Updated help tooltip

**Version 1.27**
* New keyword `declined` thanks to cheshire
* Names of groups that declined you are shown in a dark red color thanks to cheshire

**Version 1.26**
* Fixed RaiderIO keywords `rio` and `riomain`, removed `riodps`, `rioheal` and `riotank` and added `rioprev` (last season), `riomainprev` (last season on main char) and `riokey20plus`

**Version 1.25**
* Added keywords `bod`/`daz` for Battle of Dazar'alor and `cs`/`cru` for Crucible of Storms

</details>
