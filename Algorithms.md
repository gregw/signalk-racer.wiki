# Algorithms

## Waypoint selection (`navigation.racing.startLinePort` and `navigation.racing.startLineStb`)

The `startLineStb` and `startLinePort` configurations are used to search resources for matching waypoints. These waypoints can be modified in real time (e.g. moving or setting in Freeboard SK) and the algorithm with update to the new line.  Named lines can also be used to substitute different pairs of named waypoints to use as a line.

## Bow position

Line distances are measured from the **bow**, not the GPS position. How the bow is found from `navigation.position`, including the signalk-server GNSS (CCRP) correction, is described in [Bow position](Bow-position).

## Distance to Start Line (`navigation.racing.distanceStartline`)

![Distance to Start Line](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-line.png)

*The start zone: inside it the distance is straight across to the line, outside it the boat must first reach the zone*

- Computes the distance from the **bow** of the boat to the configured start line.  
- For boats within the start zone (defined as with a 45 degree bearing to each end of the line), the perpendicular distance to the line is used.
- For boats outside of the start zone, the distance parallel to the line to reach the zone is added to their perpendicular distance to the line.
- Uses the [bow position](Bow-position) rather than the GPS position.
- The result is:
    - **Negative** when the bow is **over the line (OCS)**
    - **Positive** when the bow is **behind the line**
- The distance to line is calculated while the start timer is counting down, or otherwise when within `nearLineDistance` (default 1nm) of the line. The active route is not considered.

## Start Line Bias (`navigation.racing.stbLineBias`)

- Measures how far ahead (downwind) the **pin** end is relative to the **boat** end.
- The `environment.wind.directionTrue` is used as well as the calculated line length and bearing.
- A **positive value** means the **pin end is more downwind**, implying the **starboard (boat) end is favored** for upwind starts.

## Time To Line (`navigation.racing.timeToLine`)

 - Uses the effective VMG as the maximum VMG of either the current COG/SOG or the 90th percentile of the VMG recently achieved (approx in the last 10 minutes).
   This allows a boat to luff / delay without changing the time to line.
 - Each effective VMG is floored at `minEffectiveVmg` (default 0.5 knots), so a direction
   with nothing collected yet - or a drifting boat - still yields a time rather than none.
   The floor is not applied to the along-line leg when the boat is inside the start zone,
   there being no such leg to sail.
 - A boat within the start zone has the time calculated by the perpendicular distance to the line divided by their effective VMG to the line.
 - A boat outside the start zone also has the perpendicular time plus the time calculated by the parallel distance to the zone divided by their effective VMG in that direction.
 - If the line is changed, then the samples used to calculate the effective VMGs are cleared.
 - The four collected VMGs are published under `navigation.racing.bestVmg.*` and may be manually
   adjusted. An adjustment stands in for the 90th percentile of the samples, but the VMG the boat
   is actually sailing still wins if it is better, so an adjustment can never make the estimate
   ignore real progress. Adjustments are cleared when the start timer reaches zero, when the line
   changes, and by the `reset` command.
 - Like the distance to line, it is only calculated while the start timer is counting down or when within `nearLineDistance` of the line.


## Time To Burn (`navigation.racing.timeToBurn`)
 - If the start timer is running and the boat is not OCS, then the time to burn is calculated by subtracting the time to line from the remaining start time. 
 - Like the distance to line, it is only calculated while the start timer is counting down or when within `nearLineDistance` of the line.

## Line Coordinates & Length

- The plugin reads Signal K `waypoints` resources for the names you configure.
- If both endpoints are found, it calculates:
- Line length (using `geolib.getPreciseDistance`)
- Line bearing (rhumb line from starboard to port)

## Next Leg
- If a course is active then the true bearing for the next leg is calculated as `navigation.racing.nextLegHeading`
- If the `environment.wind.directionTrue` is available, then the True Wind Angle for the next leg is also calculated as `navigation.racing.nextLegTrueWindAngle`
- The active route does not affect the start line calculations.

_Moved from the README by Claude Code on behalf of @gregw._
