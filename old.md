**WARNING**: This page is rather outdated and there are, with few exceptions, more apt explanations of things in other pages.



This wiki outlines the changes I've made to the Growing and Hydroponics tables as of 2018/01/22.  The primary goal of those changes is to add in and tweak the mechanics of a growing tray.  Hopefully these notes help those who would attempt balancing things out.

# Object configuration options
NOTES
  * Defaults I mention below are the current sanity check values.  Some of those checks may fall away though one should stick by the values given.  A special case to explain, when I say "minimum > 0" what I mean is that any value down to but not including 0 is acceptable.  So not only is 1 fine but 0.1 is also fine.
  * While quite often decimal values (ie 1.2 or 0.3) can be used there are only a few places such make much sense.  Parameters connected to growth for example.  Such as "isn_baseGrowthPerSecond" or "isn_defaultWaterUse" or in "isn_waterInputs" - 'watervalue' or 'growthboost' or some values connected to "isn_fertInputs" such as 'water used' or 'growth boost'

## General parameters
- "isn_requiredPower" number, default 0, minimum (unenforced) 0.  0 indicates the device is unpowered.  1 or greater indicates it is powered and will have different growth rate when insufficient power.  Values less than 0 currently have the same meaning as 0.
- "isn_growSaplings" boolean (true/false), default false.  If false indicates that this tray will consider sapling an invalid object and won't grow them.  True means that saplings will be grown.
- "isn_baseGrowthPerSecond" number, default 4, minimum > 0.  This is how quickly the plant will grow in the tray with no other modifications (ie no fertilizer, using basic water).
- "isn_defaultSeedUse" number, default 4, minimum 1.  This is how many seeds the tray should use by default when starting a new plant.  The visual graphic (at the time) shows 4 plants growing which is where this comes from.
- "isn_baseYields" number, default 4, minimum 1.  This is how many drops from the plant will arive.  The seed use above is 4 so set this to 4.  This value is NOT linked to anything so if desired can use 4 seeds and set this to 1 to only get 1 yield out of those 4 seeds.
- "isn_defaultWaterUse" number, default 4, minimum 1.  This is how much water the tray should use per growth stage of the plant.  Plants generally have 2 or 3 stages (2 in annual, 3 in perennial).  The value 4 comes from 4 seeds being used.  This value is NOT linked to anything and can keep 4 seeds watered with 1 water unit by setting this to 1 if desired.
- "isn_unpoweredGrowthRate" number, default 0.434782609 (effectively 0.434783), minimum > 0.  This is a rate (multiplication not addition).  This is how much to adjust growth rate of a powered tray when insufficient power.
- "isn_maxFastForwardCycles" number, default 2, minimum 0.  This limits how many fast forward cycles can be completed before disallowing any more.  A bit like plants the growing tray can handle growth for while it's not in an active chunk.  Unlike a plant trays handle water and harvest automatically.  A value of 0 allows the plant to finish the current cycle but no more.  A value of 1 (recommended minimum) lets the tray finish the current cycle and then as much as one more complete cycle, and so on...
- "isn_freePowerSeconds" number, default 10, minimum 2 times "scriptDelta".  Deals with fast forward mechanics on powered devices.  This is the wiggle room that the tray has to stay in powered state (only using "isn_requiredPower") while allowing for more than one "scriptDelta" amount of time to be processed.  Recommend this to be no smaller than 4 times "scriptDelta" or the tray can switch internally to unpowered mode a bunch.  Recommend keeping this value relatively small or exploits to get extra growth from less power will get more common.  Current value is potentially exploitable to very little gain and only by those with very fast systems.

## Other parameters
"isn_waterInputs" - "itemname" : [watervalue,growthboost]
- itemname = string, the itemname (internal Starbound item name, same as you'd use with spawnitem) which can be consumed by the tray when it needs to.
- watervalue = number, minimum > 0.  How much internal water units this item is worth when consumed.
- growthboost = number, minimum 0, how much additional growth that is generated from consuming this item.  That is additive not multiplicative.  0 means no additional growth, values higher than 0 are additional growth.

ex: "liquidhealing" : [8, 3]
- itemname = liquidhealing, if this is the item's name in the water slot then connected values are used.
- watervalue = 8, meaning this item is worth 8 internal fluid units, with defaults that means 1 item is worth 2 growth stages.
- growthboost = 3, meaning this item will cause an additional 3 growth per second until the next time the tray needs water, with defaults that is 2 growth stages.


"isn_fertInputs" - "itemname" : [seeds used, water used, growth boost, additional yields]
- itemname = string, the itemname (internal Starbound item name, same as you'd use with spawnitem) which can be consumed by the tray when it needs to.  NOTE: Fertilizer is consumed per growth cycle (from 0 to fully grown) so it's best to place fertilizer into the tray BEFORE placing the seed.
- seeds used = number, minimum 1, how many seeds this fertilizer causes to be used by the tray when growing.  This replaces "isn_defaultSeedUse" so if "isn_defaultSeedUse" = 2 and this value is 4 then the tray will use 4 seeds when growing.
- water used = number, minimum > 0, how much water the fertilizer causes to be used throughout the growth cycle of the plant.  If "isn_defaultWaterUse" is set to 3 and water used value is 1 then only 1 water will be used per plant stage.
- growth boost = number, minimum 0, how many additional growth per second throughout the entire growth cycle the plant will have.  This is added onto "isn_baseGrowthPerSecond"
- additional yields = number, minimum 0, how many additional yields from the plant will be given when the plant finishes growing with this fertilizer.  This is added onto "isn_baseYields"

ex: "liquidorganicsoup" : [2,1,2,1]
- itemname = liquidorganicsoup, if this item is present when starting/restarting plant growth then the settings will be applied throughout that entire growth cycle (from 0 growth to fully grown).
- seeds used: 2 seeds will be used to start growth of the plant.
- water used: 1 water will be used at each of the plant's growth stages.
- growth boost: 2 additional growth will be applied, if "isn_baseGrowthPerSecond" = 2 then growth speed will be 4 until the plant is fully grown.
- additional yields: 1 additional yeilds, if "isn_baseYields" is set to 3 then 4 yields will be had when the plant is grown.

## Cycles
A cycle can mean one of two things rather interchangeably and are usually used in reference to fast forward mechanic.  The reason for the interchangeability is the code path used for both contexts is nearly identical.  A cycle can refer to either the complete growth of a plant from 0 through whatever it takes to finish it's growth into harvest, this is the typical context.  The other meaning of cycle is the time it takes for a plant to complete it's current growth stage and move into the next.  Most plants have 2 stages, others often have 3.  I'm trying to be a bit more specific about which of those contexts I mean but I haven't caught all my ambiguity yet.

## more on isn_maxForwardCycles
For balance consideration I'd suggest a value no lower than 1 as that will largely retain normal plant growth times even while someone is standing near by, a value of 0 will routinely truncate growth which was paid for in resources but not applied since the plants are only grown enough to complete a stage of growth.

For Growing Trays I'd suggest a value no higher than 7 which given it's scriptDelta translates into about (less than) 1 minute's worth of fast forward updates.  3 translates into about (less than) 30 seconds of fast forward updates.

For Hydroponics Trays I'd suggest no more than 60.  That value seems insane to me for reasons crossing into territory I'm not experienced enough to weigh in on.  It would only take a Hydroponics Tray 1 minute to get through that many fast forward updates.  30 updates in 30 seconds...  Can use the fact that this is per object to give hydroponics trays a boost since they have slower fast forward growth (unpowered).  Basically a player with hydroponics trays can be away from home for longer.

There is also the crazy idea of having additional growing trays with different balance mechanics and lots of fast forward updates (but lots of resources used).  It's a unified code base shared between the current growing tray and hydroponics tray, there is no reason others couldn't be made and use the same Lua but different settings...

# Mechanics in old vs new context
Old - Seed->Single item drop table, FU has to know about the seed and only drops one thing from it even if the seed data says to drop something else or several other things potentially. Saplings had a fixed drop count on the hydroponics tray (but did determine what type of item to drop I think).  
New - No table (MUCH shorter object file), seed is looked up, FU doesn't need to know anything about the seed and can drop more than just the primary item and hard coded seed.  Seed return from plant is based on seed data, not hard coded.  Quality of drops is adjusted by world threatlevel just like seeds in dirt, where applicable.  Meaning better drops can be had with bases placed on dangerous worlds, ship drops are the worst.

Old - Fluid value configurable on per liquid item basis.  
New - Fluid value configurable on per liquid item basis AND each liquid can affect growth time too.  Growth effect was done because an older version of the code was VERY generous with liquid items -> water so as to have more options in balancing, kept because it was already there (and certain liquid items seem to strongly suggest they'd make things grow faster).

Old - Fluid use frequency based on per update; growing tray once every update, 30 times total; hydroponics every update, 100 times total.  
New - Fluid use frequency based on plant growth stages.  Basically once to start (restart in the case of perennials) and then again for every state transition.  Most plants have 2 stages.

Old - Fertilizer had one of 7 values configurable by item type, value used in Lua coded table where each of those 7 values had specific settings accessible only to coders for seed use, fluid use, growth enhancement, yield enhancement.  
New - Each fertilizer item can independently configure seed use, fluid use, growth enhancement, yield enhancement.  ie Not restricted to one of 7 options per fertilizer item and available in object file.

Old - Perennial seeds are treated like annual, the tray doesn't know or care about a difference.  
New - Perennial seeds are treated differently.  Perennial plants don't always proceed through all the growth stages again, they reset to some previous stage.  Meaning the second and subsequent growth cycles are (often) shorter.  Also the tray generally doesn't consume more seeds for the perennial plant.  More details below in Additional mechanics notes - Perennials.

Old - Breaking the tray while it's growing means you only get the items in storage.  
New - Breaking the tray while it's growing means you not only get the items in storage but the seeds that were being grown too, just like regular plants.  Only annual plant seeds are fully consumed and then only when growth has finished and it was harvested.  Exception to this is when something goes wrong or breaks so you really shouldn't use your only perennial seeds.

Old - You have to stand next to the growing tray/hydroponics tray to get the seeds to grow, just like the glorious old early alpha days and plants in soil didn't grow when you weren't around.  
New - Tray is aware of the time you weren't nearby and will rapidly go through the growth cycles of the plant to 'catch up' to real time.  Meaning you can step away from the plant for a "while" and when you come back after a few updates it will be like you had stood there the whole time.  Basically the same concept that the Starbound developers did for plants.  Use caution, when going through fast forward updates resources will be consumed/generated quite quickly.  Mostly handy when the plant returns something other than food or one has mods that allow food to stack a little or you have an item system setup to draw items from the tray into storage.  If resources run out for growing then the remaining absent time is dropped just as if you had stood there next to it when it ran out of water or seeds and did nothing.  You get nothing extra from fast forwards other than freedom to not linger constantly next to the tray and instead opportunities to visit other worlds for a bit and on return still get some plant growth or even some harvests from those plants which have a quick growth period.

## Example comparison of item consumption on old and new trays:
This is using no fertilizer and liquidwater item.

Old growing tray growing.  Uses 1 seed every start/restart, 30 updates taking 249 seconds to grow.  Uses 1 fluid unit per update and item is worth 8 units so 3.75 (3 or 4) items per plant growth cycle.  One yield (specific item and seed)
Old hydroponics tray growing.  Uses 3 seeds every start/restart, 100 updates taking 100 seconds.  Uses 2 fluid units per update and item is worth 10 units so 20 items per plant growth cycle. Between 3 and 5 yields (specific item and seed).

New growing/hydroponics tray: Uses 4 seeds on FIRST planting, additional seed use on new growth cycle based on plant type (Uses 4 more seeds for annual, doesn't use more seeds for perennial).  Uses 4 water units per growth stage (NOT per update).  Growth time is based on seed data so indeterminate and variable however both growing tray and hydroponics tray are looking at SECONDS rather than updates to grow.  Growing trays take about the same amount of time as the plant would in dirt, hydroponics tray grows faster per second while powered.  Most annual seeds have 2 growth stages so will use 8 fluid units.  Item is worth 1 unit of fluid so will use 8 items.  Most perennial seeds have 3 initial growth stages and then variable repeat stages (between 1 and 3).  So will use between 12 fluid units (12 items) on the first growth and as little as and 4 fluid units (4 items) on subsequent growths.  4 yields (4 different actual passes through the treasurePool/dropPool of the plant), this was done because 4 seeds used.

# Additional mechanics notes
## Perennials
- When a tray is growing perennials and a different seed than the currently growing seed is detected when it's time to recycle the plant, the tray refunds what was being grown and then starts over from scratch with the new seeds (much like how the old tray worked for all seeds).
- When the fertilizer is different than what was in the tray and more seeds are needed then the currently growing seeds are returned and growth starts from the beginning rather than following the perennial path of growth stages.
- When the fertilizer is different than what was in the tray and fewer seeds are needed then the difference is returned and growth continues on the perennial path.
- Perennial plants (often) have a reduced growth time than annual plants on their second and subsequent cycles, this is in their seed data.  Water and fertilizer is consumed on each new recycle of the same plant just as if an annual plant.  The only other difference is seed consumption.
- There are no perennial saplings.  Even if someone creates such a properly formatted seed object and Starbound accepted it, it will still be treated as an annual plant.

## Fast Forward and Powered trays
Powered trays switch into a low power mode for 99% of fast forward updates.  I might try to do something better in the future but this is the best I can do now.  This means that while the tray won't look like it's in low power state (unless it really did run out of power) the updates proceed as if it is without power and it doesn't draw any power for those updates.  Once the 'stored' time is depleted the tray will resume normal function.  With sane values in configuration that should happen within about 10 to 20 seconds at the most, the vast majority of time it will probably be more like a few seconds or less.

Most of the other alternatives either feel too cheat-y to me or would cause the tray to take a lot longer to resume normal activity.  Well there are also alternatives which introduce a potentially large loop into the update code and that kind of performance hit is way outside acceptable.

## Fast forward in general
NOTE: This section is largely out of date atm.  Some of the bits are still relevant but a lot of it isn't.

- I term Fast Forward as doing basically what Starbound does for plants, except plants have a natural break point where they stop growing, being when they need more water or are ready for harvest.  Trays automate water and harvest so there is no natural breakpoint, which is where "isn_maxFastForwardSeconds" comes in.  That puts a clamp on just how much time the tray will consider between the two times it was in an active chunk.
- There are some other situations where having an appropriately clamped max fast forward comes in, outside of balance.  For example the growing tray only gets updates on an interval of 8.3 seconds so allowing too much time to pass means a growing tray would spend a lot of time moving through fast forward updates.  If it's too big a player could store a ton of 'time' and then spend a whole game session with the tray fast forwarding and they rapidly feed resources in to keep it going.  Realistically setting the maxFastForwardSeconds aiming for about 10 fast forward events is solidly in the upper limit of sane to me.  The current value of about 6000 seconds (1 hour 40 minutes) feels OK in limited play testing.  An hour wasn't too bad either.  Only other value I played with (briefly) was 24 hours and that was *horrible* for everything.
-The reason for splitting fast forwards over updates (instead of a big loop) is a> to not have a big loop and b> to give any systems you have attached (item transfer equipment) a chance to react and not simply loose all the harvest material.  Also a decent reason for limiting amount of fast forward time.

An alternative approach would be to have an internal counter variable and only allow x number of fast forward updates (that fully grow a plant).  The feature is new so we'll see where it goes or if it remains...