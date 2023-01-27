Groups that still have a place for my role (and the roles of my party members) and a leader with a mythic plus rating of at least 500:
```lua
partyfit and mprating > 500
```
---
Mythic+ dungeon groups where the leader has a mythic plus rating of at least 2000, already have a tank or a heal and at least one member which provides Bloodlust/Heroism:
```lua
mythicplus and mprating >= 2000 and ( tanks >= 1 or heals >= 1 ) and haslust
```
---
Raider.io rating of current, last season, main char or main char last season is at least 1000 (requires addon Raider.io to be installed):
```lua
( rio > 1000 or rioprev > 1000 or riomain > 1000 or riomainprev > 1000 )
```
---
Remove Ruby Life Pools and Algeth'ar Academy groups:
```lua
not ( rlp or aa )
```
---
Remove Oceanic groups (requires addon [Premade Regions](https://github.com/0xbs/premade-regions) to be installed):
```lua
not oce
```
---
Strictly no Oceanic groups (also removes new groups where region is not yet known; requires addon [Premade Regions](https://github.com/0xbs/premade-regions)):
```lua
not ( oce and region == nil )
```
---
Strictly just Oceanic groups (requires addon [Premade Regions](https://github.com/0xbs/premade-regions) to be installed):
```lua
oce
```
---
At least one group member wears mail armor, but group does not yet have a hunter
```lua
mail >= 1 and hunters == 0
```
---
Fresh raid groups that not have killed any bosses yet:
```lua
defeated == 0
```
---
Heroic raid groups which did not defeat Terros:
```lua
heroic and not boss["terros"]
```
---
PvP groups where the leader has a rating of at least 1500 and which do not contain an evoker:
```lua
pvprating > 1500 and evokers == 0
```
---
Arena 3 vs. 3 groups with a Druid or Evoker as healer:
```lua
arena3v3 and ( druid_heals >= 1 or evoker_heals >= 1 )
```
---
Show only dungeons or raids where I do not yet have an ID:
```lua
noid
```
---
Remove WTS groups:
```lua
age < 5 and members > 1
```