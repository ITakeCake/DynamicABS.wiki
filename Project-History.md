# Project history

> The measured results on this wiki are withdrawn pending a validation check. The campaigns ran with the simulation faster than real time, which may have handicapped the baseline they were measured against. See the repository results page for the detail. The data is kept offline in full.

The controller has been rebuilt several times. Every generation below was measured in one session against the same stock baseline, so the comparison is like for like. Figures are the difference against Stock ABS on the ETK 800.

## The prototypes

Early attempts predate version tracking and are kept for reference rather than use. The oldest build still runnable is ABS 1F, an April build with a different control structure.

ABS 1F: +0.0263 g at 60 miles per hour, -0.0018 g at 120 miles per hour, -1.25 metres in corners.

## First numbered generation

Version tracking began on the first of July. Most of this generation regulated a fixed slip target with a fixed gain, and it already beat the stock system at low speed. A few builds in the range had already picked up the vehicle declared target, and those are the ones that corner well, V1.16 among them.

V1.09: +0.0243 g at 60 miles per hour, +0.0090 g at 120 miles per hour, -3.06 metres in corners.
V1.16: +0.0310 g at 60 miles per hour, +0.0219 g at 120 miles per hour, -6.93 metres in corners.
V1.44, the most tested build in the archive with 138 logged runs: +0.0335 g at 60 miles per hour, +0.0098 g at 120 miles per hour, -3.13 metres in corners.

## Variable gain, and why it was abandoned

A generation scaled loop gain by the inverse of the grip estimate. On a high grip surface that divides the gain down rather than up, so the loop under braked exactly where the tyre had most to give. The two builds carrying it unfloored are the two worst results ever measured here.

V1.79, the first variable gain build: -0.0253 g at 60 miles per hour, -0.0484 g at 120 miles per hour, -5.83 metres in corners.
V3.13, the last one: -0.2106 g at 60 miles per hour, -0.0816 g at 120 miles per hour, -1.09 metres in corners.

The picture is not one sided. V1.79 corners far better than the fixed gain builds of its era, so the idea was worth keeping rather than dropping. V3.13 is poor everywhere. The fix was to floor the multiplier at one, so grip can raise the gain on ice but can never cut it on asphalt. The build that ships carries the floored form and leads at both speeds.

## Reading the target from the vehicle

The larger change was to stop estimating the slip target and read the value the car publishes in its own brakes file, then trim it down when the grip estimate says the surface is poor. Measured on the same car, the target the vehicle declares is about a quarter deeper than the estimate that replaced it, which is most of the gain in this generation.

V2.23: +0.0375 g at 60 miles per hour, +0.0120 g at 120 miles per hour, -6.50 metres in corners.
V2.56: +0.0401 g at 60 miles per hour, +0.0099 g at 120 miles per hour, -5.31 metres in corners.
V2.82, the build published as V4.00: +0.0432 g at 60 miles per hour, +0.0186 g at 120 miles per hour, -7.32 metres in corners.

## The surface estimator generation

A later line of work invested in estimating the surface: a per wheel grip estimator and a loose surface regime that deliberately runs deeper slip on sand and gravel. It gains on loose ground and gives up ground on asphalt and in corners.

V3.14: +0.0388 g at 60 miles per hour, +0.0105 g at 120 miles per hour, -3.67 metres in corners.
The last build of that line: +0.0123 g at 60 miles per hour, +0.0020 g at 120 miles per hour, -1.63 metres in corners.

## What ships

V4.00 is the V2.82 control path with dead code removed. The surface estimator work is kept in the archive and remains the better answer on loose ground, so it is a candidate to merge back rather than a discarded branch.
