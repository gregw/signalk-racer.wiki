# Webapp

The racer webapp opens on a menu of four pages:

- **COURSE**: the [course review](#course-review) of the active route;
- **START**: the start line (select, set and adjust it), its visualisation with the time and
  distance to the line, and the start timer;
- **LAYS**: the [lay lines](Laylines#the-lays-page) into the waypoint being sailed to;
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
beside the time to start hides or shows the timer controls (turned off, with a note of who runs
the timer, while [another plugin's timer](Configuration#an-external-start-timer) is followed), and the one beside the DTL the line
selector and buttons. Both are hidden at first, and the browser remembers which are shown. With
both hidden, the page fits the window: the time to start at the top, TTL, TTB and DTL along the
bottom, and the drawing filling the space between; with either shown, the page scrolls.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-start-phone.png" alt="Start page with its controls hidden on a phone" height="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-start-tablet.png" alt="Start page with its controls hidden on a tablet" height="400">

*With 10s to the start, the boat is 50m behind a 113m line and 21m outside the start VMG zone
beyond its starboard end, with the wind top right: 24s to the line, so 14s late (TTB in amber).
The circle marks where it would get to at the gun.*

With the controls shown, on a phone, at the same moment: the timer controls above the drawing,
and the start line choice and the port and starboard end adjustments below it.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-start-timer.png" alt="Start page: timer and line visualisation" width="300">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-start-line.png" alt="Start page: line visualisation and line adjustment" width="300">

The webapp draws the line "line up": always horizontal, with the **port (pin) end to the left**
and the **starboard (committee boat) end to the right**. The course side of the line is therefore
always the **upper** half of the drawing and the pre-start side the lower half, so the arrow beside
the line length and start heading always points straight up. The drawing is scaled to fit the boat,
its approach legs, and the nearer end of the line with at least five boat lengths of it, as large
as they will go: the line along the top edge when the boat is behind it, along the bottom when
over, and any spare width spent showing more of the line. It zooms in steps of 1.25×, in only
when there is room for the next step, so it closes in as the boat does without pumping; between
steps the line holds still and the boat is seen to move. The line length and the heading to sail to cross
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

## LAYS page

The waypoint being sailed to, its lay lines and the approach to it: see
[Lay lines](Laylines#the-lays-page).

## VMG detail

The VMG page is laid out as a cross, matching the line drawing, showing for
each direction everything behind its best VMG: the sample percentile, the polar VMG, the polar
ratios, the tuned performance factor, any adjustment, the VMG now and the effective VMG. The
centre shows the wind, the performance factor and the pooled speed ratios. The directions the
time to line is built from are outlined. See [Start VMG](Start-VMG) for how these are worked out.

Speeds are in knots. The large number in each direction is its effective VMG: the best of the
best VMG, the VMG now and the floor. The row forcing it is in bold yellow, and the rows the best
VMG comes from in yellow.
Once the countdown reaches zero, the four directions are greyed: they are about the start,
which is over. They come back with the next countdown.

For after the start, the top of the centre, **To the waypoint**, shows closing on the point being
sailed to, whenever there is one:
- **BTW / DTW** to it;
- **VMC now**: the velocity made good on course, the SOG along the bearing to it (over the
  ground, current included, as that is what closes the distance);
- **Polar VMC**: the best VMC the active polar allows in the live wind (with its performance
  factor), and the **best heading / TWA** to sail for it, on the better tack;
- **Other tack**: the best on the other tack, when it closes at all: beyond the lay lines the
  two are close;
- **VMC ratio**: VMC now over polar VMC;
- **Time at polar VMC**: the DTW over the polar VMC, an estimate that assumes the polar VMC
  holds all the way, with a tack or gybe on the lay line where one is needed.

VMC is against the mark rather than the wind, so on a leg where the mark is not dead up or
downwind, the best heading is often not the best VMG angle.

![VMG page on a tablet](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-vmg-detail.png)

*The VMG page in a wide window, live: a 12.5 kn wind and the boat just behind the line. To the
course side and the port end, the tuned performance factor is learnt from 90 polar ratios (75%
weight); towards the starboard end and back from the course side none have been taken yet, so
the boat's pooled factor is used.*

## Course review

The course page is one window high. From the top:
- the route, chosen from the list (by name, the active one marked), with **Activate** and the
  **<** and **>** buttons;
- the wind and current the course is reviewed in;
- the detail table, scrolling in the room left, its point number and name pinned;
- the time and distance to sail: on the active route the time remaining, and the distance
  remaining / total;
- the share of the time beating, reaching, broad reaching and running, and on port and starboard.

The detail table has a row for every point of the active route, or of
any route chosen from the list, in the order it is sailed. The columns,
or pairs of them, are chosen from the ☰ menu top left; the choice is remembered in the
browser. All bearings are true.

- **BTW / DTW**: the bearing and distance to each point: from the boat to the point being
  sailed to, and from the previous point of the course to every other;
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

A reach with a TWA deeper than 120° is shown as **broad**: it is still sailed straight, not
gybed, but somewhere in there running sails may pay rather than reaching ones. The totals count
it on its own, as Broad.

Below the table are, with a polar, the time to sail and the distance: on the active route the
time remaining (the total would include legs already sailed, at the polar speed rather than as
sailed) and the distance remaining / total; on any other route the totals. Under them are the shares for the course still to sail:
the time beating, reaching, broad reaching and running, and on port and starboard. Times are at the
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

On the active route, passed points are dimmed and the point being sailed to is highlighted. The
highlighted row's figures (bearing, distance, TWA, polar figures
and current) are from the boat's position rather than the last point, in blue. A waypoint moved since the route
was made is flagged: the route keeps its own copy of the position, which is what is navigated to.
**update** puts the route's copy where the waypoint is now, and **all** does so for every moved
point of the route; on the active route the point being sailed to is set again, so the course
follows. It needs a login with write access.
The point number and name stay in view when the table scrolls
sideways, and the headings when it scrolls down.

When the current is known (`environment.current`, or the set and drift paths published by e.g.
signalk-derived-data), the Set column shows it as a blue arrow relative to each leg: up with the
leg, down against it, sideways across it, thicker the stronger it is, with the set and drift in its tooltip.

![Course page](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course.png)

*The course page sailing to NorthHead, the first point of the active route Cabbage Tree, in the
live wind (TWD 157° at 10.3 kn), with no current known. Each leg is a beat, reach or run on its
favoured tack, with the apparent wind and VMG at the polar speed, and the ETA at each point. Above
the table, the share of the time on each kind of leg and tack, and the time to finish. Below it,
the Current point and the Next leg, matching row 2*

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course-phone.png" alt="Course page on a phone" height="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course-tablet.png" alt="Course page on a tablet" height="400">

*The course page on a phone and on a tablet in landscape, sailing to NorthHead, the first point
of Cabbage Tree. The highlighted row's figures are from the boat, in blue; the table scrolls
sideways with the point number and name kept in view.*

## Theme examples

The course page on a tablet in landscape, in the Light theme, for reading in
sunlight, and the Night theme, dim red on black to keep night vision. Port and starboard stay
told apart in Night: port a deep red, starboard a brighter orange red.

<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course-light.png" alt="Course page in the Light theme" width="400">
<img src="https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course-night.png" alt="Course page in the Night theme" width="400">

_Moved from the README by Claude Code on behalf of @gregw._
