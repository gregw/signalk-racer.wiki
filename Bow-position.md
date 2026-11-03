# Finding the bow from navigation.position

signalk-racer (1.3.7+) measures every line distance from the **bow**. Any client that draws the
boat against the start line, such as the SKIP racer line view, must work out the bow the
**same way**, or the drawing and racer's numbers disagree by metres. This page describes the
process, so other plugins and webapps can follow it.

## Why it is not simple

Since signalk-server 2.31, `navigation.position` is not necessarily at the GPS antenna. The
server's GNSS correction (Server → Settings → GNSS antenna positions) can move it to the
**Consistent Common Reference Point (CCRP)**, which Signal K defines as **midships on the
centreline** (half of `design.length.overall` aft of the bow). This was seen on a real boat:
server 2.33 in `replace` mode with stale `sensors.gps.fromBow = 2` in the vessel settings.
Applying 2m to a midships position put the "bow" about 2.8m aft of the real bow.

## The process
Work out `{fromBow, fromCenter}` (metres from the bow, metres from the centreline, positive
to **starboard**) for the current `self.navigation.position`, in this order, re-evaluating
whenever any input changes:

1. **Corrected to the CCRP** → `{fromBow: LOA/2, fromCenter: 0}`, when either:
   - the position's `$source` ends in `.ccrp` (`both` mode), or
   - the position's `$source` matches a configured antenna, and `correction === 'replace'` with
     `status.active === true`.
2. **A configured antenna, not corrected** (correction `off`, or `replace`/`both` but not
   active, e.g. blocked by no length or no heading) → that antenna's `fromBow` and
   `fromCenter`. For **servers before 2.34**, negate `fromCenter`, because those versions took
   it as positive to **port** (2.34, [SignalK/signalk-server#2943](https://github.com/SignalK/signalk-server/pull/2943), flipped it to starboard without migrating
   configs).
3. **Otherwise** use `self.sensors.gps.fromBow` and `self.sensors.gps.fromCenter`, as published
   by the server (2.35+ keeps these describing where `navigation.position` is) or set by hand
   in the vessel settings.
4. **Otherwise** assume the CCRP: `{fromBow: LOA/2, fromCenter: 0}`. With no length either,
   treat the position as the bow.

Then: bow = position moved `fromBow` metres along the heading (true heading, else COG), and
`|fromCenter|` metres to port if `fromCenter > 0`, or to starboard if `< 0`.

## Where to get the inputs
signalk-racer is a server plugin, and reads these from server internals (`app.gnssOffsetCorrector.getStatus()`,
`app.config.settings.gnssSensors`, `app.config.version` and `app.deltaCache.canonicaliseSourceRef()`),
with a fall through to step 3 when any is missing. A webapp uses the HTTP API instead:
- **GNSS config and status:** `GET /signalk/v2/api/vessels/self/sensors/gnss` returns
  `{correction: 'off'|'replace'|'both', sensors: [{sensorId, $source, fromBow, fromCenter}],
  status: {mode, active, blocked?}}`. It is absent before 2.31 (404), in which case skip to
  step 3. It may need authentication on secured servers, so treat any failure as "absent".
  Poll it occasionally (e.g. every 30s), since `status.active` changes when heading drops out.
- **Server version:** `GET /signalk` → `server.version`.
- **Position source:** the `$source` of the `navigation.position` updates you already receive.
- **Matching sources:** N2K sources can appear as an address (`n2k.0`) or a CAN name
  (`n2k.c07891001cb84fb3`). The configured antennas use the CAN name. Map the address to its
  CAN name the way the server does (`buildSrcToCanonicalMap` in `src/deltacache.ts`): in
  `GET /signalk/v1/api/sources`, for each provider `label` and each device key `src` (skipping
  `type` and `label`), `${label}.${src}` maps to `${label}.${dev.n2k.canName}` where that
  CAN name is set. Compare both the raw and mapped forms.
- **Length:** `self.design.length.overall` (or `design.length` as a number).

## Don't
- Don't use `sensors.ais.fromBow`/`fromCenter` for your own vessel. The boat this came from
  receives its own AIS transmitter, which broadcasts a nonsense 97–100m antenna-to-bow distance.

## Test cases
These match signalk-racer's `tests/racer-bow.test.js`. Assume heading north, LOA 9.54m, and an
antenna configured at fromBow 1.5 / fromCenter 0.45 (starboard) on `n2k.c07891001cb84fb3`.

| Scenario | Bow from position |
|---|---|
| `replace` active, stale `sensors.gps` 2 / 0.2 | 4.77m forward, centreline |
| `both`, source `Gps.ccrp` | 4.77m forward |
| `both`, source `n2k.0` (uncorrected) | 1.5m forward, 0.45m to port |
| `replace` blocked, `sensors.gps.fromBow` null | 1.5m forward, 0.45m to port |
| server 2.33, correction `off`, antenna fromCenter -0.45 | 1.5m forward, 0.45m to port |
| unconfigured source, `sensors.gps` 2 / 0.2 | 2m forward, 0.2m to port |
| nothing configured, LOA 12m | 6m forward |
| nothing configured, no LOA | the position itself |

Reference implementation: `positionOffsets()` in signalk-racer [`index.js`](https://github.com/gregw/signalk-racer/blob/main/index.js).

_Written by Claude Code on behalf of @gregw._
