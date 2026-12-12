# Signal K Paths

This plugin calculates and publishes the following Signal K paths:

| Path                                       | Description                                                            | Units                                              | Std |
|--------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------|-----|
| `navigation.racing.distanceStartline`      | Distance from the nearest point of the [hull](Bow-position) to the start line, over the legs of the [start VMG zone](Start-VMG-Zone) approach; negative when OCS, the distance on the course side | `m` | Y |
| `navigation.racing.startApproach`          | The point of the [hull](Bow-position#the-distance-to-the-line) the distance is measured from, as an offset from `navigation.position`, and the legs of its approach | object |     |
| `navigation.racing.startLineLength`        | Total length of the start line                                         | `m`                                                |     |
| `navigation.racing.startLineBearing`       | Bearing of the start line, from the stb end to the port end            | `rad`                                              |     |
| `navigation.racing.stbLineBias`            | Bias of the start line toward the starboard end                        | `m`                                                |     |
| `navigation.racing.bestVmg.toCourseSide`   | Best VMG across the line towards the course side                       | `m/s`                                              |     |
| `navigation.racing.bestVmg.fromCourseSide` | Best VMG back across the line from the course side (used when OCS)     | `m/s`                                              |     |
| `navigation.racing.bestVmg.toPortEnd`      | Best VMG along the line towards the port end (pin)                     | `m/s`                                              |     |
| `navigation.racing.bestVmg.toStbEnd`       | Best VMG along the line towards the stb end (boat)                     | `m/s`                                              |     |
| `navigation.racing.bestVmg.*.override`     | The manual adjustment behind each best VMG, `null` when not adjusted   | `m/s`                                              |     |
| `navigation.racing.polarVmg.*`             | [Polar VMG](Start-VMG#polar-vmg-in-a-direction) in each direction for the current wind, without the performance factor; `null` without a polar | `m/s` | |
| `navigation.racing.tunedPerformanceFactor.*` | [Tuned performance factor](Start-VMG#the-tuned-performance-factor) in each direction; `null` without a polar | `ratio` | |
| `navigation.racing.effectiveVmg.toLine`    | VMG the leg across to the line, towards the course side, is divided by | `m/s`                                              |     |
| `navigation.racing.effectiveVmg.alongLine` | VMG the along-line leg is divided by, 0 when inside the start VMG zone     | `m/s`                                              |     |
| `navigation.racing.effectiveVmg.awayFromLine` | VMG the leg back away from the line (back behind it when OCS) is divided by; 0 when there is no such leg | `m/s`                   |     |
| `navigation.racing.startVmgZone.angle`     | Angle of the [start VMG zone](Start-VMG-Zone)'s edges, below the line's extension off each end | `rad` |     |
| `navigation.racing.startVmgZone.clearance` | How far behind the line a boat outside the [start VMG zone](Start-VMG-Zone), or OCS, approaches the zone from | `m`       |     |
| `navigation.racing.startLinePort`          | Location of the port (pin) end of the start line                       | `{latitude,longitude}`                             | Y   |
| `navigation.racing.startLineStb`           | Location of the starboard (boat) end of the start line                 | `{latitude,longitude}`                             | Y   |
| `navigation.racing.nextLegHeading`         | True heading for the next leg of the course                            | `rad`                                              |     |
| `navigation.racing.nextLegLength`          | Length of the next leg of the course                                   | `m`                                                |     |
| `navigation.racing.nextLegTrueWindAngle`   | True Wind Angle for the next leg of the course                         | `rad`                                              |     |
| `navigation.racing.layline.distance`       | Distance along the COG to the [lay line](Laylines#the-calculation) on the other tack into the next point; negative when past it | `m` | Y |
| `navigation.racing.layline.time`           | Time to that lay line at the SOG; negative when past it                | `s`                                                | Y   |
| `navigation.racing.oppositeLayline.distance` | Distance to the [lay line](Laylines#the-calculation) on this tack, tacking (or gybing) now; negative when past it | `m` | Y |
| `navigation.racing.oppositeLayline.time`   | Time to that lay line at the SOG; negative when past it                | `s`                                                | Y   |
| `navigation.racing.timeToStart`            | Period of time until the race start                                    | `s`                                                | Y   |
| `navigation.racing.timeToLine`             | Period of time to sail to the line at best VMG                         | `s`                                                |     |
| `navigation.racing.timeToBurn`             | Period of time delay before sailing to the at best VMG                 | `s`                                                |     |
| `navigation.racing.startTime`              | The start time as an ISO timestamp                                     | `rfc3339`                                          |     |
| `navigation.racing.timerSource`            | The `$source` of [another plugin's start timer](Configuration#an-external-start-timer) being followed, or null when racer runs its own | | |

How each value is calculated is described in [Algorithms](Algorithms), and the VMGs in [Start VMG](Start-VMG).

_Moved from the README by Claude Code on behalf of @gregw._
