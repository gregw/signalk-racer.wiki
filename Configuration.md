# Configuration

You can configure the plugin via the Signal K web interface or by editing `settings.json` manually.

## Parameters

| Parameter                 | Description                                                             | Default       |
|---------------------------|-------------------------------------------------------------------------|---------------|
| `startLineStb`            | Name of the waypoint for the starboard (committee boat) end of the line | `"startBoat"` |
| `startLinePort`           | Name of the waypoint for the port (pin) end of the line                 | `"startPin"`  |
| `timer`                   | Initial time for the race timer (in seconds)                            | `300`         |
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

_Moved from the README by Claude Code on behalf of @gregw._
