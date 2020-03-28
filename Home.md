Welcome to the Premade Groups Filter Wiki. Please have a look at the [[frequently asked questions|FAQ]] or the [[full list of keywords|Keywords]].

## Change Log

### Version 1.34
* Updated translation for Spanish (EU)
* Simplified expression logic in code

### Version 1.33
* New keyword `boss` (a table) which maps the localized boss name to a bool (true if encounter has been completed, false otherwise). This matches exactly the red colored encounter names in the group tooltip.

### Version 1.32
* New keywords `nya`/`ny` for Ny’alotha, the Waking City
* New keywords `opmj` and `opmw` for Operation: Mechagon - Junkyard and Workshop

### Version 1.31
* New keywords `myilvl` and `partyfit` thanks to romdeau23
* New keywords `rionormalprogress`, `rioheroicprogress`, `riomythicprogress`, `riomainprogress`, `rionormalkills`, `rioheroickills`, `riomythickills` and `rioraidbosscount` as requested by eyriewow

### Version 1.30
* Support for the [Premade Regions addon](https://github.com/0xbs/premade-regions): new keywords `oce`, `usp`, `usm`, `usc`, `use`, `mex`, `bzl` and `region` thanks to rustyb0y

### Version 1.29-beta
* Fixed #21: Instead of initializing all non-existing keywords to 0, only keywords which are really valid are initialized. This resolves a bug where all groups would match a filter expression when an invalid keywords was used as a boolean value. Because the non-existing keyword was initialized to 0, the filter would return 0 in some cases which evaluates to true in LUA. This fix also re-enables semantic error messages which were previously suppressed because all possible variables were existing.
* Fixed some uninitialized variables

### Version 1.28
* Included keywords `ete`/`tep` for The Eternal Palace and `opm` for Operation: Mechagon thanks to Rhino
* Updated help tooltip

### Version 1.27
* New keyword `declined` thanks to cheshire
* Names of groups that declined you are shown in a dark red color thanks to cheshire

### Version 1.26
* Fixed RaiderIO keywords `rio` and `riomain`, removed `riodps`, `rioheal` and `riotank` and added `rioprev` (last season), `riomainprev` (last season on main char) and `riokey20plus`

### Version 1.25
* Added keywords `bod`/`daz` for Battle of Dazar'alor and `cs`/`cru` for Crucible of Storms