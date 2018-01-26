This is a collection of notes on how the old trays worked vs the new code and includes information on how I attempted to replicate the old balance using the new code.

In some cases very little needed to be done, for example some settings were hard coded in Lua are now exposed in the object.

# Water use, seed use, yields...
It's worth noting that the bits below in this section discount fertilizer which is intended to alter the relationships between seeds, water, and yields.

To my mind these 3 items are pretty closely linked in that when a plant is in soil (assuming it's single width) will consume 1 unit of water(roughly) for each stage and will produce 1 yield when harvested.  So if multiple seeds then more water used and more yields.

IMO seed use (without fertilizer) should roughly match the picture, which shows 4 plants.  Water use should also match seed use.  However I went with what the code set water use to from each 'old' tray (roughly) as well as seed use from the old trays.

IMO Yields should also match seed use.  While a cursory glance at the old code would suggest that only 1 yield was being given in context of the whole code it basically did 1 yield per seed, roughly.  So that's why yield is set to 3 for hydroponics tray, it has 3 for seed use.

# Growth Speed
## Growing Tray
### Old info
Original growing tray took 30 updates. Has a scriptDelta of 500 which translates to 8.3 seconds between updates.  Meaning growing tray took 249 seconds (4.15 minutes) to grow.  Notably it only simulated 1 seed (had older code than Hydroponics tray).

### In light of new code
Plant data is used for growth, plants have a rough average of 20 to 40 minutes growth time, call it 30 minutes.  That's 1800 seconds.  In order to match that growth rate and ignoring other factors would need to set isn_baseGrowthRate to something like 7.23.  It's worth remembering that the growing tray has changed more than the Hydroponics tray code wise.

## Hydroponics Tray
### Old info
Original hydroponics tray took 100 updates. Has a scriptDelta of 60 which translates to 1 second between updates.  Meaning the growing tray took 100 seconds or 1.67 minutes to grow.  Tray used 3 seeds but yielded between 3 and 5 items.  Will assume from that it simulated 3 plants.

### In light of new code
Much the same as growing tray, plants have that rough average of 30 minutes.  To match the growth rate of the hydroponics tray, and again ignoring other factors, would need to set isn_baseGrowthRate to 18.

# isn_waterInputs
## Original values (growing tray)
* waterbucket = 8
* liquidwater = 8
* swampwater = 9
* liquidblood = 9
* pus = 9
* liquidalienjuice = 10
* liquidorganicsoup = 11
* liquidaether = 12
* liquidhealing = 15

### Example (growing tray)
Using liquidwater (the most common early on given the well) a growing tray would consume 1 unit of water per update meaning that over 30 updates it would consume 30 units of water or 3.75 (4) items of liquidwater.

## Original values (hydroponics tray)
* waterbucket = 10
* liquidwater = 10
* swampwater = 12
* liquidblood = 12
* pus = 13
* liquidalienjuice = 15
* liquidorganicsoup = 16
* liquidaether = 18
* liquidhealing = 20

### Example (hydroponics tray)
Using liquidwater again, a hydroponics tray would consume 1 unit of water per update but 2 items when it needed more water. So over 100 updates it would consume 100 units or 20 items of liquidwater.

## In light of new code
It can help to keep in mind how much water should be used by a single seed rather than thinking about how many seeds are actually in play.  Of course the point of NOT having these things linked is so that more room is available in balancing.

The new shared code for hydroponics and growing trays use the seed's stages to determine when to water, much like a plant in soil consumes the water in the soil at each stage change.  Additionally instead of using multiple items as hydroponics tray did it uses multiple internal water units.  Like how growth time is variable (using real seed data) the amount of water required is also variable in that not all plants have the same number of growing stages.  Most annual plants (when you harvest from soil they break and you have to replant) have 2 stages, most perennial plants (don't have to replant) have 3 initial growth stages and then 1 or more repeat stages.  In the balance examples below we will consider plants of 2 stages.

Additionally for further balancing options one can set how much of a growth boost (additive) the plants in the tray get from different liquids.  Having or making the right liquids can improve growth time (if configured to do so).

### Growing tray
In order to match the water usage of the growing tray with the new code we set isn_defaultWaterUse to 1 (only growing 1 seed).  Assuming 2 water usage events due to the seed being an annual (1 usage on start, another from stage 1 to stage 2) then growing tray's should use 1.875 (3.75 / 2) items of liquidwater per growth stage.  A nice formula form: 1/((30/oldv)/2).

### Hydroponics tray
In order to match water usage of hydroponics tray on the new code it's a tad more complicated.  The item liquidwater was worth 10 and the tray used 1 unit.  The wrinkle is that it would use 2 items for those 10 units.  We can simplify a bit, since the tray used 2 items to get 10 units the item value is really more like 5.  That is 'old' water value of items divided by 2 is what they are really worth.

So the 'old' tray used 20 items to complete growth and now we have just 2 water use events instead of 100.  That means the tray should use 10 units of liquidwater per growth stage.  Now for another wrinkle, that was for 3 seeds (3 plants).  So on a per seed basis the tray would need to use 3.34 items of liquidwater per growth stage.  So liquidwater's value should be 0.299

A handy formula: 1/(100/oldv/4)

The 4 comes from division by 2 (actual water value being oldv/2) and then another division by 2 in that we need to account for 2 growth stages (2 water use events).

## isn_fertInputs
There isn't a lot of complicated stuff in here as both trays used a single value which was an index into a lookup table in Lua code.  Both Lua files had the same copied table.  Basically what I did here was to expose the individual table values into the object's configuration and then removed the table.  This creates quite a bit more options for balancing without turning to code editing.  For example if someone decides that there should be a slight difference between rottenfood and fu_mulch.

Sure the old code could just modify both tables to add new table entries but this way we don't need to mess with the code as much.

# Whole new mechanics
Something which wasn't present in the 'old' trays was fast forward.  I basically left these values default (nothing in object).

This means that the 'new' trays will do some growing while they aren't in an active chunk (see how plants work in Starbound for why).  The default is to allow for 2 'cycles' of growth.  There is more information to be found in [config](config) but basically shouldn't go lower than 1 for "isn_maxFastForwardCycles".

As for higher values than 2, I have some observations to pass on about the tray's behaviour.  In general the issue that comes up is that the trays spread multiple 'cycles' over multiple updates and that means it can take real time to fast forward a plant.  Put simply the most time a tray will spend 'fast forwarding' is "isn_maxFastForwardCycles" * ("scriptDelta" / 60).  That is in seconds.  In general I'd advise going above 1 minute as a hard upper limit.

## Growing Tray
Growing tray has a scriptDelta of 500 which translates to 1 update per 8.3333 seconds.  So with the default the tray will, in the worst case, be 'fast forwarding' for 16.6667 seconds.

30 seconds seems like a pretty decent max, going with 3 as a maxFastForwardCycle gets 25 seconds in the worst case of 'fast forwarding' which in playing with that didn't feel too bad.

60 seconds is the hard upper limit IMO, going with 7 as a maxFastForwardCycle gets 58.3333 seconds in the worst case.  I didn't like how values much higher than this played out.

## Hydroponics Tray
Hydroponics tray has a scriptDelta of 60 which translates to 1 update per second.  So with the default the tray will, in the worst case, be 'fast forwarding' for 2 seconds.

The hydroponics tray gives a bit more latitude in configuring.  Given the current mechanic of slightly punishing fast forward updates on hydroponics trays and the faster processing of fast forward updates, hydroponics trays can be allowed more fast forward updates.  The slight punishment I speak of is due to my lack of understanding of how power works fast forward updates of any kind are treated as if the tray is unpowered so as to avoid players exploiting the mechanic when they don't have enough power to run the tray properly.

Anyway if one wanted to go with the hard upper limit of 60 seconds then setting maxFastForwardCycle to 60 means 1 minute's worth of fast forwards on the hydroponics tray.  They'd need to be gone a while for that to happen.  maxFastForwardCylce of 10 means 10 seconds of 'fast forward' mode, way more than the growing tray could do in less time.  This is where balance seems to leave how long the tray is stuck in 'fast forward' mode and towards how much absentee benefits one wants to give hydroponics tray users.

IMO considering it's higher tier equipment I'd be a more liberal than on the Growing tray.  This hasn't been changed from the default as yet, same as Growing Tray, 2 cycles but in only 2 seconds.