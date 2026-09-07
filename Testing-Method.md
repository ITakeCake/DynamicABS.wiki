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

## Repeats

Straight line and cornering use three runs per cell. The Surface Suite uses three runs per stop point per controller.
