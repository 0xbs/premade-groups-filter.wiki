### My advanced expression sometimes shows false positives
If you are using `and` as well as `or` the problem is most likely the precedence of operators. Just like multiplication has higher precedence than addition in maths (1+2*3 is 7 and not 9), `and` has higher precedence than `or`.

So `tos or mos and dps==2` is the same as `tos or ( mos and dps==2 )`.
But you really want `( tos or mos ) and dps==2`.


### How can I e.g. search for groups that still need a healer?
First, answer the following question to yourself: "How many healers may the group at most have so I can still get a place?". For a dungeon group, this is usually "at most 0 healers" (since there is only one place for a healer). For a raid, the maximum of healers will be anything between "at most 2-7 healers" depening on the raid, boss and group size. Type that maximum amount of healers in the very right "max" field next to heals and press the Search button.


### Can I use the search bar above the group list together with this addon?
Yes. The value in Blizzards search field is combined with the filters via logical AND. E.g. if you type "+5" in Blizzards search field and set minimum tanks to 2, it will search for groups with +5 in the name and at least two tanks. This also applies if you activate a dungeon filter using the dropdown of Blizzards search field.


### Can I use the simple filters (checkboxes/minimum/maximum) together with the advanced expression box?
Yes. The simple min/max filters and checkboxes are combined via logical AND with your advanced expression. Say you could check the mythic checkbox at the top and also type age<5 at the bottom. That would result in `mythic and age<5`. You should make sure not to type anything that contradicts the top. E.g. you won't get results with `mythic and not mythic` obviously.


### The gray text disappears when I enter text into the advanced expression box. Are the gray filters now gone?
No, they're not. The gray filter shows you the equivalent of the filters you selected above, but in the advanced expression format. It is meant to help you understand how to build advanced expressions. When you start typing, these filters are still there because the checkboxes above are still checked. The expression in the box is combined with the filters above (which are the same as the now hidden gray expression) via logical AND.


### How can I switch between multiple configurations on a single char?
1. Create a macro with `/run PremadeGroupsFilter.Macro(" expression ")`
2. Replace the word expression with your advanced expression. If you use quotes (`"`) then you have to escape it by placing a backslash (`\`) in front of it. Example: `/run PremadeGroupsFilter.Macro("leader:find(\"arthas\")")`
3. Drag the macro to a bar and click it while the PremadeGroupsFilter window is visible.


### How can I search for mythic+ dungeons with a certain difficulty, e.g. +10?
Use the search bar above the group list and enter +10. The previous methods using name:find() and findnumber are no longer possible. Starting with the Battle for Azeroth Prepatch, the group name is protected by Blizzard and can no longer be evaluated by any addon.


### How can I exclude groups with "WTS" or "Boost" in the name?
This is no longer possible. Starting with the Battle for Azeroth Prepatch, the group name is protected by Blizzard and can no longer be evaluated by any addon.


### Why are results sometimes disappearing when using the search/reload button multiple times?
Filtering is done locally, which means it is best to first narrow down your search using the default search bar (in the main LFG window provided by Blizzard). To be more precise: the LFG search from Blizzard returns&nbsp;up to 50 random matching results, even if there are more than 50 total results. This means a group is sometimes included in these 50 results, sometimes not.&nbsp;Since I cannot apply a filter&nbsp;on the server side, the addon only filters the local results. The only way to apply a server side filter is using Blizzards premade groups search bar.


### Why do some groups have their name color in green/red?
- green: new group in the listing (was not displayed in the last search result)
- dark red: you recently applied for the group, but were declined


### Why do some groups have the instance name colored in red/white/gray?
- red: you have cleared all bosses and cannot receive loot until the next reset
- white: the group has exactly the same bosses as you
- gray: default, does not means anything special


### Is there a filter for Oceanic realms?
I would love to provide a filter feature for that, but the only way I can find the realm is by the name suffix of the leader. Unfortunately, this information is not available for new (green colored) groups when the filtering is done. It seems that it takes some milliseconds to retrieve that value except when the group has been displayed previously.
 
Since there are only 12 Oceanic realms as far as I know, you could use the following advanced expression. The expression leader=="" keeps all groups where the leader is still unknown, you have to check these groups yourself. I you do not care about new groups but want to be sure that all results are Oceanic, you can use `leader~="" and ( ... )` (content inside the parens like below). The keyword myrealm adds your realm assuming that you are on an Oceanic realm since players from your realm do not have a realm suffix.
 
`( leader=="" or myrealm or
leader:find("aman'thul") or
leader:find("barthilas") or
leader:find("caelestrasz") or
leader:find("dath'remar") or
leader:find("dreadmaul") or
leader:find("frostmourne") or
leader:find("gundrak") or
leader:find("jubei'thos") or
leader:find("khaz'goroth") or
leader:find("nagrand") or
leader:find("saurfang") or
leader:find("thaurissan") )`


### How can I turn off the "List classes already in raid" feature in the tooltip?

The only way currently is to comment out the [hook on LFGListSearchEntry_OnEnter in Main.lua](https://github.com/0xbs/premade-groups-filter/blob/master/Main.lua#L327) and also the [hook in Dialog.lua](https://github.com/0xbs/premade-groups-filter/blob/master/Dialog/Dialog.lua#L190). Just add two dashes (--) at the beginning of the line. However your changes are lost with the next addon update.


### Is there an option to filter out PvP realms?
This is a pretty much unsolvable problem for two reasons:

1. The realm you're landing on depends on the first player of the group that entered the specific world region. Read [this post from the Server Hop addon](https://wow.curseforge.com/projects/server-hop/pages/changes-to-cross-realm-in-legion) for more information. So while it could be possible for Blizzard to find out which region is associated with which realm, the addon cannot. It gets even more complicated if you're on your way to a quest zone and cross multiple regions.
2. Let's assume you're already in the right region and only want to join a group. It is likely that the leader of the group flagged the region. In this case, we could find out the full name of the group leader that includes the realm name (e.g. Weirdo-Arthas). Using the realm name, we could find out if it is PvE or PvP server. Unfortunately, there is another problem: the name of the leader is not available when the group is listed for the first time. Also see [the FAQ about Oceanic realms](#title-11). So either you have false positives or false negatives in your listing.

So you could build a filter like the oceanic one (see link above), but it would be very unreliable (and also very long). This is also the reason why I would prefer not to implement this kind of filter. A real solution would be to stay flagged as PvE when joining groups on PvP servers. Let's hope Blizzard implements this one day.

**But World Quest Tracker has a setting named "Avoid PvP servers"**

WQT filters for `not comment:find("@PVP") and not comment:find("#PVP")`. Won't help much if people don't set these flags (maybe addons do) and also because of my points above.