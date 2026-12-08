# Lay lines

The lay lines into the point being sailed to: the plugin publishes the distance and time to
each of them, and the webapp's LAYS page draws them with the boat's approach.

The lay lines drawn to each end of the start line on the START page are a different thing,
for reference only: see [Webapp](Webapp#lay-lines).

## The calculation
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

The paths are listed in [Signal K Paths](Signal-K-Paths).

## The LAYS page

The LAYS page draws the waypoint being sailed to (the Course API's next point) at the
top middle, with a dashed circle three boat lengths around it, and the boat at true scale,
with an arrow for a minute's sailing at its COG and SOG, and its track over the last 15 minutes
(kept in the browser while the page is open; reloading the page twice within 10 seconds clears it). The bearing to the waypoint is always straight
up, so a north arrow is drawn top left; the wind and, when known, the current (blue) are drawn
top right.

The view keeps the boat in the bottom third. While it stays there, the view is held; when it
leaves, the view is turned and scaled to put the waypoint straight up and the boat back in the
middle of the bottom third. Within ten boat lengths of the waypoint the scale stops growing
and the view stops turning, unless the boat would be lost off the side.

The lay lines into the waypoint are close hauled when it is upwind of the boat and at the gybe
angle when downwind: green for starboard tack, red for port. The angles are, as for the course
review, `performance.beatAngle` and `performance.gybeAngle` when published, else the active
polar's best VMG angles in the TWS, else 45° and 135°. A faint wind ladder covers the
drawing: rungs square to the wind, one through the waypoint and the rest a round distance
apart (given bottom left), each one a step nearer to or further from the waypoint upwind.

Below the drawing are the bearing (BTW) and distance (DTW) to the waypoint, and the time and
distance to each [lay line](#the-calculation) as the plugin publishes them, time then distance:
**Lay Line**, sailing on, and **Other Lay**, tacking (or gybing, downwind) now. Past a lay line, they
are negative, in amber.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-laylines-phone.png" alt="LAYS page on a phone" height="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-laylines-tablet.png" alt="LAYS page on a tablet" height="400">

*Sailing to reefBoat, 83m away, with a 2 minute track behind, the three boat length circle round
the waypoint and the current (blue) under the wind arrow. 40s (81m) on to the lay line, or 10s
(20m) after a tack to the other one.*

_Written by Claude Code on behalf of @gregw._
