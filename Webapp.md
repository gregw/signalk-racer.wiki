# Webapp Start Line Visualisation

![Signalk Racer](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-webapp.png)

*The racer webapp: line adjustment, the approach to the line, best VMGs and the start timer*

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

See [Skip Widgets](Skip-Widgets) for a full description of the line visualisation.

## VMG detail

The "VMG detail" link under the VMG cross opens a page laid out as the same cross, showing for
each direction everything behind its best VMG: the sample percentile, the polar VMG, the polar
ratios, the tuned performance factor, any adjustment, the VMG now and the effective VMG. The
centre shows the wind, the performance factor and the pooled speed ratios. The directions the
time to line is built from are outlined. See [VMG](VMG) for how these are worked out.

_Moved from the README by Claude Code on behalf of @gregw._
