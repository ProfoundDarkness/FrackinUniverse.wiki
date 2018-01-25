This is intended as an overview, as such there are some bits which can be glossed over quite heavily.

General growth concept:  With the fast forward mechanic we need to compute growth until something happens.  Something happens being we need more water, which we can compute multiple cycles on while keeping accuracy. Alternately we need to harvest and recycle the plant, this is too complex to pre-compute multiple cycles without loosing accuracy on resource usage.

### Update
* 'Ping' the item transfer system but only if at least one second has passed since last update. (same as 'old')
* Signal the power system that we aren't drawing power right now. (same as 'old')
* Perform check if we have seed data and if not then attempt 'take in seeds'.  Continue if that succeeds.  Should that fail and we are a powered device, turn out the lights.  Either way on failure end the update here.  Failure here also forgets any saved time for fast forwards. (similar to 'old')
* Check if previous 'water' use failed (we are dry), if that is the case then try to use more 'water' and if that fails and we are a powered device, turn out the lights.  Either way on failure end the update here.  Failure here will also forget any saved time for fast forwards.
* Figure out how much time has passed since the last successful update (accounts for being out of an active chunk), default to script's deltaTime in seconds (dt variable).
* Signal the power mechanic that we ARE using power (same as 'old' but different place to be more inline with how other powered devices appear to function, that is the variable is set to true before drawing power).
* Use the amount of time passed since last successful update as a basis for how much growth we should do.
* If we are a powered device then... (this is placed in the same ordered position as the 'old' code had it relative to similar 'old' tasks)
  * If the amount of time since the last update is over a certain value (isn_freePowerSeconds), don't draw power but DO reduce the growth rate like we don't have power.
  * Otherwise attempt to draw some power (amount of power is the same as 'old' code, using dt variable) which if it succeeds turn the lights on, if it fails turn the lights out and reduce growth rate.
* Consider how much growth has completed in previous updates and update our graphics. (same as 'old')
* Compute how much growth we should make (taking into account all variables).  If the amount of new growth doesn't reach the end of a growth stage then just tack on the new growth (basically like 'old').  Otherwise ...
  * If enough time has passed to grow to harvest then attempt to do that IF we have enough 'water' for remaining stages to do so (consumes the 'water' to make it).
  * If there isn't sufficient 'water' or there wasn't enough growth to reach harvest then grow enough to the next stage.
  * Either way if we haven't used up all our fast forward cycles we refund unused growth time for later updates.
* Check if we have enough growth to enter the next non-harvest growth stage and if so attempt to consume some 'water' and remember how that went (dry or not dry).
* If we are dry then end this update here.
* Check if we are fully grown and ready for harvest.  If not update ends here, if we harvest then ...
  * For every yield count we generate drops for the seed and place said drops into the sendOrStoreItems system.  (nested loops, don't like it but it's necessary to **properly** generate seed drops and to get each item generated passed into the item system/container.)
  * Try to recycle the current plant (see below).  If that process fails (ie insufficient seeds for annual plant) then we will be left in a state of no seed data for the next update.

### Branch 'take in seeds'
* Make sure we have a valid seed in the seed slot, if not fail out of this task.
* Learn about the seed, taking note of key details.  (This can fail out too due to an error in the seed or process.)
* Establish growth settings assuming no fertilizer.
* Check for fertilizer, adjust settings if found.
* Verify we have enough seeds to continue, if not fail out of this task.
* Compute growth stage time, potentially failing out of this task if that fails.
* Consume items (fertilizer if present, some water, and some seeds).
* Resume normal flow.

### Plant Recycling
Very simply this checks if we have a plant appropriate for recycling (ie a perennial) and if so do almost the same thing as 'take in seeds' except that we don't consume additional seeds and we adjust our computed growth time based on how a perennial plant works instead of from the beginning.

This also does a check for if some new and different (but valid) seed has been placed in the seed slot, if there is a different seed then we pass execution flow off to 'take in seeds'.

If something in there failed (ie seed is non-perennial) then we do hand execution off to 'take in seeds' branch.