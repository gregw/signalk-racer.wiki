# Algorithms

## Waypoint selection (`navigation.racing.startLinePort` and `navigation.racing.startLineStb`)

The `startLineStb` and `startLinePort` configurations are used to search resources for matching waypoints. These waypoints can be modified in real time (e.g. moving or setting in Freeboard SK) and the algorithm with update to the new line.  Named lines can also be used to substitute different pairs of named waypoints to use as a line.

## Bow position

Line distances are measured from the **bow**, not the GPS position. How the bow is found from `navigation.position`, including the signalk-server GNSS (CCRP) correction, is described in [Bow position](Bow-position).

## Distance to Start Line (`navigation.racing.distanceStartline`)

![Distance to Start Line](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-line.png)

*The start VMG zone: inside it the distance is straight across to the line, outside it the boat must first reach the zone*

- Computes the distance from the **bow** of the boat to the configured start line.  
- For boats within the [start VMG zone](Start-VMG-Zone) (bounded off each end of the line by a line at `startVmgZoneAngle`, 60° by default, below its extension), the perpendicular distance to the line is used.
- For boats outside of the start VMG zone, the distance is the total of the legs of the [approach](Start-VMG-Zone#outside-the-zone): back to the clearance behind the line if shallower than that, along the line into the zone, then up to the line.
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
- With a point being sailed to (the Course API's next point, on a route or not), the TWD, and
  the COG and SOG, the distance and time to the lay lines into it are published on the
  standard `navigation.racing.layline` and `navigation.racing.oppositeLayline` paths.
- The lay lines are the lines through the point that a boat sailing the tack (beat) angle on
  each tack lays it from, when the point is upwind of abeam; or the gybe angle on each gybe,
  when it is downwind of abeam. The angles are `performance.beatAngle` and
  `performance.gybeAngle` when published, else the active polar's best VMG angles in the TWS,
  else 45° and 135°. The tack is the one the COG is on.
- `layline` is the lay line crossing the current course, the one on the other tack: the
  distance to it along the COG, and the time at the SOG.
- `oppositeLayline` is the lay line parallel to the current course, the one on this tack: the
  distance to it after tacking, or gybing, now and sailing the other tack's heading, and the
  time at the SOG.
- A lay line already crossed (overstood) gives a negative distance and time: how far back
  along that course it was crossed. A course that never reaches the lay line, or reaches it
  only beyond the point, gives `null`, as does a SOG below 0.1 m/s for the time.
- The lay lines are through the water headings drawn over the ground: the current and
  leeway are not allowed for.

_Moved from the README by Claude Code on behalf of @gregw._
