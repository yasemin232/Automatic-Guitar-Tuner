# Reliability and test procedure

## Documented observations

These outcomes were reported during development. They are bench observations, not proof of a completed closed-loop mechanical tuning fixture.

| Test | Observed outcome |
| --- | --- |
| G3, reference near 196 Hz | Frequency measured around 196.2 Hz; motor stopped in reference-tone checking |
| G3, 180 Hz input | LOW; motor commanded in one direction in earlier bench firmware |
| G3, 210 Hz input | HIGH; motor commanded in opposite direction in earlier bench firmware |
| D3 reference | 147.0 Hz |
| B3 reference | 247.3 Hz |
| E4 reference | 330.2 Hz |
| Button test after enclosure assembly | Three buttons reported operational |
| Optimized Guitar10.1 compile | 11,866 bytes flash, 1,304 bytes SRAM reported |

## Repeatable verification

Perform the following with the motor detached from the guitar and the 5 V adapter connected to the driver.

1. Reset Arduino. Confirm LCD selects E2 (string 6).
2. Press right three times to select G3 (196.0 Hz). Press middle to start.
3. Supply a clean 196 Hz reference tone to the microphone at moderate volume. Expected: LCD reports OK and the motor does not move.
4. Restart and supply 180 Hz. Expected: LOW indication and small increments in one direction, subject to the firmware's limits.
5. Stop the session with middle. Restart and supply 210 Hz. Expected: HIGH and increments in the opposite direction. Stop again with middle.
6. Restart in a silent environment. Expected: Play string and no motor motion; eventual TIMEOUT around 30 seconds.
7. During an active session, change the string using left or right. Expected: existing tuning stops and new reference is displayed.

When a motor move is complete, the LCD may return to Play string or Checking while the firmware reacquires stable measurements. This is not by itself an error.

## Limitations

Actual closed-loop tuning on a string fixture, response to harmonics and noise, E2/A2 accuracy, calibrated motor direction, independent torque protection, and fresh-pluck detection still require validation. Tests 6–7 are repeatable verification steps; a completed result is not claimed here. The software cannot independently detect a jammed coupler or excessive string tension. The prototype's power switch is not installed.
