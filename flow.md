This is intended as an overview, as such there are some bits which can be glossed over quite heavily.

A general overview of growth concept.  With the fast forward mechanic we need to computed growth until something happens mechanism instead of just throwing all our growth in at once and seeing what happened later.

### Check branch without seeds internal
* Attempt to take in seeds.
* Learn about the seed and establish appropriate growth stage information.
* Check for fertilizer, adjust settings if found.
* Verify that we have enough seeds to begin, if not give up for now.
* Consume one item in fertilizer slot.
* Attempt to consume some 'water' and remember how that went.
* Consume sufficient seeds to begin into internal store and return to normal update flow.

Continue a typical 'has seeds internal' update

### Update 'has seeds internal' (typical case)
* Notify item transfer system but only if at least one second has passed since last update. (same as 'old')
* Signal the power system that we aren't drawing power right now. (same as 'old')
* Perform check 'without seeds internal' if we don't have valid seed data right now.  Continue if that succeeds. Should that fail and we are a powered device, turn out the lights.  Either way on failure end the update here.  Failure here also forgets any saved time for fast forwards.
* Check if previous 'water' use failed (we are dry), if that is the case then try to use more 'water' and if that fails and we are a powered device, turn out the lights.  Either way on failure end the update here.  Failure here will also forget any saved time for fast forwards.
* Figure out how much time has passed since the last successful update (accounts for being out of an active chunk), default to script's deltaTime in seconds.
* Signal the power mechanic that we ARE using power (same as 'old' but different place to be more inline with how other powered devices appear to function, that is the variable is set to true before drawing power).
* Use the amount of time passed since last successful update as a basis for how much growth we should do.
* If we are a powered device then...
  * If the amount of time since the last update is over a certain value, don't draw power but DO reduce the growth rate like we don't have power.
  * Otherwise attempt to draw some power which if it succeeds turn the lights on, if it fails turn the lights out and reduce growth rate.
* Compute how much growth has completed and update our graphics.
* Compute how much growth we should make (taking into account all variables).
  * If enough time has passed to grow to harvest then attempt to do that IF we have enough 'water' for remaining stages to do so.
  * If there isn't sufficient 'water' or there wasn't enough growth to reach harvest then grow enough to the next stage.
  * Either way we may refund unused growth time for later updates.
* Check if we have enough growth to enter the next non-harvest growth stage and if so attempt to consume some 'water' and remember how that went (dry or not dry).
* If we are dry then end this update here.
* Check if we are fully grown and ready for harvest.
* If we harvest then for every yield count we generate drops for the seed and place said drops into the sendOrStoreItems system.  Then we look to recycle the plant.

### Plant Recycling
Very simply this checks if we have a plant appropriate for recycling (ie a perennial) and so the same thing as 'without seeds internal' except that we don't consume additional seeds and we adjust our computed growth time based on how a perennial plant works.

If something in there failed (ie seed is non-perennial) then we do exactly the same thing as 'without seeds internal' branch (we hand it off to that branch).