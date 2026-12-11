# The hull: bow and stern corners

signalk-racer measures the distance to the line from the **point of the hull nearest the
line**, and pings a line end at the **bow**. Both are found from `navigation.position`, which
is taken to be the **Consistent Common Reference Point (CCRP)**: midships on the centreline,
as Signal K defines it.

## The position is the CCRP

Since 2.31, signalk-server can correct `navigation.position` to the CCRP from where the GNSS
antennas are (Server → Settings → GNSS antenna positions). Set that up, with the boat's
length, and the position is the CCRP. If it is not set up, the position is wherever the
antenna is, which on most boats is within a few metres of the CCRP: racer no longer tries to
work out antenna offsets itself (2.0.1+).

## The hull

The hull is a triangle about the CCRP, pointing along the true heading (else the course over
ground):

| Point | Forward of the CCRP | To starboard |
|---|---|---|
| `bow` | LOA/2 | 0 |
| `starboardStern` | -LOA/2 | beam/2 |
| `portStern` | -LOA/2 | -beam/2 |

LOA is `design.length.overall` (or `design.length` as a number) and the beam `design.beam`,
or 0.36 of the length when that is not known. Without a length, or without any heading, the
CCRP is the only point.

## The distance to the line

The [approach](Start-VMG-Zone) is worked out from each of the three points, and the one with
the least distance to the line is used:
- Approaching the line, that is the bow.
- Sailing away from it, or along it, it is a stern corner.
- When OCS, it is the point furthest over the line, so the distance only turns positive
  once the whole hull is back behind it: you know you have fully ducked the line.

The point used, and the legs of its approach, are published as
`navigation.racing.startApproach`:

```json
{
  "ocs": false,
  "closestEnd": "port",
  "point": "portStern",
  "offset": {"forward": -5, "starboard": -1.8},
  "hull": {"length": 10, "beam": 3.6},
  "legs": [
    {"leg": "awayFromLine", "distance": 12},
    {"leg": "alongLine", "distance": 30, "towards": "stb"},
    {"leg": "toLine", "distance": 21}
  ]
}
```

- `offset` is the point used, in metres forward and to starboard of `navigation.position`.
- `legs` are in the order they are sailed, only those there are: back away from the line,
  along it into the start VMG zone, then up to the line.

A client drawing the line, such as the webapp's START page, draws the hull from the position
and the heading, and the legs from that offset. It works none of it out for itself, so the
drawing and the numbers always agree.

## Pinging an end

Pinging an end puts it at the bow, so the distance to the line goes straight to 0, from the
bow.

Reference implementation: `hullPoints()` and `approachFrom()` in signalk-racer
[`index.js`](https://github.com/gregw/signalk-racer/blob/main/index.js), tested by
`tests/racer-bow.test.js` and `tests/racer-line-view.test.js`.

_Written by Claude Code on behalf of @gregw._
