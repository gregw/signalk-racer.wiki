# Start VMG

This page is about the special case of sailing in the start area before the start. Until the
gun, a boat is not sailing a course to a mark: it is manoeuvring behind the line, and the
direction it needs to sail depends on where it is relative to the line, not on the wind alone.
So racer measures velocity made good (VMG) relative to the start line, and uses it to estimate
the time to line: the distance to the line divided by a VMG.

This page describes how racer works out those start VMGs, from the samples alone and, since
2.0.0, from the boat's polars.

In short, the **effective VMG** in a direction is the best of:

- the **best VMG**: 
  + with a polar, the polar VMG for the current wind times a performance factor
    tuned by recent sailing. Recent sailing is measured over the ground in today's conditions,
    so it allows for things the polar does not, such as current, sea state, crew and sail
    choice; 
  + without one, a high percentile of the recent samples (or a manual
      adjustment in place of either);
- the VMG the boat is **achieving right now**;
- a **minimum**, `minEffectiveVmg` (0.5 kn), so there is always an estimate.

The webapp's VMG detail page shows each of these for the four directions. The large number is
the effective VMG, and what is forcing it is highlighted in yellow. The directions outlined in
yellow are the legs the time to line is built from:

![VMG detail page](https://raw.githubusercontent.com/gregw/signalk-racer/main/images/racer-vmg-detail.png)

> **Status:** sections marked **Current** describe how racer works without a polar, and how
> it has worked since 1.3. **Using the boat's polars** is new in 2.0.0.

## The four directions

Every VMG is measured relative to the start line, not to the wind. There are four directions:

| Name             | Direction                                               | Used for                              |
|------------------|---------------------------------------------------------|---------------------------------------|
| `toCourseSide`   | Across the line, towards the course side                | The leg to the line                   |
| `fromCourseSide` | Across the line, back from the course side              | The leg back from the line, or back behind it when OCS |
| `toPortEnd`      | Along the line, towards the port end (pin)              | The leg out to the zone at the boat end |
| `toStbEnd`       | Along the line, towards the starboard end (boat)        | The leg out to the zone at the pin end  |

The time to line follows up to three legs: back to the clearance behind the line, along the line
into the [start VMG zone](Start-VMG-Zone) (if the boat is outside it), then across to the line. See [Algorithms](Algorithms#time-to-line-navigationracingtimetoline).
Each leg is divided by the VMG for its direction.

## Collected samples (Current)

On each position update while the line is [in play](Algorithms#distance-to-start-line-navigationracingdistancestartline),
the boat's COG and SOG are split into a component across the line and a component along it.
Each positive component is a sample for its direction, so a boat sailing diagonally adds a
sample to two directions.

- A sample is not taken when SOG is below `minSog` (default 1 kn), or when the boat is more
  than `maxDistance` (default 2000 m) from the line or its zone.
- A component at or below `minVmg` (default 0.01 m/s) is not a sample for that direction.
- Each direction keeps its last `maxSamples` (default 600) samples. At one update a second,
  that is the last 10 minutes or more spent sailing in that direction.
- Samples are measured over the ground (COG/SOG), so any current is included.
- Samples older than `maxSampleAge` (10 minutes) are discarded, so speeds from before the
  pre-start, such as motoring out, age out.
- All samples are discarded when the line changes, and by the `clear` command. Swapping the
  ends of the line keeps them, relabelled, since every sample is still valid.

## Best VMG (Current)

`navigation.racing.bestVmg.<direction>` is the boat's estimated best VMG in each direction:

```
bestVmg = override, if set
        = percentile(samples, percentile)     otherwise (0 with no samples)
```

- `percentile` is a configuration parameter (default 0.9, the 90th percentile). The samples
  for the direction are sorted, and the one 90% of the way up is taken: 90% of the samples are
  at or below it, 10% above.
- A percentile is used rather than an average or the maximum, as a pre-start is full of
  deliberately slow sailing: luffing, slowing and waiting. An average would be dragged down by
  it, and so would make the time to line too long. The 90th percentile ignores the slow sailing
  and reflects the boat when it is being sailed properly, while the top 10%, a gust or a surf,
  do not set it either.
- For example, with 200 samples towards the course side, from 1.2 kn while luffing to 5.1 kn
  in one gust, with most good beats between 4.0 and 4.4 kn, the 90th percentile is about 4.3 kn.
- It is history only: it does not include the VMG the boat is sailing right now.
- It can be adjusted manually through [`setBestVmg`](API#navigationracingsetbestvmg), or a put to the
  path itself. An adjustment replaces the percentile, and is published at
  `navigation.racing.bestVmg.<direction>.override` (`null` when there is none).
  Adjustments are cleared when the start timer reaches zero, when the line changes, and by
  the `reset` command.
- All four are always published.

## Effective VMG (Current)

`navigation.racing.effectiveVmg.toLine`, `.alongLine` and `.awayFromLine` are the VMGs the time
to line is actually divided by. Each one first picks the best VMG for the direction of its leg:

- `toLine`: `toCourseSide`
- `alongLine`: `toStbEnd` when the pin is the closest end, `toPortEnd` when the boat end is
- `awayFromLine`: `fromCourseSide`, for the leg back away from the line, when OCS or outside
  the zone and shallower than the clearance (see
  [Outside the zone](Start-VMG-Zone#outside-the-zone)); 0 otherwise

and then:

```
effectiveVmg = max(bestVmg, currentVmg, minEffectiveVmg)
```

- `currentVmg` is the boat's VMG in that direction right now, from COG/SOG. It wins when it
  is better, as the boat beating the estimate is hard evidence. After a leg back to the
  clearance, it is not used for `toLine`, as that leg is sailed later, back up from the clearance. A boat luffing to kill time
  does not change the time to line, as the best VMG still holds.
- `minEffectiveVmg` (default 0.5 kn) is a floor, so that a direction with no samples, or a
  drifting boat, still gives a time. It is not applied to `alongLine` when the boat is inside
  the zone, as there is then no along-line leg (`alongLine` is 0).
- They are only published while the line is in play.

## Using the boat's polars (2.0.0)

The collected samples do not work well when:

1. there was no time for practice approaches before the start;
2. the wind has changed since the samples were taken;
3. the boat has not sailed in every direction needed (for example back from the course side).

The boat's polars can fill these gaps. But polars are often optimistic, and in a crowded
pre-start, with dirty air and manoeuvring, a boat rarely sails to them. A simple
`bestVmg = max(polarVmg, percentile)` would let an optimistic polar always win, so the time to
line would be too short and the boat late. Instead, racer starts from the performance
factor set in polar management (how well the boat is expected to sail to its polar), tune it
for each direction from how the boat is actually sailing today, and apply that tuned factor to
the polar for the current wind.

### Polar VMG in a direction

The polar VMG in a direction is the best progress the boat can make in that direction, which is
not always the polar speed when steering straight along it:

- When the direction can be sailed directly (typically along the line, with the wind abeam),
  steering straight at it is best, and the polar VMG is just the polar speed at that true wind
  angle.
- When the direction is too close to the wind (towards the course side, on an upwind start)
  steering straight at it is in irons. The boat makes more progress at its beat angle, tacking,
  and accepting the loss from sailing at an angle to the direction.
- Likewise when the direction is deep downwind, a boat may make more progress at its gybe angle
  than by running square.

The algorithm works this out from the polar curve for the current true wind speed, drawn around
the boat with the wind at its true direction. For a direction `d`, it finds where a line at
right angles to `d` just touches the curve (the tangent to the curve perpendicular to `d`):

- the distance from the boat to that line, measured along `d`, is the polar VMG;
- the point where it touches gives the heading `h` to steer, and the polar speed on that heading.

As a formula, that tangent is where the polar speed's component along `d` is largest:

```
polarVmg(d) = max over headings h of  polarSpeed(TWS, TWA(h)) × cos(h − d)
```

where `TWA(h)` is the true wind angle when steering `h` in the current true wind direction, and
`polarSpeed` is the active polar's raw speed, without the performance factor (see below). When
`d` can be sailed directly, the largest is at `h = d`.

The four directions are `toCourseSide` = line bearing + 90°, `toPortEnd` = line bearing (from the
starboard to the port end), and their reverses `fromCourseSide` and `toStbEnd`. This needs
`environment.wind.directionTrue` and `environment.wind.speedTrue` as well as the line. These are
used as published, not damped: the sampling and the percentile are already a form of damping.
While either is missing, no polar ratio is recorded and the best VMG falls back to the current
behaviour. The polar
service only gives VMG to the wind (`vmgAt`), so racer finds the tangent itself, by searching the
headings with `speedAt`.

This matches how samples are measured: a sample is the boat's speed over the ground multiplied
by the cos of the angle between its COG and the direction, so a boat beating towards the line
contributes its VMG, not its boat speed.

`navigation.racing.polarVmg.<direction>` is published for display.

### The tuned performance factor

Polar management's performance factor is a single guess, typed in, of how well the boat sails to
its polar. Racer starts from it and tunes it for each of the four directions from the samples,
so each direction ends up with its own **tuned performance factor**: how well the boat is
actually sailing to its polar in that direction today.

#### Polar ratios

Each sample is stored with its **polar ratio**, its VMG divided by the raw polar VMG for its
direction in the wind at the moment it was taken:

```
polarRatio = sampleVmg / polarVmg(direction, wind at the time)
```

A polar ratio of 0.85 means the boat was making 85% of the polar VMG in that direction, for the
wind it had at the time. It is the same kind of number as the performance factor, but measured
rather than set.

The ratio is taken against the raw polar, not the polar with the performance factor applied,
so changing the factor in polar management mid-sequence does not distort what has been learnt:
the factor only matters until there are samples to replace it.

Polar ratios are kept in two ways:

- **For each direction:** each of the four directions keeps its own last `maxSamples` ratios, as
  it does its samples now. A polar may be right on some points of sail and wrong on others
  (often optimistic upwind and close downwind), and keeping them apart respects that.
- **Pooled:** a separate, direction-free pool of **speed ratios**, in a window of
  `4 × maxSamples`, so that a direction that has not been sailed, such as back from the course
  side, can use how well the boat is sailing generally. Each is the boat's speed against the
  polar speed at the angle it was actually sailing:

  ```
  speedRatio = STW / polarSpeed(TWS, TWA)     TWA from the heading and TWD
  ```

  It needs no direction or VMG, so every sample taken counts, wherever the boat is pointing,
  and the pool fills faster than any one direction. Being through the water, like the polar
  and the true wind, it has no current in it, so what is learnt up-tide applies down-tide.
  Without speed through water and heading, it is taken from SOG and COG instead, with any
  current included: one mechanism, with the best data available. It is not weighted by
  direction: the directions sailed most are usually the practice approaches, so they should
  count most.

The per-direction ratios stay over the ground, which is right for a direction that has been
sailed: its current is what the time to line will really meet. Where current matters, a boat
should sail each direction it needs, so that each has its own well calibrated ratios.

A speed ratio does not penalise sailing a poor angle, so applied to `polarVmg(d)` it assumes the
boat will steer the best angle for that direction. That is the polar's job, and is corrected
once the direction is sailed.

Ratios above 1, from a polar that is too slow or a favourable current, are kept: they are what
the boat actually did. But a sample more than `maxPolarRatio` (120%) of the polar, in its speed
ratio or any direction's polar ratio, is discarded entirely: the boat is probably motoring.

No ratios are taken while the true wind speed is outside the range the polar was measured over
(its TWS axis). There the polar is extrapolated and least to be trusted, and a boat carrying its
speed into a lull would score far above it. The polar is still used for the best VMG.

#### Combining the ratios

The ratios are combined in the same way as the samples are now, with a percentile, and for the
same reason: the 90th percentile ignores the slow sailing of a pre-start, and the occasional
freak, and reflects the boat when it is being sailed properly. A running average of the ratios
would be dragged down by all the deliberate slow sailing.

For example, `toCourseSide` has 200 samples whose ratios run from 0.30 (luffing to kill time)
to 0.97 (one lucky gust), with most good beats between 0.80 and 0.88. Sorted, the ratio 90% of
the way up is about 0.87. If the raw polar VMG towards the course side in the current wind is
4.6 kn, the best VMG is 4.6 × 0.87 ≈ 4.0 kn.

The percentile of the ratios is not the same as the percentile of the speeds divided by the
polar. Each sample is first divided by the polar VMG for the wind it was taken in, so a fast
sample in a gust does not count as good sailing just because the wind was stronger, nor a slow
one in a lull as bad sailing.

#### Tuning the factor

The tuned factor moves from the performance factor to what has been measured as samples arrive,
in two blended steps, each using the same weight `w = min(n / minSamples, 1)`, where
`minSamples` is 20% of `maxSamples` (120 with the default of 600). The pooled step uses the same
`minSamples`, not 20% of the larger pooled window, so what is learnt on the practice approaches
replaces the performance factor as quickly as it would for a single direction:

```
pooledFactor = wp × percentile(speed ratios) + (1 − wp) × performanceFactor
               wp = min(speed ratios / minSamples, 1)

tunedFactor  = wd × percentile(this direction's ratios) + (1 − wd) × pooledFactor
               wd = min(this direction's ratios / minSamples, 1)
```

| Ratios collected                   | Tuned factor is                                     |
|------------------------------------|-----------------------------------------------------|
| none anywhere                      | the performance factor                              |
| some speed ratios, none here       | moving from the performance factor to the pooled ratio |
| `minSamples` speed ratios, none here | the pooled ratio                                  |
| `minSamples / 2` here              | half this direction's ratio, half the pooled factor |
| `minSamples` or more here          | this direction's ratio                              |

So a direction is estimated from the performance factor until anything has been sailed, from
how the boat is sailing generally until that direction has been sailed itself, and from how the
boat sails in that direction once it has. It moves smoothly between these, with no jump in the
time to line when a threshold is crossed.

`navigation.racing.tunedPerformanceFactor.<direction>` is published, to show how the boat
is doing against its polar.

#### The best VMG

```
bestVmg = polarVmgNow × overrideFactor   with a polar and an adjustment
        = polarVmgNow × tunedFactor      with a polar
        = override                       without a polar, with an adjustment (as now)
        = percentile(samples)            without a polar (as now)
```

A manual adjustment becomes an override of the tuned factor, so it follows the wind like the
rest. It is still given as a speed, through `setBestVmg` or a put to the path, so clients do not
change: with a polar, racer divides the speed by the polar VMG at that moment and keeps the
factor. `bestVmg.<direction>.override` then reports the adjustment as a speed in the current
wind, and `tunedPerformanceFactor.<direction>` reports the override factor. Without a polar, an
adjustment stays an absolute speed, as now.

- It learns how well this boat, crew and sea are doing against the polar today, so an
  optimistic polar is corrected rather than trusted.
- It follows a change of wind at once, as the polar is looked up again for the current wind,
  which plain samples cannot do.
- With no samples, the polar scaled by the performance factor is used, so a boat that arrives
  late still gets a sensible time.
- Without a polar, it is exactly the current behaviour. Each sample keeps its raw value as well
  as its ratio, so a polar being selected or deselected mid-sequence loses nothing.
- `effectiveVmg` is unchanged: `max(bestVmg, currentVmg, minEffectiveVmg)`.

### Scenarios

How the best VMG for a direction is found, by how good the polar is and how much calibration
sailing (practice approaches) has been done before the start. "Sailed" directions have samples;
"unsailed" ones do not. A manual adjustment, if set, overrides each of these. In every case the
effective VMG is still `max(bestVmg, currentVmg, minEffectiveVmg)`.

| | No calibration sailing | Some directions sailed | All directions sailed |
|---|---|---|---|
| **No polar** | None: current VMG or 0.5 kn floor. | Sailed: sample percentile. Unsailed: none. | Sample percentile. Ignores wind changes. |
| **Accurate polar & factor** | Polar × factor. Correct. | Ratios ≈ factor. Correct. | Ratios ≈ factor, plus today's conditions. |
| **Polar/factor too slow** | Polar × factor: too slow, boat early. | Sailed: corrected. Unsailed: corrected by pool, if error is uniform. | Corrected. |
| **Polar/factor too fast** | Polar × factor: too fast, boat late. Worst case: set the factor low. | Sailed: corrected. Unsailed: corrected by pool, if error is uniform. | Corrected. |
| **Wrong-shaped curve** | Polar × factor: wrong in some directions. | Sailed: corrected. Unsailed: pool may be wrong for this point of sail. | Corrected per direction. |

With a polar, a direction with fewer than `minSamples` (120) ratios is a blend of its "unsailed"
and "sailed" results, as in [Tuning the factor](#tuning-the-factor).

### Where the polar comes from

A soft dependency, following the plan agreed in
[signalk-polar-performance-plugin#34](https://github.com/htool/signalk-polar-performance-plugin/issues/34):

- [`signalk-polar-management`](https://www.npmjs.com/package/signalk-polar-management) (1.5+)
  selects the active polar and its performance factor, a percentage that scales the polar
  speeds: usually below 100% for a polar that is optimistic, but it can be above 100% for one
  that is too slow. It also offers an
  [in-process calculation service](https://github.com/Asw1n/signalk-polar-management/blob/main/docs/in-process-api.md)
  to other plugins in the same server, found through the `polarManagement` property value
  (`app.onPropertyValues`). Racer uses the active handle's `describe()` for the active polar's
  id, sailplan and performance factor, and `service.polar(id)` for the raw polar, whose
  `speedAt({tws, twa})` (SI units) has no performance factor applied. The service uses
  [`polar-math`](https://www.npmjs.com/package/polar-math) internally.
- Racer has no npm dependency on either: when the service is not there, or has no active polar,
  racer works from the samples alone. The `usePolars` option turns polars off.
- This is simpler than the plan in #34, of racer fetching `/resources/polars/<id>` and calling
  `polar-math` itself: the in-process service now does both.

### Open questions

- **Path names:** whether to move these paths under `navigation.racing.startLine.*`, as
  discussed in #34. Skip's line view reads `bestVmg.*` and `effectiveVmg.*`, so a rename must be
  made in both.
- **Later:** with both over-ground and through-water data, the current is known (SOG/COG
  less STW/heading), so an unsailed direction could be estimated as
  `polarVmg(d) × pooledFactor + current · d`, predicting the current rather than ignoring it.
  The polar also gives the heading and boat speed for each VMG, for drawing; and the same
  polar VMGs are what the [layline calculations](https://github.com/gregw/signalk-racer/issues/4)
  will need.

## Configuration

| Parameter         | Description                                                         | Default |
|-------------------|---------------------------------------------------------------------|---------|
| `minSog`          | Minimum SOG for a sample to be taken (knots)                        | `1.0`   |
| `minVmg`          | Minimum VMG component for a sample in that direction (m/s)          | `0.01`  |
| `maxDistance`     | Maximum distance from the line or zone for a sample (m)             | `2000`  |
| `maxSamples`      | Samples kept for each direction                                     | `600`   |
| `percentile`      | Percentile of the samples used for the best VMG (0-1)               | `0.9`   |
| `maxSampleAge`    | Minutes after which samples are discarded                           | `10`    |
| `maxPolarRatio`   | Percentage of the polar above which a sample is discarded           | `120`   |
| `usePolars`       | Use the active polar from signalk-polar-management, when installed  | `true`  |
| `minEffectiveVmg` | Floor under each effective VMG (knots)                              | `0.5`   |

_Written by Claude Code on behalf of @gregw._
