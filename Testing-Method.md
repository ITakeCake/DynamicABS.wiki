# Testing method

Every number on this wiki comes from the same measurement, so results from different days and different cars can be compared directly.

## The stop

A run accelerates to the target speed, then brakes at full pedal. Measurement starts when the car crosses the target speed and ends when it is below 1.0 metres per second. Distance is the straight line chord between those two points. Average g is derived from the speed and the distance, not from an accelerometer.

## Sampling

Speed and position are sampled in the physics step at 2000 hertz. Nothing is measured per rendered frame, so frame rate does not affect a result.

## Protocol

Braking and recording happen at the same speed. Earlier campaigns braked two miles per hour above the recording speed, so those results are internally consistent but are not pooled with these.

## Vehicle state between stops

Every stop starts from a freshly spawned vehicle. The car is replaced before each measurement rather than reset in place, so brake temperature, damage and drivetrain state cannot carry from one stop into the next. Brake surface temperature is read before and after every stop and is published with the raw data, so the thermal state can be checked rather than assumed.

Two cars deliberately start with hot brakes, because the game pre heats race and carbon pads: the SBR4 starts near 220 degrees and the Scintilla near 155. That is the game's own launch condition for those pads, and it is identical for both controllers on every stop.

Throttle on the approach rises with speed and reaches full only at 30 miles per hour, so a powerful car launches instead of spinning its tyres. Scoring starts at the target speed crossing, so how the car reached that speed is outside the measured window.

## Baselines

Stock ABS is measured in the same session as Dynamic ABS, on the same car and the same surface, and the two swap which one runs first on alternate repetitions so run order cannot favour either.

## Game versions

BeamNG.drive 0.39.4.0.20972 for the Surface Suite, which needs the recorded terrain areas, and BeamNG.tech 0.37.6.0.18775 for straight line, cornering and the build comparison. Every result is a comparison against a Stock ABS baseline measured in the same install and the same session, so the version difference between installs never enters a number. The cars and their parts are listed on the test vehicles page.

## Excluded runs

A stop is excluded when it is not physically a full brake stop: more than twenty degrees of yaw on a straight line test, which means the car spun, or a duration far longer than a full brake stop can take from that speed. Excluded runs stay in the raw data with the reason recorded in the status column rather than being deleted.

## Repeats

The number of runs behind each cell is stated on the results page that uses them, because a campaign is published as it fills rather than only when it is complete. Every published set is balanced: a repetition covers every car, speed and controller before the next one starts, so all cells on a page carry the same count.
