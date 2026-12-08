# signalk-racer

A Signal K server plugin for sail racing starts: a server side start timer, a start line from
waypoints, and the distance, time to line and time to burn from the bow. See the
[README](https://github.com/gregw/signalk-racer#readme) for an overview.

## Using the plugin
- [Signal K Paths](Signal-K-Paths) published by the plugin
- [Configuration](Configuration) parameters
- [Skip Widgets](Skip-Widgets)
- [Webapp](Webapp) start line visualisation

## How it works
- [Algorithms](Algorithms) for the line, distance, time to line and time to burn
- [Start VMG](Start-VMG): the best, effective and polar VMGs used for the time to line
- [Start VMG Zone](Start-VMG-Zone): the zone used to estimate the time to line
- [Lay lines](Laylines): the distance and time to the lay lines into the next point, and the LAYS page
- [Bow position](Bow-position) and the server's GNSS (CCRP) correction
- [API](API) for setting the line, timer and VMGs

## Contributing
- [Development](Development)
- [Releasing](Releasing)

_Written by Claude Code on behalf of @gregw._
