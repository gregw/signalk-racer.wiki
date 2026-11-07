# Webapp

The racer webapp opens on a menu of three pages:

- **START**: the start line (select, set and adjust it), its visualisation with the time and
  distance to the line, and the start timer;
- **VMG**: the [VMG detail](#vmg-detail) page, including adjusting the best VMGs;
- **COURSE**: the [course review](#course-review) of the active route.

## Start line visualisation

The start page on a phone: the start timer and its controls, then the line visualisation with
the time to line (TTL), time to burn (TTB, amber when late) and distance to line (DTL), then the line selector and the buttons to set, move, rotate
and swap the ends of the line. Here the wind is 20° to the right of square to the line, so the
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
Without those angles, a beat angle of 45° and a gybe angle of 135° (45° off dead downwind) are
used. Only the lay lines laid from behind the line are drawn: upwind, the close hauled ones;
downwind, the gybe angle ones; on a reach, one of each. In the screenshots above, the wind is
20° to the right of square, so the starboard tack lay lines (green) come back steeply from each
end, and the port tack ones (red) lie closer to the line.

The lay lines are only for reference. The time to line is worked out from the
[start VMG zone](Start-VMG-Zone), not from them.

See [Skip Widgets](Skip-Widgets) for a full description of the line visualisation.

## VMG detail

The VMG page is laid out as a cross, matching the line drawing, showing for
each direction everything behind its best VMG: the sample percentile, the polar VMG, the polar
ratios, the tuned performance factor, any adjustment, the VMG now and the effective VMG. The
centre shows the wind, the performance factor and the pooled speed ratios. The directions the
time to line is built from are outlined. See [Start VMG](Start-VMG) for how these are worked out.

![VMG page on a tablet](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-vmg-detail.png)

*The VMG page on a landscape tablet, with illustrative values: a 12 kn northerly and a line square
to it. Towards the course side the tuned factor (86%) has been learnt from 260 samples; towards the
starboard end there are only 60, so it is half the direction's own ratio and half the pooled 88%;
back from the course side has not been sailed, and a manual adjustment stands in*

## Course review

The course page has a row for every point of the active route, or of
any route chosen from the list, in the order it is sailed:

- **BTW / DTW**: the bearing and distance from the boat to each point;
- **Leg heading / length**: from the previous point of the course;
- **TWA**: on each leg in the true wind direction measured now, to starboard (S) or port (P),
  with whether it is a beat, reach or run;
- **Set**: the current measured now, relative to each leg, when it is known.

The TWA and set are the conditions on the boat **now, projected onto every leg** as if they hold
for the whole course. They are not a forecast: no GRIBs, weather models or tidal predictions are
used, so on a long course, or with the tide turning, the later legs may see quite different
conditions.

On the active route, passed points are dimmed, the point being sailed to is highlighted, and the
distance remaining is shown. The bearing and distance to the next point published by the server's
Course API, or by a chart plotter over NMEA (e.g. 0183 `RMB`/`BWC`, NMEA 2000 PGN 129284), are
shown below the table, and on their own when there is no route. A waypoint moved since the route
was made is flagged: the route keeps its own copy of the position, which is what is navigated to.
The next leg heading and TWA published by the plugin are also shown, and should match the row
after the highlighted one. The point number and name stay in view when the table scrolls sideways.

When the current is known (`environment.current`, or the set and drift paths published by e.g.
signalk-derived-data), the Set column shows it as a blue arrow relative to each leg: up with the
leg, down against it, sideways across it, thicker the stronger it is, with the drift over it.

![Course page](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-course.png)

*The course page, sailing to the first point of a route, with a simulated 1.6 kn current setting
195°, projected onto every leg: with the boat on the legs south, against it on the legs back north*

_Moved from the README by Claude Code on behalf of @gregw._
