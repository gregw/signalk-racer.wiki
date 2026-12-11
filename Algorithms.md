# Algorithms

## Waypoint selection (`navigation.racing.startLinePort` and `navigation.racing.startLineStb`)

The `startLineStb` and `startLinePort` configurations are used to search resources for matching waypoints. These waypoints can be modified in real time (e.g. moving or setting in Freeboard SK) and the algorithm with update to the new line.  Named lines can also be used to substitute different pairs of named waypoints to use as a line.

## The hull

Line distances are measured from the point of the hull nearest the line: the bow, or a stern corner of a triangle about `navigation.position`, taken to be the CCRP. See [The hull](Bow-position).

## Distance to Start Line (`navigation.racing.distanceStartline`)

![Distance to Start Line](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-line.png)

*The start VMG zone: inside it the distance is straight across to the line, outside it the boat must first reach the zone*

- Computes the distance from the **nearest point of the hull** (as a rule the bow) to the configured start line.  
- For boats within the [start VMG zone](Start-VMG-Zone) (bounded off each end of the line by a line at `startVmgZoneAngle`, 60° by default, below its extension), the perpendicular distance to the line is used.
- For boats outside of the start VMG zone, the distance is the total of the legs of the [approach](Start-VMG-Zone#outside-the-zone): back to the clearance behind the line if shallower than that, along the line into the zone, then up to the line.
- Uses the [hull](Bow-position) rather than the GPS position: the bow, or a stern corner when sailing away from the line, or the point furthest over it when OCS. The point and the legs are published as `navigation.racing.startApproach`.
- The result is:
    - **Negative** when any of the hull is **over the line (OCS)**
    - **Positive** when all the hull is **behind the line**
- The distance to line is calculated while the start timer is counting down, or otherwise when within `nearLineDistance` (default 1nm) of the line. The active route is not considered.

## Start Line Bias (`navigation.racing.stbLineBias`)

- Measures how far ahead (downwind) the **pin** end is relative to the **boat** end.
- The `environment.wind.directionTrue` is used as well as the calculated line length and bearing.
- A **positive value** means the **pin end is more downwind**, implying the **starboard (boat) end is favored** for upwind starts.

## Time To Line (`navigation.racing.timeToLine`)

 - A boat within the start VMG zone has the time calculated by the perpendicular distance to the line divided by their effective VMG to the line.
 - A boat outside the start VMG zone has up to three legs, each divided by the effective VMG in
   its direction: back away from the line to the clearance (`clearance` boat lengths) if it is
   shallower than that, along the line into the zone, then up to the line.
   See [Outside the zone](Start-VMG-Zone#outside-the-zone).
 - A boat on the course side (OCS) has the same legs, starting with getting back behind the
   line. Within the line, that is all. See [OCS](Start-VMG-Zone#ocs).
 - The effective VMG is the better of the boat's best VMG in that direction (from recent samples,
   or a manual adjustment) and the VMG it is sailing right now, so a boat can luff or delay
   without changing the time to line. How the best and effective VMGs are worked out, and how
   the boat's polars are to be used, is described in [Start VMG](Start-VMG).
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
- If a course is active then the true bearing for the next leg is calculated as `navigation.racing.nextLegHeading`, and its length as `navigation.racing.nextLegLength`
- If the `environment.wind.directionTrue` is available, then the True Wind Angle for the next leg is also calculated as `navigation.racing.nextLegTrueWindAngle`
- The active route does not affect the start line calculations.

## Lay lines
The distance and time to the lay lines into the next point: see [Lay lines](Laylines#the-calculation).

_Moved from the README by Claude Code on behalf of @gregw._
