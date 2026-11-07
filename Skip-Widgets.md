# Skip Widgets

The Skip instrument plugin includes widgets for `racer-timer`, `racer-line` and `race-line-view`. The KIP plugin also contains older `racer-timer` and `racer-line` widgets.   

![Skip Line View:  Approaching the start VMG zone](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-skip-approach.png)

*Approaching the start VMG zone*

The `skip-line-view` widget is a graphical alternative to the `racer-line` widget, both have similar features.
The screenshot above shows the Skip `racer-line-view` widget with:
 + Line always displayed horizontally, with extension lines and 45-degree approaches
 + The current True Wind Direction (TWD) is shown in the top right
 + The distance the boat needs to cover to both reach the start VMG zone (72m) and to reach the line (21m) is shown.
 + The blue projection line showing where the boat will be at the start time on the current course and speed (COG/SOG)
 + The best VMG dot showing where the boat could be if it sails to the zone and then the line at its best VMG.
 + The time to line (0:43) is shown in seconds for the boat's best VMG.
 + The time to burn (0:12) is shown in seconds for the time the boat must waste to arrive on the line on time.
 + The '...' mode selector to access other views/configurations.


![Skip Line View:  Final Approach](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-skip-final.png)

*Final Approach to the start line*

The screenshot above shows the Skip `racer-line-view` widget with the boat in the final approach to the line: 4s/11m from the line with 2s to burn. The current course projection has not crossed the line, but the best VMG dot is just over the line. This view indicates that boat should accelerate to full speed in 2 seconds for a perfect start.

![Skip Line View:  Good Start](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-skip-started.png)

*Good start line goes Green*

On a good start, the line goes green and stays green until the timer is reset.

![Skip Line View:  OCS Start](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-skip-ocs.png)

*OCS start line goes Red*

If the boat is on the course side (OCS) when the timer counts to zero, then the line goes red and stays red until the timer is reset.

![Skip Line View:  Set Line](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-skip-set-line.png)

*Set the line*

The first mode screen selected from the `racer-line-view` widget displays the current line length and perpendicular header.  The ends of the lines may be "pinged" by press the button at either either end. Alternately, a known line can be configured in the plugin configuration and selected by name on this screen.


![Skip Line View:  Adjust the Line](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-skip-adjust-line.png)

*Adjust the line*

The second mode screen selected from the `racer-line-view` widget allows each ends of the line to be adjusted manually if there is no time to "ping" an end after it has been moved or incorrectly set.

![Skip Line View:  Best VMGs](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-skip-vmgs.png)

*Best VMGs*

The third mode screen selected from the `racer-line-view` widget displays the [best VMGs](Start-VMG#best-vmg-current) relative to the line that have been calculated by the plugin. These may be selected and manually adjusted with the "VMG" button; "Reset" to remove all manual adjustments; or "Clear" to discard all collected VMG samples.

![Skip Timer:  Start Timer](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-timer-start.png)

*Start Timer*

The screenshot above shows the Skip `racer-timer` widget with the start button available to start the timer and the +/- minute adjustment buttons. Other views are available via the "..." mode button.

![Skip Timer:  Adjust Timer](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-timer-adjust.png)

*Adjust Timer*

The adjust mode screen of the `racer-timer` widget allows the start time to be adjusted by +/- minutes or +/- seconds, even when the timer is running.

![Skip Timer:  Set Timer](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-timer-set.png)

*Set Timer*

The set mode screen of the `racer-timer` widget allows the start time to be set to a specific absolute time. Perfect for pursuit style races.

![Skip Timer:  Sync Timer](https://raw.githubusercontent.com/gregw/signalk-racer/signalk-racer-1.3.5/images/racer-timer-sync.png)

*Sync Timer*

The sync mode screen of the `racer-timer` widget allows the start time to be synced to the nearest whole minute, or reset to the initial value.

_Moved from the README by Claude Code on behalf of @gregw._
