# Signal K Paths

This plugin calculates and publishes the following Signal K paths:

| Path                                       | Description                                                            | Units                                              | Std |
|--------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------|-----|
| `navigation.racing.distanceStartline`      | Distance from the bow to the start line: along the line into the start VMG zone, then across; negative when OCS, the distance on the course side | `m` | Y |
| `navigation.racing.startLineLength`        | Total length of the start line                                         | `m`                                                |     |
| `navigation.racing.startLineBearing`       | Bearing of the start line, from the stb end to the port end            | `rad`                                              |     |
| `navigation.racing.stbLineBias`            | Bias of the start line toward the starboard end                        | `m`                                                |     |
| `navigation.racing.bestVmg.toCourseSide`   | Best VMG across the line towards the course side                       | `m/s`                                              |     |
| `navigation.racing.bestVmg.fromCourseSide` | Best VMG back across the line from the course side (used when OCS)     | `m/s`                                              |     |
| `navigation.racing.bestVmg.toPortEnd`      | Best VMG along the line towards the port end (pin)                     | `m/s`                                              |     |
| `navigation.racing.bestVmg.toStbEnd`       | Best VMG along the line towards the stb end (boat)                     | `m/s`                                              |     |
| `navigation.racing.bestVmg.*.override`     | The manual adjustment behind each best VMG, `null` when not adjusted   | `m/s`                                              |     |
| `navigation.racing.polarVmg.*`             | [Polar VMG](VMG#polar-vmg-in-a-direction) in each direction for the current wind, without the performance factor; `null` without a polar | `m/s` | |
| `navigation.racing.tunedPerformanceFactor.*` | [Tuned performance factor](VMG#the-tuned-performance-factor) in each direction; `null` without a polar | `ratio` | |
| `navigation.racing.effectiveVmg.toLine`    | VMG the leg across to the line, towards the course side, is divided by | `m/s`                                              |     |
| `navigation.racing.effectiveVmg.alongLine` | VMG the along-line leg is divided by, 0 when inside the start VMG zone     | `m/s`                                              |     |
| `navigation.racing.effectiveVmg.awayFromLine` | When OCS, VMG the leg back away from the course side is divided by; 0 otherwise | `m/s`                                   |     |
| `navigation.racing.startVmgZone.portAngle` | [Start VMG zone](Start-VMG-Zone) transition line at the pin: its angle below the line's extension beyond the pin | `rad` | |
| `navigation.racing.startVmgZone.stbAngle`  | Start VMG zone transition line at the committee boat: its angle below the line's extension beyond the boat | `rad` | |
| `navigation.racing.startVmgZone.ocsClearance` | How far behind the line an OCS boat is charged for returning to   | `m`                                                |     |
| `navigation.racing.startLinePort`          | Location of the port (pin) end of the start line                       | `{latitude,longitude}`                             | Y   |
| `navigation.racing.startLineStb`           | Location of the starboard (boat) end of the start line                 | `{latitude,longitude}`                             | Y   |
| `navigation.racing.nextLegHeading`         | True heading for the next leg of the course                            | `rad`                                              |     |
| `navigation.racing.nextLegTrueWindAngle`   | True Wind Angle for the next leg of the course                         | `rad`                                              |     |
| `navigation.racing.timeToStart`            | Period of time until the race start                                    | `s`                                                | Y   |
| `navigation.racing.timeToLine`             | Period of time to sail to the line at best VMG                         | `s`                                                |     |
| `navigation.racing.timeToBurn`             | Period of time delay before sailing to the at best VMG                 | `s`                                                |     |
| `navigation.racing.startTime`              | The start time as an ISO timestamp                                     | `rfc3339`                                          |     |

How each value is calculated is described in [Algorithms](Algorithms), and the VMGs in [VMG](VMG).

_Moved from the README by Claude Code on behalf of @gregw._
