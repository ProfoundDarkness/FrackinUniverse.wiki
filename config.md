# Configuration Parameters
Unless otherwise stated, all values for settings should be assumed to be considered additive.  For example if "isn_defaultSeedUse" is 4 and "isn_baseYields" is 4 that does NOT mean you will get 8 yields when the plant has grown.  To give a different example you can have "isn_defaultSeedUse" be 4 and "isn_baseYields" be 1 meaning the tray will use up 4 seeds but only give you back 1 seeds worth of output.  It is this way to give latitude to balancing and how fertilizers work.

When configuring a growing tray object which makes use of isn_unifiedgrowingtray.lua if you like a default then you don't have to specify the value.  While the code does almost no checking for invalid or insane values use of values outside of minimum may cause anything from minor issues to significant hickups or script crash.

A lot of settings can have fractional values (ie 0.5, 1.2), particularly if the minimum or range is given in a more mathematical notation (ie "0 < range < 1").  On the other hand when a minimum or range uses whole numbers there is a chance that fractional values will be treated the same as if you had just gone and given the ceiling or floor of that value.

## Single line parameters
### "isn_requiredPower"
* Type: number
* Default: 0
* Minimum: 0
* Description: How much power the device requires per update.  0 is a special case which means the device doesn't require power and thus doesn't need to be connected to a device that provides power.
* Code Note: Basically if this is 0 all the code paths connected to power needs are disabled.  Values below 0 are the same as 0.

### "isn_growSaplings"
* Type: boolean (true/false)
* Default: false
* Description: Whether or not this device should consider saplings as valid seeds and thus grow them and yield drops from them.  true means it will grow saplings, false it won't.

### "isn_baseGrowthPerSecond"
* Type: number
* Default: 4
* Minimum: minimum > 0
* Description: How quickly the tray will grow the plant which comes from the seed you placed in the tray.  This is a per second value meaning if a seed takes 400 seconds to grow to harvest and the default is used then the tray will grow the plant in just 100 seconds.

### "isn_defaultSeedUse"
* Type: number
* Default: 4
* Minimum: 1
* Description: How many seeds the tray will use per growth cycle.
* Note: The default of 4 comes from how the graphic (as of when this was typed) depicts 4 plants in the tray.

### "isn_baseYields"
* Type: number
* Default: 4
* Minimum: 1
* Description: How many yields (drops from the seed when grown) the tray will produce.
* Notes: The default of 4 comes from the default value "isn_defaultSeedUse" being 4, meaning 4 seeds used thus 4 yields.

### "isn_defaultWaterUse"
* Type: number
* Default: 4
* Minimum: minimum > 0
* Description: How much water the tray will use at each stage transition of the plant.  Plants in Starbound use water (cause the soil to go dry) at each stage transition.  Seeds which have 2 stages (common for annual seeds) will use this amount of water twice.  Plants with 3 stages (common for perennials) will use this amount of water 3 times.
* Note: This value comes from the default value of "isn_defaultSeedUse" being 4, 4 seeds, 4 plots, 4 water used per stage.
* Note 2: Water in this case is the internal water value of the tray, different items have different water values, see "isn_waterInputs" below for more.
* Code Note: Internally since it's not identical to how seeds work, water is consumed when starting growth and then for each stage transition.  Starbound plants will use water to reach harvest but not to start with, the tray will use water at the very beginning but not at harvest.

### "isn_unpoweredGrowthRate"
* Type: number
* Default: 0.434782609
* Range: 0 < value < 1
* Description: How quickly the plant will grow if the tray is unpowered, that is there isn't enough power to run the machine and "isn_requiredPower" > 0.
* Note: This is a multiplier, not additive like most other values listed.

### "isn_maxFastForwardCycles"
* Type: number
* Default: 2
* Minimum: 1
* Description: This is how many updates in a row the tray is allowed to fast forward through.  Much like plants in Starbound trays can grow their plants while you are away.  The difference is that trays automatically handle watering and harvesting for you.  One should consider the following formula when setting this so as to avoid having the tray get stuck for an overly long time processing fast forward updates: "scriptDelta" / 60 * "isn_maxFastForwardCycles"
* Code Note: The code treats fast forwarding to harvest and fast forwarding to the next growth stage interchangeably.  Basically if the tray has accumulated enough time to bring the plant to harvest or failing that the next stage, it does so.
* Code Note 2: While you can set this below 1 such a value will cause some problems with normal growth while a player is standing next to the tray.  Specifically the trays only grow plants enough to reach the next growth stage (or harvest) and then refunding the unused 'time' for use in a later update.  As such setting this less than 1 (effectively 0) will cause growth to be truncated all over the place and generally cause plants to grow slower than normal even while standing next to them.

### "isn_freePowerSeconds"
* Type: number
* Default: "scriptDelta" / 60 * 2.1, ex (scriptDelta = 60 (1 second)): 60/60*2.1 = 2.1
* Minimum: 1
* Description: This is how much power should be considered as free if a powered growing tray has been out of an active chunk for a while (going through a fast forward update).  That is if this is set to 10 and the player leaves the active chunk and returns with only 5 seconds having passed then the tray will produce 5 seconds worth of growth while only drawing 1 seconds worth of power.
* Code Notes: There needs to be some wiggle room and some free power from time increments larger than the scriptDelta due to how the growing tray functions.  This can be expanded if desired but is generally suggested to leave as a default.  Smaller values can cause powered trays to frequently flip between sufficient and insufficient power.  With a scriptDelta of 60 (1 second) this will default to 2.1 seconds of free power.

## "isn_waterInputs" Parameters
Form: "item_name" : [water_value, growth_boost]

### item_name
* Type: string
* Description: Starbound's name for the item that should be able to be consumed by the tray's water slot.  Same as what you'd use when using "/spawnitem" command.

### water_value
* Type: number
* Minimum: minimum > 0
* Description: What the item is worth to the internal water value of the tray.
* Example 1: If the tray is trying to consume 4 units of water and the item is listed as being worth 1 then the tray will consume 4 items.
* Example 2: If the tray is trying to consume 1 unit of water and the item is worth 0.25 then the tray will consume 4 items.

### growth_boost
* Type: number
* Minimum: 0
* Description: How this fluid's consumption by the tray will **add** to the growth per second of the currently being grown plant.

## "isn_fertInputs" Parameters
Form: "item_name" : [seed_use, water_use, growth_boost, additional_yield]

Code Note: It's advised that players place fertilizer BEFORE placing the seed (they can break the tray to get the seed(s) back).  This is because the fertilizer is checked before using seeds and won't be checked again until the plant is grown/harvested and the next growth cycle begins.

### item_name
* Type: string
* Description: Starbound's name for the item that should be able to be consumed by the tray's water slot.  Same * as what you'd use when using "/spawnitem" command.

### seed_use
* Type: number
* Minimum: 1
* Description: When this fertilizer item is consumed this value will **replace** "isn_defaultSeedUse" until the plant has grown and another growth cycle begins.

### water_use
* Type: number
* Minimum: minimum > 0
* Description: When this fertilizer item is consumed this value will **replace** "isn_defaultWaterUse" until the plant has grown and another growth cycle begins.
* Note: While it doesn't make much sense to set "isn_defaultWaterUse" to 0 (meaning free growth) I can see some context where a 0 here would work.  Would be a very special case.

### growth_boost
* Type: number
* Minimum: 0
* Description: When this fertilizer item is consumed this value will **add** to "isn_baseGrowthPerSecond" until the plant has grown and another growth cycle begins.

### additional_yield
* Type: number
* Minimum: 0
* Description: When this fertilizer item is consumed this value will **add** to "isn_baseYields" until the plant has grown and another cycle begins.  It only matters at the end of a growth cycle anyway.