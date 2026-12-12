# Configuration

You can configure the plugin via the Signal K web interface or by editing `settings.json` manually.

## Parameters

| Parameter                 | Description                                                             | Default       |
|---------------------------|-------------------------------------------------------------------------|---------------|
| `startLineStb`            | Name of the waypoint for the starboard (committee boat) end of the line | `"startBoat"` |
| `startLinePort`           | Name of the waypoint for the port (pin) end of the line                 | `"startPin"`  |
| `timer`                   | Initial time for the race timer (in seconds)                            | `300`         |
| `timerSource`             | Whose start timer to use: `auto` follows [another plugin's](#an-external-start-timer) while it publishes, `external` always follows it, `racer` ignores it | `"auto"` |
| `period`                  | How often to update values (in milliseconds)                            | `1000`        |
| `updateStartLineWaypoint` | Should the waypoints be updated if the line is set/adjusted             | `true`        |
| `createStartLineWaypoint` | Should the waypoints be created if the line is set                      | `true`        |
| `minEffectiveVmg`         | Floor under each effective VMG used for time to line (in knots)         | `0.5`         |
| `minSog`                  | Minimum SOG for a VMG sample to be taken (in knots)                     | `1.0`         |
| `minVmg`                  | Minimum VMG component for a sample in that direction (in m/s)           | `0.01`        |
| `maxDistance`             | Maximum distance from the line or zone for a VMG sample (in m)          | `2000`        |
| `maxSamples`              | VMG samples kept for each direction                                     | `600`         |
| `percentile`              | Percentile of the samples used for each best VMG (0-1)                  | `0.9`         |
| `maxSampleAge`            | Minutes after which VMG samples are discarded                           | `10`          |
| `maxPolarRatio`           | Percentage of the polar above which a VMG sample is discarded (motoring) | `120`        |
| `startVmgZoneAngle`       | Angle of the [start VMG zone](Start-VMG-Zone)'s edges, in degrees below the line's extension off each end | `60` |
| `showLaylines`            | Draw the lay lines to each end of the line in the [webapp](Webapp#lay-lines)'s line view, from `performance.beatAngle`, `performance.gybeAngle` (45° off the wind when not published) and the TWD | `true` |
| `clearance`               | Boat lengths behind the line that a boat outside the [start VMG zone](Start-VMG-Zone), or OCS, approaches the zone from | `2` |
| `usePolars`               | Use the active polar from signalk-polar-management, when installed      | `true`        |
| `nearLineDistance`        | Distance to line within which it is calculated without a countdown (nm) | `1`           |
| `lines`                   | Array of named lines                                                    | null          |

## An external start timer

Another plugin can run the start timer:
- a Garmin race timer through
  [signalk-garmin-race-timer-plugin](https://github.com/afds/signalk-garmin-race-timer-plugin),
  publishing `navigation.racing.startTime`, `timeToStart` and `status`;
- [signalk-racing-calculator](https://github.com/atomberg/signalk-racing-calculator), publishing
  `navigation.racing.timeToStart` and `raceStatus`, but no start time: racer works it out from
  the time to start.

Racer follows any of these not published by racer itself (by their `$source`), and the time to
line, time to burn and the VMGs run off that timer:
- a `status` of `countdown`, or a `raceStatus` of `pre-start`, counts down to its start time;
  `countdownPaused` or `setup` is a stopped timer; `racing` and `raceFinished` are past the gun. Without a `status`, a start time to come counts
  down, and one gone is the gun;
- racer publishes no `startTime` or `timeToStart` of its own: the other timer's are on the paths;
- racer's timer commands are refused, and the other timer's `$source` is published on
  `navigation.racing.timerSource`, so the [webapp](Webapp) turns its timer controls off and
  says who runs the timer.

With `timerSource` set to `auto`, once the other timer has been silent for 5 seconds, racer's own
takes over from where the countdown had got to, and its controls come back. With `external`,
racer never takes over; with `racer`, another timer is ignored, and the two would fight over the
paths.

To try this without a Garmin display, [`tools/external-timer.js`](https://github.com/gregw/signalk-racer/blob/main/tools/external-timer.js)
in the repository publishes over the server's websocket what either plugin would, with keys to
pause, go silent, reset and restart:
```
SIGNALK_TOKEN=<token> node tools/external-timer.js [--as garmin|calculator] [--minutes 5]
```
The token needs write permission: the `JAUTHENTICATION` cookie of a browser logged in to the
server as admin (DevTools, Application, Cookies), or a device token.

_Moved from the README by Claude Code on behalf of @gregw._
