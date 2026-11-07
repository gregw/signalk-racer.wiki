# Start VMG Zone

The start VMG zone is a simple model used to estimate the time to line
(`navigation.racing.timeToLine`) and the distance to line (`navigation.racing.distanceStartline`).
It is not made of lay lines, and it doesn't say where a boat can sail from. It marks where a
boat is likely to be sailing its best VMG to the line. Outside the zone, a boat is likely to be
sailing its best VMG to the zone first, which is usually the most strategic approach (it avoids
barging, for example), not the quickest.

![The start VMG zone](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-vmg-zone.png)

## The zone

The zone lies behind the line, between a line off each end at `startVmgZoneAngle` (60° by
default) below the line's extension. A steeper angle means fewer boats are expected to aim for
the ends: at 45° every boat is assumed to be heading straight for the committee boat or the pin
on a square beat, but many head for the middle of the line. At 90° the zone is just the span of
the line.

Set the angle for how you like to start:

- **Middle of the line** (more than 45°, such as the 60° default): you expect to approach the
  middle of the line, away from the crowd at the ends. A boat a little beyond an end is
  expected to sail back towards the line's span before going for the line.
- **Competing for the committee boat** (45°): you are prepared to sail straight at an end, as
  if on a square beat's lay line to it, so a boat that far beyond the end is still sailing its
  best VMG to the line.
- **Comfortable barging** (less than 45°): you are happy to come in from beyond the
  committee boat end, above the lay line, and reach down the line at the gun, so even a boat
  well beyond the end is expected to head straight for the line.

The angle doesn't follow the wind or the boat's tack and gybe angles: the model is an estimate
of what a boat is likely to do, and a fixed angle keeps it steady and predictable as the wind
shifts.

## Inside the zone

Inside the zone, the distance to line is the perpendicular distance to the line, and the time to
line is that distance divided by the effective VMG to the line (`toCourseSide`).

## Outside the zone

A boat outside the zone approaches it from a **clearance** behind the line: `clearance` boat
lengths (2 by default), from `design.length.overall`, or 10 m a length when that isn't known.
Its approach has up to three legs:

1. **Back from the line**, if it is closer to the line than the clearance, at the effective VMG
   away from the line (`fromCourseSide`).
2. **Along the line into the zone** at that depth, at the effective VMG along the line towards
   the other end.
3. **Up to the line**, at the effective VMG to the line.

The distance to line is the total of the legs. Each leg is a distance to be made good, not the
track a boat sails.

## OCS

There is no zone on the course side. A boat on the course side of the line, or of its
extension, has the same legs, starting with getting back behind the line. Its distance to line
is negative: how far it is over the line.

## Closer to the line than the clearance

![Closer to the line than the clearance](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/start-vmg-zone-edge-cases.png)

The clearance only applies outside the zone. Near an end the zone's edge is closer to the line
than the clearance, and a boat goes back only as far as the zone's edge (boats 2 and 3). Within
the line, the zone's edge is the line itself, so an OCS boat just gets back behind it (boat 4),
and a boat inside the zone sails straight to the line however close it is (boat 5).

So the back leg shrinks to nothing at the zone's edge and at the line, and the distance and
time to line never jump as a boat crosses either of them.

## Published paths

| Path | Description | Units |
|------|-------------|-------|
| `navigation.racing.startVmgZone.angle` | Angle of the zone's edges, below the line's extension off each end | `rad` |
| `navigation.racing.startVmgZone.clearance` | How far behind the line a boat outside the zone, or OCS, approaches the zone from | `m` |
| `navigation.racing.effectiveVmg.awayFromLine` | VMG the leg back from the line is divided by; 0 when there is no such leg | `m/s` |
| `navigation.racing.effectiveVmg.alongLine` | VMG the leg along the line is divided by; 0 when there is no such leg | `m/s` |
| `navigation.racing.effectiveVmg.toLine` | VMG the leg up to the line is divided by | `m/s` |

How the effective VMGs are worked out is described in [Start VMG](Start-VMG).

## Configuration

| Option | Description | Default |
|--------|-------------|---------|
| `startVmgZoneAngle` | Angle of the zone's edges, in degrees below the line's extension off each end | `60` |
| `clearance` | Boat lengths behind the line that a boat outside the zone, or OCS, approaches the zone from | `2` |
