#### Table of contents

[Names](#names)  
[Properties](#properties)  
[Rating](#rating)  
[Lockouts](#lockouts)  
[Members](#members)  
[Raids](#raids)  
[Dungeons](#dungeons)  
[Premade Regions](#premade-regions)  
[Raider.IO](#raiderio)  
[Internals](#internals)  

#### Names

| Keyword        | Type    | Description  | Example |
|----------------|---------|--------------|---------|
| `activityname` | string  | Name of the activity (lowercased)                                                 | `activityname:find("arcway") ~= nil` |
| `voicechat`    | string  | Name of the voice chat technology used. Also see the voice keyword.               | `voicechat:find("discord") ~= nil`   |
| `leader`       | string  | Name of the leader of the group (lowercased). This value is empty for new groups. | `leader:find("arthas") ~= nil`       |

#### Properties

| Keyword         | Type    | Description | Example |
|-----------------|---------|-------------|---------|
| `age`           | integer | Age of the group listing in minutes, rounded to the next smaller integer (floored)                         | `age <= 5`              |
| `ilvl`          | integer | Required minimum item level as specified by the group leader                                               | `ilvl >= 370`           |
| `myilvl`        | integer | My current item level                                                                                      | `ilvl >= (myilvl - 10)` |
| `suggestedilvl` | integer | Suggested item level for this activity as specified by Blizzard                                            | `suggestedilvl >= 400`  |
| `minlvl`        | integer | Minimum character level (not item level) needed for this activity as specified by Blizzard                 | `minlvl >= 110`         |
| `hlvl`          | integer | Required minimum honor level as specified by the group leader                                              | `hlvl == 0`             |
| `myrealm`       | boolean | True if the leader of the group is from my realm. Does not work for new groups.                            | `mythic`                |
| `voice`         | boolean | True if the group has voice chat, i.e. the voice chat string is not empty. Also see the voicechat keyword. | `voice`                 |
| `autoinv`       | boolean | True if the group automatically accepts invites.                                                           | `autoinv`               |
| `declined`      | boolean | True if the group declined you previously.                                                                 | `not declined`          |
| `partyfit`      | boolean | True if there are spots in the group for all of your party member roles. Also works if you are alone.      | `partyfit`              |
| `warmode`       | boolean | True if the dungeon leader has warmode enabled.                                                            | `not warmode`           |


#### Rating

| Keyword       | Type    | Description                                   |
|---------------|---------|-----------------------------------------------|
| `mprating`    | integer | overall mythic+ dungeon rating                |
| `mpmaprating` | integer | rating for the current dungeon                |
| `mpmapname`   | string  | name of the current dungeon                   |
| `mpmapmaxkey` | integer | highest level done in the current dungeon     |
| `mpmapintime` | boolean | if current dungeon was completed successfully |


#### Lockouts

| Keyword          | Type    | Description  | Example |
|------------------|---------|--------------|---------|
| `defeated`       | integer | Number of defeated raid bosses (works only for raid listings)                                                                                                                                                     | `defeated == 0`         |
| `noid`           | boolean | True if you don't have a lockout on this activity (killed no bosses, did not complete the dungeon). Also see fullid, partialid.                                                                                   | `noid`                  |
| `partialid`      | boolean | True if you have a partial (or full) lockout on this activity (cleared at least some bosses). Also see fullid, noid.                                                                                              | `partialid`             |
| `fullid`         | boolean | True if you have a full lockout on this activity (cleared all bosses). Also see partialid, noid.                                                                                                                  | `fullid`                |
| `matchingid`     | boolean | True if the group has defeated exactly the same bosses as you.                                                                                                                                                    | `matchingid`            |
| `boss`           | table   | A table that maps the localized boss name to a bool (true if encounter has been completed, false otherwise). This matches exactly the red colored encounter names in the group tooltip.                           | `not boss["wrathion"]` for groups where Wrathion is not yet defeated (using an English client) or e.g. `boss["Il'gynoth, die Wiedergeborene Verderbnis"]` for groups where Il'gynoth is down (using a German client). Make sure you use straight quotation marks, not the curly ones from Word. You may type the name all-lowercase or exactly like in the group tooltip. |
| `bossesmatching` | integer | The number of matching defeated bosses. Example: you defeated A,B,C. The group defeated A,C,D. Then bossesmatching is 2 because you both killed A and C.                                                          | `bossesmatching >= 3`   |
| `bossesahead`    | integer | The number of bosses which the group has defeated, but you don't. Example: you defeated A,B. The group defeated A,B,C. Then bossesahead is 1 because the group killed C (is one boss ahead of you).               | `bossesahead < 1`       |
| `bossesbehind`   | integer | The number of bosses which you have defeated, but not the group. Example: you defeated A,B,C. The group defeated A,C. Then bossesbehind is 1 because you killed C, but not the group (it is one boss behind you). | `bossesbehind < 1`      |

#### Members

| Keyword                          | Type    | Description                                                                                                                                  | Example              |
|----------------------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------|----------------------|
| `members`                        | integer | Current number of group members                                                                                                              | `members >= 2`       |
| `friends`                        | integer | Current number of Battle.net friends, character friends and guild mates in the group                                                         | `friends > 0`        |
| `tanks`                          | integer | Current number of tanks in the group                                                                                                         | `tanks == 0`         |
| `heals`                          | integer | Current number of heals in the group                                                                                                         | `heals >= 1`         |
| `dps`                            | integer | Current number of damage dealers in the group                                                                                                | `dps < 3`            |
| `melees`                         | integer | Number of possible melee DPS players in the group                                                                                            | `melees < 3`         |
| `melees_strict`                  | integer | Number of melee DPS players in the group, exlcuding hunters, druids and shamans as it is not possible to detect if they are ranged or melee  | `melees_strict < 3`  |
| `ranged`                         | integer | Number of possible ranged DPS players in the group                                                                                           | `ranged < 3`         |
| `ranged_strict`                  | integer | Number of ranged DPS players in the group, exlcuding hunters, druids and shamans as it is not possible to detect if they are ranged or melee | `ranged_strict < 3`  |
| `plate`                          | integer | Number of players with plate armor in the group                                                                                              | `plate < 3`          |
| `mail`                           | integer | Number of players with mail armor in the group                                                                                               | `mail < 3`           |
| `leather`                        | integer | Number of players with leather armor in the group                                                                                            | `leather == 1`       |
| `cloth`                          | integer | Number of players with cloth armor in the group                                                                                              | `cloth >= 2`         |
| `maxplayers`                     | integer | Maximum number of players that can be in a group or raid for this activity as specified by Blizzard                                          | `maxplayers == 40`   |
| `deathknights`                   | integer | Current number of deathknights in the group                                                                                                  | `deathknights == 0`  |
| `demonhunters`                   | integer | Current number of demonhunters in the group                                                                                                  | `demonhunters == 0`  |
| `druids`                         | integer | Current number of druids in the group                                                                                                        | `druids == 0`        |
| `hunters`                        | integer | Current number of hunters in the group                                                                                                       | `hunters == 0`       |
| `mages`                          | integer | Current number of mages in the group                                                                                                         | `mages == 0`         |
| `monks`                          | integer | Current number of monks in the group                                                                                                         | `monks == 0`         |
| `paladins`                       | integer | Current number of paladins in the group                                                                                                      | `paladins == 0`      |
| `priests`                        | integer | Current number of priests in the group                                                                                                       | `priests == 0`       |
| `rogues`                         | integer | Current number of rogues in the group                                                                                                        | `rogues == 0`        |
| `shamans`                        | integer | Current number of shamans in the group                                                                                                       | `shamans == 0`       |
| `warlocks`                       | integer | Current number of warlocks in the group                                                                                                      | `warlocks == 0`      |
| `warriors`                       | integer | Current number of warriors in the group                                                                                                      | `warriors == 0`      |
| `paladin_dps or dps_paladins`    | integer | Current number of paladins with damage dealer role in the group. Also works for all other classes.                                           | `dps_paladins == 0`  |
| `paladin_heals or heal_paladins` | integer | Current number of paladins with healer role in the group. Also works for all other classes.                                                  | `paladin_heals == 0` |
| `paladin_tanks or tank_paladins` | integer | Current number of paladins with protection role in the group. Also works for all other classes.                                              | `paladin_tanks == 0` |

#### Difficulty

| Keyword        | Type    | Description                                     |
|----------------|---------|-------------------------------------------------|
| `normal`       | boolean | True if the activity is a normal activity       |
| `heroic`       | boolean | True if the activity is a heroic activity       |
| `mythic`       | boolean | True if the activity is a mythic activity       |
| `mythicplus`   | boolean | True if the activity is a mythicplus activity   |
| `arena2v2`     | boolean | True if the activity is a 2v2 arena or skirmish |
| `arena3v3`     | boolean | True if the activity is a 3v3 arena or skirmish |

#### Raids

| Keyword        | Type    | Description                                                   |
|----------------|---------|---------------------------------------------------------------|
| `hm`           | boolean | True if the activity is the Highmaul raid                     |
| `brf`          | boolean | True if the activity is the Blackrock Foundry raid            |
| `hfc`          | boolean | True if the activity is the Hellfire Citadel raid             |
| `en`           | boolean | True if the activity is The Emerald Nightmare raid            |
| `nh`           | boolean | True if the activity is The Nighthold raid                    |
| `tov`          | boolean | True if the activity is the Trial of Valor raid               |
| `tosg`         | boolean | True if the activity is the Tomb of Sargeras raid (was `tos`) |
| `atbt`         | boolean | True if the activity is the Antorus, the Burning Throne raid  |
| `uldir`        | boolean | True if the activity is the Uldir raid                        |
| `bod`/`daz`    | boolean | True if the activity is the Battle of Dazar'alor raid         |
| `cs`/`cru`     | boolean | True if the activity is the Crucible of Storms raid           |
| `ete`/`tep`    | boolean | True if the activity is the Eternal Palace raid               |
| `nya`/`ny`     | boolean | True if the activity is the Ny'alotha, the Waking City raid   |
| `cn`           | boolean | True if the activity is the Castle Nathria raid               |
| `sod`          | boolean | True if the activity is the Sanctum of Domination raid        |

#### Dungeons

| Keyword        | Type    | Description                                                             |
|----------------|---------|-------------------------------------------------------------------------|
| `ad`           | boolean | True if the activity is the Atal'Dazar dungeon                          |
| `fh`           | boolean | True if the activity is the Freehold dungeon                            |
| `kr`           | boolean | True if the activity is the Kings' Rest dungeon                         |
| `sob`, `siege` | boolean | True if the activity is the Siege of Boralus dungeon                    |
| `sots`         | boolean | True if the activity is the Shrine of the Storm dungeon                 |
| `td`           | boolean | True if the activity is the Tol Dagor dungeon                           |
| `tml`, `ml`    | boolean | True if the activity is the The MOTHERLODE dungeon                      |
| `tos`, `tosl`  | boolean | True if the activity is the Temple of Sethraliss dungeon                |
| `tur`, `undr`  | boolean | True if the activity is the The Underrot dungeon                        |
| `wm`           | boolean | True if the activity is the Waycrest Manor dungeon                      |
| `opm`          | boolean | True if the activity is the Operation: Mechagon dungeon                 |
| `opmj`, `yard` | boolean | True if the activity is the Operation: Mechagon - Junkyard dungeon      |
| `opmw`, `work` | boolean | True if the activity is the Operation: Mechagon - Workshop dungeon      |
| `pf`           | boolean | True if the activity is the Plaguefall dungeon                          |
| `dos`          | boolean | True if the activity is the De Other Side dungeon                       |
| `hoa`          | boolean | True if the activity is the Halls of Atonement dungeon                  |
| `mots`         | boolean | True if the activity is the Mists of Tirna Scithe dungeon               |
| `sd`           | boolean | True if the activity is the Sanguine Depths dungeon                     |
| `soa`          | boolean | True if the activity is the Spires of Ascension dungeon                 |
| `nw`           | boolean | True if the activity is the The Necrotic Wake dungeon                   |
| `top`          | boolean | True if the activity is the Theater of Pain dungeon                     |
| `taz`, `taza`, `ttvm` | boolean | True if the activity is the Tazavesh, the Veiled Market dungeon. |

#### [Premade Regions](https://github.com/0xbs/premade-regions)

| Keyword        | Type    | Description                                                                         |
|----------------|---------|-------------------------------------------------------------------------------------|
| `oce`          | boolean | True if the datacenter region of the group leader is Oceanic (Sydney)               |
| `chi`          | boolean | True if the datacenter region of the group leader is Chicago                        |
| `la`           | boolean | True if the datacenter region of the group leader is Los Angeles                    |
| `mex`          | boolean | True if the region of the group leader is Mexico                                    |
| `bzl`          | boolean | True if the region of the group leader is Brazil                                    |
| `region`       | string  | Region code of the group leader, use with e.g. `(region == nil or region == "mex")` |

#### Raider.IO

| Keyword             | Type    | Description  | Example |
|---------------------|---------|--------------|---------|
| `hasrio`            | boolean | True if the group leader has a raider.io profile                                                                                    | `hasrio`                                                                                          |
| `norio`             | boolean | True if the the group leader does not have a raider.io profile                                                                      | `( norio or rio > 500 )`                                                                          |
| `rio`               | integer | Raider.io ranking of the group leader                                                                                               | `rio > 500`                                                                                       |
| `rioprev`           | integer | Raider.io ranking in previous season                                                                                                | `rioprev > 500`                                                                                   |
| `riomain`           | integer | Raider.io ranking of main character                                                                                                 | `riomain > 500`                                                                                   |
| `rioprevmain`       | integer | Raider.io ranking of main character in previous season                                                                              | `rioprevmain > 500`                                                                               |
| `riokey5plus`       | integer | Number of dungeons the group leader completed with keystone of level 5 or higher                                                    | `riokey5plus >= 5`                                                                                |
| `riokey10plus`      | integer | Number of dungeons the group leader completed with keystone of level 10 or higher                                                   | `riokey10plus >= 5`                                                                               |
| `riokey15plus`      | integer | Number of dungeons the group leader completed with keystone of level 15 or higher                                                   | `riokey15plus >= 5`                                                                               |
| `riokey20plus`      | integer | Number of dungeons the group leader completed with keystone of level 20 or higher                                                   | `riokey20plus >= 5`                                                                               |
| `riokeymax`         | integer | The maximum keystone level the group leader completed                                                                               | `riokeymax >= 10`                                                                                 |
| `rionormalprogress` | integer | The number of bosses killed in the current raid on normal difficulty (e.g. 2 means any two bosses killed)                           | `rionormalprogress > 0`                                                                           |
| `rioheroicprogress` | integer | The number of bosses killed in the current raid on heroic difficulty (e.g. 2 means any two bosses killed)                           | `rioheroicprogress > 0`                                                                           |
| `riomythicprogress` | integer | The number of bosses killed in the current raid on mythic difficulty (e.g. 2 means any two bosses killed)                           | `riomythicprogress > 0`                                                                           |
| `riomainprogress`   | integer | The maximum number of bosses killed in the current raid on any difficulty with the main character (i.e. you are looking at a twink) | `riomainprogress > 0`                                                                             |
| `rionormalkills`    | table   | A table that contains the number of kills for each boss on normal difficulty                                                        | `rionormalkills[1] > 0` means first boss killed at least once                                     |
| `rioheroickills`    | table   | A table that contains the number of kills for each boss on heroic difficulty                                                        | `rioheroickills[8] > 0` means 8th boss killed at least once                                       |
| `riomythickills`    | table   | A table that contains the number of kills for each boss on mythic difficulty                                                        | `riomythickills[3] > 0` means third boss killed at least once                                     |
| `rioraidbosscount`  | integer | Number of bosses in the current raid                                                                                                | `rionormalkills[rioraidbosscount] > 0` means last boss in the raid killed at least once on normal |

#### Internals

| Keyword        | Type    | Description                              |
|----------------|---------|------------------------------------------|
| `activity`     | integer | Internal activity ID as used by Blizzard |
| `categoryid`   | integer | Internal category ID as used by Blizzard |
| `groupid`      | integer | Internal group ID as used by Blizzard    |
| `questid`      | integer | Internal quest ID as used by Blizzard    |
