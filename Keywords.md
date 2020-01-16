|Keyword|Type|Description|Example|
|---|---|---|---|
|**Names**||||
|`activityname`|string|Name of the activity (lowercased), e.g. "The Arcway (Mythic)"|`activityname:find("arcway")`|
|`voicechat`|string|Name of the voice chat technology used. Also see the voice keyword.|`voicechat:find("discord")`|
|`leader`|string|Name of the leader of the group (lowercased). This value is empty for new groups.|`leader:find("arthas")`|
|**Properties**||||
|`age`|integer|Age of the group listing in minutes, rounded to the next smaller integer (floored)|`age <= 5`|
|`ilvl`|integer|Required minimum item level as specified by the group leader|`ilvl >= 370`|
|`myilvl`|integer|My current item level|`ilvl >= (myilvl - 10)`|
|`suggestedilvl`|integer|Suggested item level for this activity as specified by Blizzard|`suggestedilvl >= 400`|
|`minlvl`|integer|Minimum character level (not item level) needed for this activity as specified by Blizzard|`minlvl >= 110`|
|`hlvl`|integer|Required minimum honor level as specified by the group leader|`hlvl == 0`|
|`myrealm`|boolean  |True if the leader of the group is from my realm. Does not work for new groups.|`mythic`|
|`voice`|boolean|True if the group has voice chat, i.e. the voice chat string is not empty. Also see the voicechat keyword.|`voice`|
|`autoinv`|boolean|True if the group automatically accepts invites.|`autoinv`|
|`declined`|boolean|True if the group declined you previously.|`not declined`|
|`partyfit`|boolean|True if there are spots in the group for all of your party member roles. Also works if you are alone.|`partyfit`|
|**Lockouts**||||
|`defeated`|integer|Number of defeated raid bosses (works only for raid listings)|`defeated == 0`|
|`noid`|boolean|True if you don't have a lockout on this activity (killed no bosses, did not complete the dungeon). Also see fullid, partialid.|`noid`|
|`partialid`|boolean|True if you have a partial (or full) lockout on this activity (cleared at least some bosses). Also see fullid, noid.|`partialid`|
|`fullid`|boolean|True if you have a full lockout on this activity (cleared all bosses). Also see partialid, noid.|`fullid`|
|`matchingid`|boolean|True if the group has defeated exactly the same bosses as you.|`matchingid`|
|`bossesmatching`|integer|The number of matching defeated bosses. Example: you defeated A,B,C. The group defeated A,C,D. Then bossesmatching is 2 because you both killed A and C.|`bossesmatching >= 3`|
|`bossesahead`|integer|The number of bosses which the group has defeated, but you don't. Example: you defeated A,B. The group defeated A,B,C. Then bossesahead is 1 because the group killed C (is one boss ahead of you).|`bossesahead < 1`|
|`bossesbehind`|integer|The number of bosses which you have defeated, but not the group. Example: you defeated A,B,C. The group defeated A,C. Then bossesbehind is 1 because you killed C, but not the group (it is one boss behind you).|`bossesbehind < 1`|
|**Members**||||
|`members`|integer|Current number of group members|`members >= 2`|
|`friends`|integer|Current number of Battle.net friends, character friends and guild mates in the group|`friends > 0`|
|`tanks`|integer|Current number of tanks in the group|`tanks == 0`|
|`heals`|integer|Current number of heals in the group|`heals >= 1`|
|`dps`|integer|Current number of damage dealers in the group|`dps < 3`|
|`melees`|integer|Number of possible melee DPS players in the group|`melees < 3`|
|`melees_strict`|integer|Number of melee DPS players in the group, exlcuding hunters, druids and shamans as it is not possible to detect if they are ranged or melee|`melees_strict < 3`|
|`ranged`|integer|Number of possible ranged DPS players in the group|`ranged < 3`|
|`ranged_strict`|integer|Number of ranged DPS players in the group, exlcuding hunters, druids and shamans as it is not possible to detect if they are ranged or melee|`ranged_strict < 3`|
|`maxplayers`|integer|Maximum number of players that can be in a group or raid for this activity as specified by Blizzard|`maxplayers == 40`|
|`deathknights`|integer|Current number of deathknights in the group|`deathknights == 0`|
|`demonhunters`|integer|Current number of demonhunters in the group|`demonhunters == 0`|
|`druids`|integer|Current number of druids in the group|`druids == 0`|
|`hunters`|integer|Current number of hunters in the group|`hunters == 0`|
|`mages`|integer|Current number of mages in the group|`mages == 0`|
|`monks`|integer|Current number of monks in the group|`monks == 0`|
|`paladins`|integer|Current number of paladins in the group|`paladins == 0`|
|`priests`|integer|Current number of priests in the group|`priests == 0`|
|`rogues`|integer|Current number of rogues in the group|`rogues == 0`|
|`shamans`|integer|Current number of shamans in the group|`shamans == 0`|
|`warlocks`|integer|Current number of warlocks in the group|`warlocks == 0`|
|`warriors`|integer|Current number of warriors in the group|`warriors == 0`|
|`paladin_dps or dps_paladins`|integer|Current number of paladins with damage dealer role in the group. Also works for all other classes.|`dps_paladins == 0`|
|`paladin_heals or heal_paladins`|integer|Current number of paladins with healer role in the group. Also works for all other classes.|`paladin_heals == 0`|
|`paladin_tanks or tank_paladins`|integer|Current number of paladins with protection role in the group. Also works for all other classes.|`paladin_tanks == 0`|
|**Difficulty**||||
|`normal`|boolean|True if the activity is a normal activity|`normal`|
|`heroic`|boolean|True if the activity is a heroic activity|`heroic`|
|`mythic`|boolean|True if the activity is a mythic activity|`mythic`|
|`mythicplus`|boolean|True if the activity is a mythicplus activity|`mythicplus`|
|`arena2v2`|boolean|True if the activity is a 2v2 arena or skirmish|`arena2v2`|
|`arena3v3`|boolean|True if the activity is a 3v3 arena or skirmish|`arena3v3`|
|**Raids**||||
|`hm`|boolean|True if the activity is the Highmaul raid|`hm`|
|`brf`|boolean|True if the activity is the Blackrock Foundry raid|`brf`|
|`hfc`|boolean|True if the activity is the Hellfire Citadel raid|`hfc`|
|`en`|boolean|True if the activity is The Emerald Nightmare raid|`en`|
|`nh`|boolean|True if the activity is The Nighthold raid|`nh`|
|`tov`|boolean|True if the activity is the Trial of Valor raid|`tov`|
|`tos`|boolean|True if the activity is the Tomb of Sargeras raid|`tos`|
|`atbt`|boolean|True if the activity is the Antorus, the Burning Throne raid|`atbt`|
|`uldir`|boolean|True if the activity is the Uldir raid|`uldir`|
|`bod`/`daz`|boolean|True if the activity is the Battle of Dazar'alor raid|`bod`/`daz`|
|`cs`/`cru`|boolean|True if the activity is the Crucible of Storms raid|`cs`/`cru`|
|`ete`/`tep`|boolean|True if the activity is the Eternal Palace raid|`ete`/`tep`|
|`nya`/`ny`|boolean|True if the activity is the Ny'alotha, the Waking City raid|`ete`/`tep`|
|**Dungeons**||||
|`eoa`|boolean|True if the activity is the Eye of Azshara dungeon|`eoa`|
|`dht`|boolean|True if the activity is the Darkheart Thicket dungeon|`dht`|
|`hov`|boolean|True if the activity is the Halls of Valor dungeon|`hov`|
|`nl`|boolean|True if the activity is the Neltharion's Lair dungeon|`nl`|
|`vh`|boolean|True if the activity is the Violet Hold dungeon|`vh`|
|`brh`|boolean|True if the activity is the Black Rook Hold dungeon|`brh`|
|`votw`|boolean|True if the activity is the Vault of the Wardens dungeon|`votw`|
|`mos`|boolean|True if the activity is the Maw of Souls dungeon|`mos`|
|`cos`|boolean|True if the activity is the Court of Stars dungeon|`cos`|
|`aw`|boolean|True if the activity is the Arcway dungeon|`aw`|
|`kara`|boolean|True if the activity is the Karazhan dungeon (includes Lower and Upper variations)|`kara`|
|`lkara`|boolean|True if the activity is the Lower Karazhan dungeon|`lkara`|
|`ukara`|boolean|True if the activity is the Upper Karazhan dungeon|`ukara`|
|`coen`|boolean|True if the activity is the Cathedral of Eternal Night dungeon|`coen`|
|`sott`|boolean|True if the activity is the Seat of the Triumvirate dungeon|`sott`|
|`ad`|boolean|True if the activity is the Atal'Dazar dungeon|`ad`|
|`fh`|boolean|True if the activity is the Freehold dungeon|`fh`|
|`kr`|boolean|True if the activity is the Kings' Rest dungeon|`kr`|
|`sob`|boolean|True if the activity is the Siege of Boralus dungeon|`sob`|
|`sots`|boolean|True if the activity is the Shrine of the Storm dungeon|`sots`|
|`td`|boolean|True if the activity is the Tol Dagor dungeon|`td`|
|`tml`|boolean|True if the activity is the The MOTHERLODE dungeon|`tml`|
|`tosl`|boolean|True if the activity is the Temple of Sethraliss dungeon|`tosl`|
|`tur`|boolean|True if the activity is the The Underrot dungeon|`tur`|
|`wm`|boolean|True if the activity is the Waycrest Manor dungeon|`wm`|
|`opm`|boolean|True if the activity is the Operation: Mechagon dungeon|`opm`|
|`opmj`|boolean|True if the activity is the Operation: Mechagon - Junkyard dungeon|`opmj`|
|`opmw`|boolean|True if the activity is the Operation: Mechagon - Workshop dungeon|`opmw`|
|**Premade Regions**||||
|`oce`|boolean|True if the region of the group leader is Oceanic |`oce`|
|`usp`|boolean|True if the region of the group leader is US Pacific |`usp`|
|`usm`|boolean|True if the region of the group leader is US Mountain |`usm`|
|`usc`|boolean|True if the region of the group leader is US Central |`usc`|
|`use`|boolean|True if the region of the group leader is US East |`use`|
|`mex`|boolean|True if the region of the group leader is Mexico |`mex`|
|`bzl`|boolean|True if the region of the group leader is Brazil |`bzl`|
|`region`|string|Region code of the group leader|`(region == nil or region == "mex")`|
|**Raider.io**||||
|`hasrio`|boolean|True if the group leader has a raider.io profile|`hasrio`|
|`norio`|boolean|True if the the group leader does not have a raider.io profile|`( norio or rio > 500 )`|
|`rio`|integer|Raider.io ranking of the group leader|`rio > 500`|
|`rioprev`|integer|Raider.io ranking in previous season|`rioprev > 500`|
|`riomain`|integer|Raider.io ranking of main character|`riomain > 500`|
|`rioprevmain`|integer|Raider.io ranking of main character in previous season|`rioprevmain > 500`|
|`riokey5plus`|integer|Number of dungeons the group leader completed with keystone of level 5 or higher|`riokey5plus >= 5`|
|`riokey10plus`|integer|Number of dungeons the group leader completed with keystone of level 10 or higher|`riokey10plus >= 5`|
|`riokey15plus`|integer|Number of dungeons the group leader completed with keystone of level 15 or higher|`riokey15plus >= 5`|
|`riokey20plus`|integer|Number of dungeons the group leader completed with keystone of level 20 or higher|`riokey20plus >= 5`|
|`riokeymax`|integer|The maximum keystone level the group leader completed|`riokeymax >= 10`|
|`rionormalprogress`|integer|The number of bosses killed in the current raid on normal difficulty (e.g. 2 means any two bosses killed)|`rionormalprogress > 0`|
|`rioheroicprogress`|integer|The number of bosses killed in the current raid on heroic difficulty (e.g. 2 means any two bosses killed)|`rioheroicprogress > 0`|
|`riomythicprogress`|integer|The number of bosses killed in the current raid on mythic difficulty (e.g. 2 means any two bosses killed)|`riomythicprogress > 0`|
|`riomainprogress`|integer|The maximum number of bosses killed in the current raid on any difficulty with the main character (i.e. you are looking at a twink)|`riomainprogress > 0`|
|`rionormalkills`|table|A table that contains the number of kills for each boss on normal difficulty|`rionormalkills[1] > 0` means first boss killed at least once|
|`rioheroickills`|table|A table that contains the number of kills for each boss on heroic difficulty|`rioheroickills[8] > 0` means 8th boss killed at least once|
|`riomythickills`|table|A table that contains the number of kills for each boss on mythic difficulty|`riomythickills[3] > 0` means third boss killed at least once|
|`rioraidbosscount`|integer|Number of bosses in the current raid|`rionormalkills[rioraidbosscount] > 0` means last boss in the raid killed at least once on normal|
|**Internals**||||
|`activity`|integer|Internal activity ID as used by Blizzard|`activity == 415`|
|`categoryid`|integer|Internal category ID as used by Blizzard|`categoryid == 3`|
|`groupid`|integer|Internal group ID as used by Blizzard|`groupid == 1`|
|`questid`|integer|Internal quest ID as used by Blizzard|`questid == 12345`|
