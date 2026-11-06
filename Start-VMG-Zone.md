# Start VMG Zone

## In short

The start VMG zone is **not** simply marked by the lay lines to the pin and the committee boat.
Rather, it is the area from which a boat will sail its best VMG to the line, and outside it the
best approach is to first sail along the line to the zone, rather than laying an end from far
away and arriving at it on a long final leg (risking barging at the committee boat, or being
shut out at the pin). So the zone doesn't define
where a boat *can* sail to the line from; it defines where a boat likely *wants* to stop sailing
along the line and start sailing to it, when starting.

Inside the zone only the distance across to the line counts towards the time to line; outside
it, the boat first sails along the line to the zone (see
[Algorithms](Algorithms#time-to-line-navigationracingtimetoline)).

Its edges come from the boat's tack and gybe angles and the true wind:

- **Edges:** the zone is always a trapezoid: the line, and one edge off each end. Each edge is
  the lay line through that end of the tack or gybe a boat beyond the end turns on to, to sail
  its best VMG to the line.
- **Mode, not track:** a boat beyond an end sails its best VMG along the line towards the zone.
  Where the tack or gybe laying the end is close to that course, as when it is knocked onto a
  heading nearly along the line, the boat is already in that mode, and switches to sailing to
  the line early: the edge is flat.
- **Cap:** the zone is **never flatter than a configurable cap** (`startVmgZoneCap`, initially
  35°). A lay line close to parallel with the start line is real, but it should not have a boat
  commit to the line from far away.
- **Time to line:** an L: along the line out to the zone at the best VMG along the line, then
  across to the line at the best VMG towards the course side.

Upwind or downwind on a square line, the edges are the lay lines. On a biased line the two ends
differ: the end laid on the knocked tack has a flatter edge, often at the cap.

The beat and gybe angles are **trusted, not checked**: if another plugin publishes them, racer
uses them as they are. Tuning them to the boat is that plugin's job.

There is no zone on the course side: an [OCS](#ocs-before-the-start) boat is charged the time
to get back behind the line and then start from there.

## Inputs

| Input       | Path                               | Notes                                                   |
|-------------|------------------------------------|---------------------------------------------------------|
| Beat angle  | `performance.beatAngle`            | TWA for the best VMG upwind: half the tacking angle      |
| Gybe angle  | `performance.gybeAngle`            | TWA for the best VMG downwind: 180° less half the gybing angle |
| True wind   | `environment.wind.directionTrue`   | Already used for the line bias and next leg TWA         |

The angles are published by e.g.
[signalk-polar-performance](https://www.npmjs.com/package/signalk-polar-performance), from the
polar and the true wind speed. When they are not available:

1. with a polar (see [VMG](VMG)), racer finds them itself, with the same heading search it uses
   for the polar VMGs;
2. otherwise the zone stays at the default fixed 45° at both ends.

The zone can be kept at the default fixed 45° by turning off `useTackGybeAngles`
([Configuration](Configuration)).

Before the start a boat is often sailing below its best, but the zone is about the mode the boat
will sail in, so the angles are used as published, before and after the gun.

## Geometry

![The start VMG zone](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-zone-geometry.png)

The line is drawn as the webapp draws it: pin (port end) to the left, committee boat (starboard
end) to the right, course side up. Angles are measured in this frame:

- **up** is perpendicular to the line, towards the course side;
- a heading **h** is measured from up, positive towards the starboard end;
- the wind **w** is the direction the true wind comes *from*, measured the same way: 0° is a
  square beat, ±90° is wind along the line, 180° is a square run;
- **θ** is the zone edge's angle below the line's extension, beyond an end: 90° is straight down
  from the end, and the edge is never flatter than the cap (`startVmgZoneCap`, 35°).

### The zone edge

The headings a boat sails its best VMG on are close hauled on each tack and at the gybe angle on
each gybe, and straight up when its TWA is between the beat and gybe angles:

```
tacks:  w − beat,  w + beat
gybes:  w + 180 − (180 − gybe),  w + 180 + (180 − gybe)
up:     0, when beat ≤ |w| ≤ gybe
```

A heading 90° or more from up makes no progress towards the line, and is dropped. A boat beyond
the pin turns in towards the starboard end, so its edge comes from the headings with h > 0; a
boat beyond the committee boat, from those with h < 0. Of those, the edge comes from the heading
**closest to sailing along the line**, the one the boat is nearest to already sailing:

```
θpin  = max(cap, 90° − hR)      hR: the largest h > 0
θboat = max(cap, 90° + hL)      hL: the most negative h < 0
```

With no such heading, θ = 90°: the boat sails along to the end before turning to the line.

### Time to line

For a boat a distance **p** below the line's extension and **o** beyond the end (negative when
inside the span of the line):

```
along = max(0, o − p / tan θ)
TTL   = along / vmgAlong + p / vmgToCourseSide
```

with the effective VMGs: `vmgAlong` is the `toPortEnd` or `toStbEnd` [VMG](VMG) towards the
end, and `vmgToCourseSide` the best VMG towards the course side. At θ = 45° this is the default
fixed 45° calculation.

### Why a cap, and why 35°

The zone edge is not a track: it marks where a boat turns from sailing along the line to
sailing its best VMG to it. A lay line nearly parallel with the start line would have a boat
commit to the line from far away, on a long final leg that shifts and current will spoil, and
its time to line would rest on that leg.

The cap is below the default fixed 45° because a boat that can't point high, tacking through 110° say,
sails a flatter line to the line, and so switches from sailing along the line to sailing its
best VMG to the line further out than 45°. At 35°, its lay lines are used as they are. The cap
is configurable (`startVmgZoneCap`, see [Configuration](#configuration)).

A cap of 45° keeps the zone no wider than the default fixed 45°; a cap of 90° gives a zone of just the
line's span.

### Smoothness

Tacks and gybes are always candidates, whether or not straight up can be sailed, so nothing
changes as the wind crosses the beat or gybe angle: the edges move smoothly with the wind.

One step remains. When the wind is so far round that the tack or gybe laying an end lies along
the line itself (a bias of 90° less the beat angle: 50° for boat A below, 35° for B), that
heading stops making progress towards the line, and the edge steps from the cap to a steeper
heading or 90°. It is a real change of mode, beyond it the boat can no longer lay the end from
outside, but it only happens on a line laid nearly along the wind.

## Worked examples

Two boats, neither of which tacks through 90°:

| Boat | Tacks through | Gybes through | Beat angle | Gybe angle |
|------|---------------|---------------|------------|------------|
| A    | 80°           | 80°           | 40°        | 140°       |
| B    | 110°          | 60°           | 55°        | 150°       |

A is a close-winded boat with a deep running angle; B is a boat that points poorly and can't run
very deep, such as a multihull or a sportsboat with an asymmetric spinnaker. In each diagram:

- A's zone edges are solid blue, and B's dashed orange;
- the faint grey line off each end is the default fixed 45° zone, for comparison;
- each edge's angle is listed along the bottom.

Angles are the zone edge's angle below the line's extension, not the heading: A tacks through
80°, so it sails 40° either side of the wind, and on a square beat its lay lines are 40° from
perpendicular to the line, or 50° below its extension.

### Square beat (w = 0°)

![Square beat](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-zone-square-beat.png)

| Boat | End  | Laid on        | Lay line | Edge |
|------|------|----------------|----------|------|
| A    | pin  | port tack      | 50°      | 50°  |
| A    | boat | starboard tack | 50°      | 50°  |
| B    | pin  | port tack      | 35°      | 35°  |
| B    | boat | starboard tack | 35°      | 35°  |

A points high, so its lay lines are steeper than 45°, and its zone narrower than the default fixed 45°. B
tacks wide, so its lay lines are flatter, right at the 35° cap, and its zone is wider than
the default fixed 45°.

For a boat 100 m below the line and 150 m beyond the committee boat, the leg along the line out
to the zone is:

| Edge        | p / tan θ | Along-line leg |
|-------------|-----------|----------------|
| Default fixed 45° | 100 m | 50 m       |
| A: 50°      | 84 m      | 66 m           |
| B: 35°      | 143 m     | 7 m            |

From 150 m beyond the end, B's starboard tack nearly lays the committee boat. With a 45° cap it
would be charged 50 m along the line, as with the default fixed 45°.

### Beat, wind 15° towards the pin (w = −15°)

![Pin biased beat](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-zone-pin-biased-beat.png)

| Boat | End  | Laid on                  | Lay line | Edge |
|------|------|--------------------------|----------|------|
| A    | pin  | port tack (lifted)       | 65°      | 65°  |
| A    | boat | starboard tack (knocked) | 35°      | 35°  |
| B    | pin  | port tack (lifted)       | 50°      | 50°  |
| B    | boat | starboard tack (knocked) | 20°      | 35°  |

The wind has backed, so the pin is upwind. Port tack, laying the pin, is lifted towards square
to the line: its edge is steeper. Starboard tack, laying the committee boat, is knocked onto a
heading closer to along the line: a boat beyond the committee boat sailing along the line is
already nearly on it, so its edge is flatter, and B's is at the cap.

### Beat, wind 30° towards the committee boat (w = +30°)

![Boat end biased beat](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-zone-boat-biased-beat.png)

| Boat | End  | Laid on                  | Lay line | Edge |
|------|------|--------------------------|----------|------|
| A    | pin  | port tack (knocked)      | 20°      | 35°  |
| A    | boat | starboard tack (lifted)  | 80°      | 80°  |
| B    | pin  | port tack (knocked)      | 5°       | 35°  |
| B    | boat | starboard tack (lifted)  | 65°      | 65°  |

The wind has veered, the mirror of the last example and further. Starboard tack, laying the
committee boat, is lifted nearly square to the line. Port tack, laying the pin, is knocked
nearly onto the line itself: B's port tack lay line is only 5° off it. Both boats' pin edges are
at the cap: beyond the pin, sailing along the line is all but sailing close hauled on port, so a
boat there is already in the mode it will lay the pin in.

### Square run (w = 180°)

![Square run](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-zone-square-run.png)

| Boat | End  | Laid on         | Lay line | Edge |
|------|------|-----------------|----------|------|
| A    | pin  | starboard gybe  | 50°      | 50°  |
| A    | boat | port gybe       | 50°      | 50°  |
| B    | pin  | starboard gybe  | 60°      | 60°  |
| B    | boat | port gybe       | 60°      | 60°  |

A runs deep, gybing through 80°, so its zone matches its upwind one. B gybes through only 60°,
so downwind its zone is narrower than A's: the reverse of upwind.

### Reach, wind along the line from the committee boat (w = +90°)

![Square reach](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-zone-square-reach.png)

| Boat | End  | Laid on          | Lay line | Edge |
|------|------|------------------|----------|------|
| A    | pin  | starboard tack   | 40°      | 40°  |
| A    | boat | starboard gybe   | 40°      | 40°  |
| B    | pin  | starboard tack   | 55°      | 55°  |
| B    | boat | starboard gybe   | 30°      | 35°  |

Straight up is a beam reach. Beyond the pin, sailing along the line is dead upwind, so a boat
there is beating, and lays the pin close hauled; beyond the committee boat it is dead downwind,
so the boat is running, and lays the committee boat at its gybe angle. B points poorly, so its
pin edge is steeper; its narrow gybing angle puts its committee boat edge at the cap.

### Broad reach, wind from 145° (w = +145°)

![Broad reach](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-zone-broad-reach.png)

| Boat | End  | Laid on         | Lay line | Edge |
|------|------|-----------------|----------|------|
| A    | pin  | starboard gybe  | 85°      | 85°  |
| A    | boat | port gybe       | 15°      | 35°  |
| B    | pin  | straight up     | 90°      | 90°  |
| B    | boat | port gybe       | 25°      | 35°  |

Straight up is a TWA of 145°. Beyond the committee boat, sailing along the line is a broad reach
for both boats, and the port gybe laying the committee boat is close to that course, so both
edges there are at the cap. Beyond the pin, sailing along the line is a close reach: A turns
onto its starboard gybe, nearly straight up, and B, which can sail straight up, turns square to
the line.

### Summary

| Start                             | A: pin | A: boat | B: pin | B: boat |
|-----------------------------------|--------|---------|--------|---------|
| Square beat                       | 50°    | 50°     | 35°    | 35°     |
| Beat, 15° towards the pin         | 65°    | 35°     | 50°    | 35°     |
| Beat, 30° towards the boat end    | 35°    | 80°     | 35°    | 65°     |
| Square run                        | 50°    | 50°     | 60°    | 60°     |
| Reach along the line              | 40°    | 40°     | 55°    | 35°     |
| Broad reach, 145°                 | 85°    | 35°     | 90°    | 35°     |

## OCS before the start

![OCS before the start](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-zone-ocs.png)

There is **no start VMG zone on the course side**. A boat on the course side of the line, or of its
extensions, before the start has to get back behind the line and then start like any other:

1. **Away:** best VMG away from the course side (`fromCourseSide`), back across the line or its
   extension, out to a clearance behind the line;
2. **Into the zone:** from there, as before the start: along the line into the zone if it is
   beyond an end, then
3. **To the line:** best VMG to the line.

```
TTL(ocs) = (c + clearance) / vmgFromCourseSide  +  TTL(o, clearance)
```

where **c** is the distance on the course side of the line (or its extension), and
`TTL(o, clearance)` is the ordinary pre-start time to line from a point `clearance` behind the
line, at the boat's own distance **o** beyond the end. The clearance is room to turn and build
speed: `ocsClearance` boat lengths (3 by default), from `design.length.overall`, or 10 m a length
when the length is not known.

## Published paths

| Path                                          | Description                                                  | Units |
|-----------------------------------------------|--------------------------------------------------------------|-------|
| `navigation.racing.startVmgZone.portAngle`    | The transition line at the pin: its angle θ below the line's extension beyond the pin | `rad` |
| `navigation.racing.startVmgZone.stbAngle`     | The transition line at the committee boat: its angle θ below the line's extension beyond the boat | `rad` |
| `navigation.racing.startVmgZone.ocsClearance` | How far behind the line an OCS boat returns to               | `m`   |
| `navigation.racing.effectiveVmg.awayFromLine` | When OCS, the VMG of the leg back away from the course side  | `m/s` |

With the line drawn pin left, committee boat right and course side up, the transition line at
the pin runs down and to the left from the pin at `portAngle` below the horizontal, and the one
at the committee boat down and to the right at `stbAngle`. The zone is between them, below the
line. The webapp's line view, and Skip, draw the zone from these.

## Configuration

| Parameter           | Description                                                                 | Default |
|---------------------|-----------------------------------------------------------------------------|---------|
| `useTackGybeAngles` | Take the zone from the tack and gybe angles, rather than the default fixed 45° | `true`  |
| `startVmgZoneCap`   | The flattest a transition line can be, below the line's extension (degrees) | `35`    |
| `ocsClearance`      | Boat lengths behind the line an OCS boat returns to                         | `3`     |

## Limits of the model

- **The L is an approximation.** A boat outside the zone is charged an along leg then an across
  leg. A real boat sails a diagonal, which is quicker, most of all on a reach.
- **A flat edge charges the best VMG.** A boat inside a flat edge, on a knocked tack, is charged
  the best VMG towards the course side, though its tack makes less. The zone says which mode the
  boat is in, not how fast that mode closes the line.
- **Wind shifts** move the zone smoothly, apart from the step described under Smoothness. The published wind may
  still need damping for the drawing, though not for the time to line, where the [VMG](VMG)
  samples already damp.

## Notes

- **Clearance:** `ocsClearance` boat lengths is the room to turn and get back up to speed; the
  turn itself is not timed.
- **After the gun** an OCS boat must return the same way, so the same calculation applies; the
  time to burn is then meaningless.
- **Laylines to a mark:** the same lay line maths applies to
  [laylines to a mark](https://github.com/gregw/signalk-racer/issues/4): a mark is a line of
  zero length.

_Written by Claude Code on behalf of @gregw._
