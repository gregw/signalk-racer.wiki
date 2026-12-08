# Webapp

The racer webapp opens on a menu of four pages:

- **COURSE**: the [course review](#course-review) of the active route;
- **START**: the start line (select, set and adjust it), its visualisation with the time and
  distance to the line, and the start timer;
- **LAYS**: the [lay lines](#lay-lines-page) into the waypoint being sailed to;
- **VMG**: the [VMG detail](#vmg-detail) page, including adjusting the best VMGs.

Below them, **DOCUMENTATION** opens this wiki (it needs an internet connection). Every page has
the same menu at the top right, **Racer : Course · Start · Lays · VMG**: Racer goes back to the menu,
and the current page is in bold.

The button at the very top right of every page puts the webapp in full screen, hiding the
browser's location and tab bars, which on a tablet take height the drawings need. It stays full
screen from page to page: the webapp is one page, with each of the others shown inside the
menu page (`index.html#start`, `#laylines`, `#course`, `#vmg`), so the browser never leaves
full screen. A page opened on its own, such as `start.html`, moves into the menu page. The
browser's back button goes back through the pages. Not every browser has full screen: on an
iPhone the button is left out.

The menu page also sets the theme for the whole webapp, remembered in the browser (see the [theme examples](#theme-examples)):

- **Dark**: light on black, as in the screenshots;
- **Light**: dark on white, for reading in sunlight;
- **Night**: dim red on black, to keep night vision. Port is a deep red and starboard a brighter
  orange red;
- **Auto** (the default): Night when the boat's `environment.mode` is `night`, otherwise the
  device's own light or dark setting.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-menu-phone.png" alt="The menu page on a phone" height="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-menu-tablet.png" alt="The menu page on a tablet" height="400">

*The menu page in the Dark theme, on a phone and on a tablet in landscape.*

## Start line visualisation

The start page: the time to start, the start timer's controls, then the line visualisation with
the time to line (TTL), time to burn (TTB, amber when late) and distance to line (DTL), then the
line selector and the buttons to set, move, rotate and swap the ends of the line. The ☰ button
beside the time to start hides or shows the timer controls, and the one beside the DTL the line
selector and buttons. Both are hidden at first, and the browser remembers which are shown. With
both hidden, the page fits the window: the time to start at the top, TTL, TTB and DTL along the
bottom, and the drawing filling the space between; with either shown, the page scrolls.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-start-phone.png" alt="Start page with its controls hidden on a phone" height="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-start-tablet.png" alt="Start page with its controls hidden on a tablet" height="400">

*With 43s to the start, the boat is 77m behind a 100m line, below its starboard end, with the
wind and the current (blue) top right: 31s to the line, so 11s to burn. The circle above the
line marks where it would get to at the gun.*

With the controls shown, on a phone. Here the wind is 20° to the right of square to the line, so the
starboard end is favoured. With 32s to the start, the boat is 42m behind the line and 17m
outside the [start VMG zone](Start-VMG-Zone) beyond the starboard end, reaching towards the
zone on starboard tack, 10° above parallel to the line. The time to line is for 17m along the
line into the zone, then 42m up to the line: 25s, so the boat has 7s to burn, and the circle
above the line marks where it would get to at the gun.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-start-timer.png" alt="Start page: timer and line visualisation" width="300">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-start-line.png" alt="Start page: line visualisation and line adjustment" width="300">

The webapp draws the line "line up": always horizontal, with the **port (pin) end to the left**
and the **starboard (committee boat) end to the right**. The course side of the line is therefore
always the **upper** half of the drawing and the pre-start side the lower half, so the arrow beside
the line length and start heading always points straight up. The drawing is auto-scaled to fit the
line and the boat, so it zooms as the boat closes. The line length and the heading to sail to cross
the line are marked on the line itself, and the boat is drawn as a triangle pointing along its
heading, amber when OCS.

A projection runs from the boat, drawn to the same scale as the rest of the drawing, so its **tip
can be read directly against the line**. Hovering the boat reports its SOG and COG and names the
line running from it.

## Course projection — "Current cog/sog to start"

Runs along the boat's present `navigation.courseOverGroundTrue`. While the start timer is counting
down, its length is `SOG × timeToStart`: the distance the boat will cover before the gun if nothing
changes. Its tip is therefore **where the boat will be when the start fires**:

- tip short of the line — the boat will be late at current speed and heading.
- tip on the line — a perfect start
- tip beyond the line — the boat is early and will be OCS unless speed reduces or heading changes.

With no timer running there is nothing to project against, so it degrades to a short fixed-length
stub showing course only.

## VMG projection — "Best VMG to start"

A round hollow dot is displayed along the distance to line vectors that shows where the boat could be if it sails its best VMG into the zone and then its best VMG to the line. If the dot is not displayed, then either the timer has not started or the best VMG takes the boat beyond the current view.   

Ideally, when approaching the line, the VMG projection should be just over the line and the Course projection just behind the line. This indicates that the boat is sailing near to the line at the start and can speed up to be exactly on time.

## Lay lines

With the `showLaylines` option on (the default), the lay lines to each end of the line are
drawn as long dashed lines: green for starboard tack, red for port. They come from the TWD and
the beat and gybe angles (`performance.beatAngle` and `performance.gybeAngle`) published by
another plugin, such as
[signalk-polar-performance-plugin](https://www.npmjs.com/package/signalk-polar-performance-plugin).
Without those angles, the active polar's best VMG angles in the TWS are used, and without a
polar, a beat angle of 45° and a gybe angle of 135° (45° off dead downwind). Only the lay lines laid from behind the line are drawn: upwind, the close hauled ones;
downwind, the gybe angle ones; on a reach, one of each. In the screenshots above, the wind is
20° to the right of square, so the starboard tack lay lines (green) come back steeply from each
end, and the port tack ones (red) lie closer to the line.

The lay lines are only for reference. The time to line is worked out from the
[start VMG zone](Start-VMG-Zone), not from them.

The current, when known, is shown as a blue arrow below the wind arrow, pointing the way it
flows.

See [Skip Widgets](Skip-Widgets) for a full description of the line visualisation.

## Lay lines page

The lay lines page draws the waypoint being sailed to (the Course API's next point) at the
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
distance to each [lay line](Algorithms#lay-lines) as the plugin publishes them, time then distance:
**Lay Line**, sailing on, and **Other Lay**, tacking (or gybing, downwind) now. Past a lay line, they
are negative, in amber.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-laylines-phone.png" alt="Lay lines page on a phone" height="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-laylines-tablet.png" alt="Lay lines page on a tablet" height="400">

*Sailing to reefBoat, 83m away, with a 2 minute track behind, the three boat length circle round
the waypoint and the current (blue) under the wind arrow. 40s (81m) on to the lay line, or 10s
(20m) after a tack to the other one.*

## VMG detail

The VMG page is laid out as a cross, matching the line drawing, showing for
each direction everything behind its best VMG: the sample percentile, the polar VMG, the polar
ratios, the tuned performance factor, any adjustment, the VMG now and the effective VMG. The
centre shows the wind, the performance factor and the pooled speed ratios. The directions the
time to line is built from are outlined. See [Start VMG](Start-VMG) for how these are worked out.

Speeds are in knots. The large number in each direction is its effective VMG: the best of the
best VMG, the VMG now and the floor. The row forcing it is in bold yellow, and the rows the best
VMG comes from in yellow.

![VMG page on a tablet](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-vmg-detail.png)

*The VMG page on a landscape tablet, with illustrative values: a 12 kn northerly and a line square
to it. Towards the course side the tuned factor (86%) has been learnt from 260 samples; towards the
starboard end there are only 60, so it is half the direction's own ratio and half the pooled 88%;
back from the course side has not been sailed, and a manual adjustment stands in*

## Course review

The course page has a row for every point of the active route, or of
any route chosen from the list (the active one marked), in the order it is sailed. The columns,
or pairs of them, are chosen from the ☰ menu top left; the choice is remembered in the
browser. All bearings are true.

- **BTW / DTW**: the bearing and distance from the boat to each point, in smaller type (hidden
  by default);
- **Leg heading / length**: from the previous point of the course;
- **TWA**: on each leg in the true wind direction measured now, with the favoured tack,
  starboard (S) or port (P), and whether it is a beat, reach or run (see below);
- **AWA / AWS / VMG / Leg time / ETA**, with an active polar: the apparent wind sailing each leg (on the
  tack sailed most), the speed made good along it, the time to sail it (HH:MM, hidden by
  default), and the arrival at each point, all at the
  polar speed with its performance factor in the TWS (see below);
- **Set**: the current measured now, relative to each leg, when it is known.

The TWA and set are the conditions on the boat **now, projected onto every leg** as if they hold
for the whole course. They are not a forecast: no GRIBs, weather models or tidal predictions are
used, so on a long course, or with the tide turning, the later legs may see quite different
conditions.

A leg is a **beat** when its TWA is within the tack (beat) angle, a **run** when it is beyond
the gybe angle, and otherwise a **reach**. The angles are `performance.beatAngle` and
`performance.gybeAngle`, published by e.g.
[signalk-polar-performance-plugin](https://www.npmjs.com/package/signalk-polar-performance-plugin);
without them, the active polar's best VMG angles in the TWS; and without a polar, 45° and 135°
(tacking and gybing through 90°). A beat or run is sailed as two tacks or gybes at those angles, split to make good the leg: the S (green) or P (red) is the tack sailed most, and is smaller and fainter the closer the leg
is to even on both.

Above the table are the totals for the course still to sail: the time beating, reaching and
running, and on port and starboard, and with a polar the time to sail it. Times are at the
active polar's speeds in the TWS; without a polar, the distance sailed is used instead.

With a polar, each leg is timed at the polar speed (STW) at the angle sailed, times the
performance factor. Its VMG is the leg's length over that time, and the AWA and AWS come from
the TWS and that STW. The ETA adds up the legs from now, on the active route; on any other
route the Time column is the time from its first point instead. The current is not allowed
for.

To review the course in another wind, untick **Live** and set the TWD and TWS, typing them or
with the − and + buttons (5° and 1 kn a press). The TWAs and totals update to match. Tick **Live** to go
back to the wind measured on the boat. Without a live wind, **Live** can't be ticked and the
wind can only be set by hand.

The current has its own **Live** box: untick it to set the set (the direction it flows
towards) and drift, typing them or with the − and + buttons (5° and 0.2 kn a press), and the
Set column shows that current against each leg instead.

**Activate** navigates the route shown, from its first point, through the server's Course API;
on the active route, **Deactivate** clears the course, and **<** and **>** move the point being
sailed to back or on one. Changing the course needs a login with write access.

On the active route, passed points are dimmed, the point being sailed to is highlighted, and the
distance remaining is shown. The highlighted row's figures (bearing, distance, TWA, polar figures
and current) are from the boat's position rather than the last point, in blue. Below the table, **Current** is the BTW, DTW and TWA to the point being sailed
to, as published by the server's Course API, or by a chart plotter over NMEA (e.g. 0183
`RMB`/`BWC`, NMEA 2000 PGN 129284), and shown on its own when there is no route; **Next** is the
heading (BTW), length (DTW) and TWA of the leg after it, as published by the plugin
(`navigation.racing.nextLegHeading`, `nextLegLength` and `nextLegTrueWindAngle`). A waypoint moved since the route
was made is flagged: the route keeps its own copy of the position, which is what is navigated to.
Next should match the row after the highlighted one. The point number and name stay in view when the table scrolls sideways.

When the current is known (`environment.current`, or the set and drift paths published by e.g.
signalk-derived-data), the Set column shows it as a blue arrow relative to each leg: up with the
leg, down against it, sideways across it, thicker the stronger it is, with the set and drift in its tooltip.

![Course page](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course.png)

*The course page sailing to the first point of the active route, in the live wind (TWD 045° at
13.2 kn), with no current known. Each leg is a beat, reach or run on its favoured tack, with the
apparent wind and VMG at the polar speed, and the ETA at each point. Above the table, the share
of the time on each kind of leg and tack, and the time to finish. Below it, the current point
and the next leg, matching row 2*

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course-phone.png" alt="Course page on a phone" height="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course-tablet.png" alt="Course page on a tablet" height="400">

*The course page on a phone and on a tablet in landscape, sailing to reefBoat, the first point of
Course 4A. The highlighted row's figures are from the boat, in blue; the table scrolls sideways
with the point number and name kept in view.*

## Theme examples

The course page from a test course on a tablet in landscape, in the Light theme, for reading in
sunlight, and the Night theme, dim red on black to keep night vision. Port and starboard stay
told apart in Night: port a deep red, starboard a brighter orange red.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course-light.png" alt="Course page in the Light theme" width="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course-night.png" alt="Course page in the Night theme" width="400">

_Moved from the README by Claude Code on behalf of @gregw._
