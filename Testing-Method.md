# Testing method

Every number on this wiki comes from the same measurement, so results from different days and different cars can be compared directly.

## The stop

A run accelerates to the target speed, then brakes at full pedal. Measurement starts when the car crosses the target speed and ends when it is below 1.0 metres per second. Distance is the straight line chord between those two points. Average g is derived from the speed and the distance, not from an accelerometer.

## Sampling

Speed and position are sampled in the physics step at 2000 hertz. Nothing is measured per rendered frame, so frame rate does not affect a result.

## Protocol

Braking and recording happen at the same speed. Earlier campaigns braked two miles per hour above the recording speed, so those results are internally consistent but are not pooled with these.

## Baselines

Stock ABS is measured in reference blocks at the start, the middle and the end of every session. Comparing the first block with the last bounds any drift from tyre or brake state. In the build comparison the drift was 0.0075 g at 60 miles per hour and 0.0054 g at 120.

## Game versions

BeamNG.drive 0.39.4.0.20972 for the Surface Suite, which needs the recorded terrain areas, and BeamNG.tech 0.37.6.0.18775 for straight line, cornering and the build comparison. Every result is a comparison against a Stock ABS baseline measured in the same install and the same session, so the version difference between installs never enters a number. The cars and their parts are listed on the test vehicles page.

## Excluded runs

A stop is excluded when it is not physically a full brake stop: more than twenty degrees of yaw on a straight line test, which means the car spun, or a duration far longer than a full brake stop can take from that speed. Two of 450 straight line runs were excluded on those grounds. They stay in the raw data with the reason recorded rather than being deleted.

## Repeats

Straight line and cornering use three runs per cell. The Surface Suite uses three runs per stop point per controller.
