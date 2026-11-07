# API

This plugin uses the following WebSocket-based PUT requests to Signal K model paths.

## `navigation.racing.setStartLine`

Used to **set** or **adjust** either end of the start line.

Payload:
```
{
  "end": "port" | "stb",             
  "position": "bow" | { "latitude": ..., "longitude": ... },  
  "delta": 10,                       
  "rotate": 0.1                      
}
```

- `end`: which end to modify.
- `position`: `"bow"` or `{ latitude, longitude }`.
- `delta`: distance in meters along bearing.
- `rotate`: angle in radians.


## `navigation.racing.setStartLineName`

Used to **select** which configured line is used, or to **deactivate** the line.

Payload:
```
{
  "startLineName": "club" | null,
  "active": true | false
}
```

- `startLineName`: a named line from the plugin configuration. `null`, empty or an unknown
  name selects the default line.
- `active`: `false` deactivates the line. Its ends, length, bearing, distance and times are
  published as `null`, and it is neither looked for nor calculated, until a line is selected
  again or an end of it is set (by `setStartLine` or a put to an end). The waypoints are left
  as they are, so the same line can be brought back. `true` without a `startLineName`
  reactivates the line that was selected.

The configured lines, the selected one and whether it is active are published at
`navigation.racing.lines` as `{pluginVersion, startLineName, active, lines: [{startLineName, startLineDescription}]}`.


## `navigation.racing.swapStartLine`

Used to **swap** the port (pin) and starboard (boat) ends of the line, reversing its bearing.
Takes no parameters. Collected VMG samples and any manual adjustments are exchanged along
with the ends rather than discarded, since reversing the bearing flips the sign of both VMG
components and so leaves every sample valid, just relabelled.


## `navigation.racing.setBestVmg`

Used to **adjust** or **reset** the best VMGs used to estimate the time to line.

Payload:
```
{
  "vmg": "toCourseSide" | "fromCourseSide" | "toPortEnd" | "toStbEnd",
  "value": 5.0,
  "delta": 0.0514,
  "command": "reset" | "clear"
}
```

- `vmg`: which best VMG to adjust. Optional for `reset`, which otherwise clears all four.
- `value`: absolute best VMG in `m/s`.
- `delta`: adjustment in `m/s` applied to the current best VMG.
- `command`: `"reset"` to clear the override and revert to the collected samples, or
  `"clear"` to throw away the collected samples themselves and start again.

An absolute value may also be put directly to `navigation.racing.bestVmg.<name>`.


## `navigation.racing.setStartTime`

Used to **start**, **sync**, **reset**, or **set a fixed start time**.

Payload:
```
{
  "command": "start" | "reset" | "sync" | "adjust" | "set",
  "delta": 30,
  "startTime": "2025-06-18T04:15:00Z"
}
```

## `GET /plugins/signalk-racer/settings`

The plugin's display settings, for the webapp and any other client drawing the line:

```
{
  "showLaylines": true,
  "startVmgZoneAngle": 60
}
```

`startVmgZoneAngle` is in degrees; it is also published as `navigation.racing.startVmgZone.angle`.

The OpenAPI description is in [`openapi.json`](https://github.com/gregw/signalk-racer/blob/main/openapi.json).

_Moved from the README by Claude Code on behalf of @gregw._
