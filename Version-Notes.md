# Comprehensive DynamicABS Version History & Architectural Evolution

> **Document Purpose**: Authoritative, chronological engineering catalog of every documented version, variant, and snapshot of the DynamicABS project, detailing specific code changes, architectural paradigm shifts, and dates.

## Scope & Inclusion Methodology

- **Starting Point**: The lineage formally begins with **ABS-1F** and **ABS-2F** (April 2026), marking the transition from early research experiments to deployable, high-frequency controllers.
- **Inclusions**: Strictly includes the foundational **1F and 2F variants** (`ABS-1F`, `ABS-1FL`, `ABS-1FEX`, `ABS-1F-EXp / 1FX`, `ABS-1FEXz`, `ABS-2F`, `Blake_2F_ex`, `2FE`, `2FX`, `ABS-2F-Debug`, `Blake OldABS V1.0`) and the complete, unbroken sequence of **DynamicABS snapshot builds** (`V1.00` through `V4.00`, including `EXP_pidfix` and `GEMINI-ABS IPT`).
- **Exclusions**: In strict accordance with directives, intermediate Claude overnight trial letters (e.g. 1A, 1E, 2A, 2E, 2EF, attempt01, attempt60) are completely excluded.
- **Date Formatting**: Every single entry strictly complies with the `Month [D], [YEAR]` format (e.g., `April 14th, 2026`, `June 28th, 2026`, `July 1st, 2026`, `September 7th, 2026`).
- **Architectural Highlighting**: Fundamental paradigm shifts, controller breakthroughs, and major system changes are explicitly **bolded**.
- **Integrity Guarantee**: Strictly read-only audit, zero lines of controller or vehicle code were modified.

---

## Part 1: The Foundational Precursors (1F & 2F Variants)

Each entry below records what changed at that build, not a full description of the controller at that point. For measured performance see the project history page, and for code keys and run counts see the version history page.

### ABS-1F
- **Date**: April 14th, 2026
- **Summary of Changes**: Initial deployment of the standalone classical controller. **Established the 200 Hz per-wheel PID control loop (KP=6.0, KI=0.8, KD=0.08) and peak-deceleration sliding-window surface-grip (D) estimator (0.91 weight-transfer scaling)** with D-adaptive speed tolerance `(1+D)/carSpeed`.

### ABS-1FL
- **Date**: April 20th, 2026
- **Summary of Changes**: Enhanced logging variant (`1FL` = 1F-Logging). Integrated real-time 4-wheel independent state logging and diagnostic hooks for the ABS Grip Gauges UI application.

### ABS-2F (v1.0.0)
- **Date**: April 25th, 2026
- **Summary of Changes**: Major fork from 1F dedicated to high-speed stability and combined braking/cornering. **Fixed the foundational wheel-classifier bug where vehicle X/Y coordinates were inverted, rectifying wheel identification and drivetrain averaging across all prior versions.** **Introduced continuous Bosch-style Differential Slew Limiting (MIR) across axles (`|left, right| > 0.15`) to eliminate split-mu snap oversteer without relying on coarse threshold yaw latches.**

### Blake_2F_ex (2F-ex)
- **Date**: April 26th, 2026
- **Summary of Changes**: Active experimental development sandbox. **Completely purged threshold-based yaw-cut state machines in favor of continuous physical slip regulation.** Rebuilt the ABS Grip Gauges UI to a 4x2 container-query layout displaying live consensus surface-μ vs measured wheel-slip-μ.

### 2FE (2F-exl)
- **Date**: April 28th, 2026
- **Summary of Changes**: Diagnostic and logging expansion of 2F-ex for automated headless test harnesses, adding detailed per-tick torque request logging and IMU lateral acceleration tracking.

### 2FX
- **Date**: May 2nd, 2026
- **Summary of Changes**: High-gain exploratory variant investigating aggressive proportional tracking thresholds on high-grip surfaces and loose-surface transient detection.

### ABS-2F-Debug
- **Date**: May 10th, 2026
- **Summary of Changes**: Instrumentation-heavy build exposing internal PID slip-error terms, integrator windup levels, and wheel deceleration derivatives directly to BeamNG UI hooks.

### ABS-1FEX
- **Date**: May 31st, 2026
- **Summary of Changes**: The landmark 'Experimental 1F' breakthrough build setting all-time peak braking deceleration records on the ETK800 (1.296g). **Upgraded sensor fusion loop from 100 Hz to 2 kHz (`detectMu`) with an IMU-integrated speed ceiling to permanently eliminate wheelspin false-readings.** **Introduced anchored per-wheel surface grip split with dynamic longitudinal weight transfer ($dF_z$) calculation and rear-only brake rotation assist (ESC-lite).**

### ABS-1F-EXp (1FX)
- **Date**: June 1st, 2026
- **Summary of Changes**: Experimental tuning variant incorporating prototype extremum-seeker exploratory probes and variable slip-target mapping.

### ABS-1FEXz
- **Date**: June 2nd, 2026
- **Summary of Changes**: Zeroed yaw-gain variant (`YAW_GAIN = 0`), deliberately disabling yaw intervention to evaluate unconstrained, raw straight-line braking friction authority.

### Blake OldABS V1.0
- **Date**: June 28th, 2026
- **Summary of Changes**: Canonical baseline checkpoint in the repository preserving the proven stable V1.0 architecture for comparative regression testing during the transition to Dynamic ABS.

---

## Part 2: The Formal DynamicABS Snapshot Lineage (V1.00 ,  V4.00)

### V1.00
- **Date**: July 1st, 2026
- **Summary of Changes**: Official initial snapshot of the renamed **Dynamic ABS** project lineage. **Consolidated the 154-column high-rate telemetry architecture, anchored per-wheel normal load calculation, and dual-rate execution (2 kHz sensor fusion / 200 Hz PID regulation).**

### V1.01
- **Date**: July 1st, 2026
- **Summary of Changes**: Tuned the wheel-deceleration lockup guard limit and hardened array indexing in the telemetry export table.

### V1.02
- **Date**: July 2nd, 2026
- **Summary of Changes**: **Introduced Dynamic IMU Ceiling with speed-scaled leeway and rate-limited convergence to reject sensor divergence under aggressive braking.**

### V1.03
- **Date**: July 3rd, 2026
- **Summary of Changes**: Diagnostic regression test temporarily disabling IMU input filters (`ENABLE_IMU_FILTERS = false`) to isolate signal delay.

### V1.04
- **Date**: July 3rd, 2026
- **Summary of Changes**: Toggled off the dynamic IMU ceiling (`ENABLE_DYNAMIC_CEILING = false`) for baseline comparison against raw wheel integration.

### V1.05
- **Date**: July 3rd, 2026
- **Summary of Changes**: Streamlined IMU ceiling slew rate calculation and clarified front/rear logical index classification.

### V1.06
- **Date**: July 3rd, 2026
- **Summary of Changes**: Added `wasBrakingMu` latch to stabilize mu estimation across initial pedal application.

### V1.07
- **Date**: July 3rd, 2026
- **Summary of Changes**: Restricted hard IMU ceiling clamping to the exact first frame of braking to eliminate onset step artifacts.

### V1.08
- **Date**: July 3rd, 2026
- **Summary of Changes**: **Introduced quadratic low-speed brake boost (`BOOST_MAX = 1.50`, `SPEED_THRESH = 13.41 m/s` = 30 mph) to eliminate low-speed roll-on and firmly halt the vehicle.**

### V1.09
- **Date**: July 3rd, 2026
- **Summary of Changes**: Toggled low-speed boost off (`BOOST_MAX = 1.0`) to benchmark natural friction decay near zero speed.

### V1.10
- **Date**: July 3rd, 2026
- **Summary of Changes**: Implemented speed-aware coefficient mapping from surface grip (D) to target slip.

### V1.11
- **Date**: July 3rd, 2026
- **Summary of Changes**: **Added post-burnout low-speed probe that forcefully synchronizes fused speed when all four wheels agree tightly at low road speeds.**

### V1.12
- **Date**: July 3rd, 2026
- **Summary of Changes**: Added `STANDSTILL_ACCEL_MAX = 0.5 m/s²` threshold to ensure vehicle is only marked standstill when not actively decelerating.

### V1.13
- **Date**: July 3rd, 2026
- **Summary of Changes**: Re-enabled low-speed probe with adjusted trigger sustain duration.

### V1.14
- **Date**: July 4th, 2026
- **Summary of Changes**: Added longitudinal acceleration gate to the speed probe to verify low acceleration before snapping fused speed.

### V1.15
- **Date**: July 4th, 2026
- **Summary of Changes**: Workhorse baseline build. Unconditionally anchors fused speed to the accelerometer estimate on the first frame of braking.

### V1.16
- **Date**: July 19th, 2026
- **Summary of Changes**: **Major sensor fusion overhaul: Added vertical z-acceleration filtering, wheel speed minimum tracking, and pitch rate compensation.**

### V1.17
- **Date**: July 4th, 2026
- **Summary of Changes**: Consolidated probe logic and cleaned up redundant sensor buffers.

### V1.18
- **Date**: July 4th, 2026
- **Summary of Changes**: **Introduced Fused-Desync Detector ('stuck HIGH' catcher) to automatically force-resync vehicle speed when fused velocity floats above all rolling wheels.**

### V1.19
- **Date**: July 4th, 2026
- **Summary of Changes**: **Enabled `ENABLE_2D_SPEED`: Implemented 3D rotational kinematics to transform raw IMU accelerations to the vehicle Center of Gravity (COG).**

### V1.20
- **Date**: July 4th, 2026
- **Summary of Changes**: A/B test toggling COG IMU correction off to evaluate chassis flex sensitivity.

### V1.21
- **Date**: July 4th, 2026
- **Summary of Changes**: Added omega history ring buffer for angular acceleration lever-arm compensation ($\dot{\omega} 	imes r$).

### V1.22
- **Date**: July 4th, 2026
- **Summary of Changes**: Toggled COG IMU correction off to test raw sensor placement baseline.

### V1.23
- **Date**: July 4th, 2026
- **Summary of Changes**: Enforced hard speed cap while coasting/accelerating to eliminate high-slip burnout state carryover.

### V1.24
- **Date**: July 4th, 2026
- **Summary of Changes**: Re-enabled COG IMU angular velocity compensation.

### V1.25
- **Date**: July 4th, 2026
- **Summary of Changes**: Purged deprecated temporary diagnostic variables from the sensor fusion loop.

### V1.26
- **Date**: July 4th, 2026
- **Summary of Changes**: Diagnostic test forcing ABS to reference BeamNG virtual airspeed to quantify pure estimator error.

### V1.27
- **Date**: July 4th, 2026
- **Summary of Changes**: Integrated free-drive LSTM data collection hooks for machine learning model pre-training.

### V1.28
- **Date**: July 5th, 2026
- **Summary of Changes**: **Introduced Slip-Anchored Fused Stepdown: Proactively steps down fused speed during braking when wheels track commanded slip.**

### V1.29
- **Date**: July 5th, 2026
- **Summary of Changes**: Tuned stepdown trigger ratio threshold to 1.20.

### V1.30
- **Date**: July 5th, 2026
- **Summary of Changes**: Refactored D-estimator sliding window aggregation to support top-N and peak modes.

### V1.31
- **Date**: July 5th, 2026
- **Summary of Changes**: Toggled D-estimator aggregation mode to 'topn'.

### V1.32
- **Date**: July 5th, 2026
- **Summary of Changes**: Reverted D-estimator aggregation mode to 'peak'.

### V1.33
- **Date**: July 5th, 2026
- **Summary of Changes**: Tightened slip stepdown ratio to 1.01 for faster high-speed response.

### V1.34
- **Date**: July 5th, 2026
- **Summary of Changes**: Re-enabled low-speed slip deepening `(1+D)/carSpeed` with target clamping.

### V1.35
- **Date**: July 5th, 2026
- **Summary of Changes**: Added snap-up low-speed cutout to prevent false upward speed snaps near standstill.

### V1.36
- **Date**: July 5th, 2026
- **Summary of Changes**: Restored classic V1.00 low-speed boost factor `BOOST_MAX = 1.25`.

### V1.37
- **Date**: July 5th, 2026
- **Summary of Changes**: Front/rear trim extremum seeker disabled, locked to fixed D-derived slip targets for repeatable baseline testing.

### V1.38
- **Date**: July 5th, 2026
- **Summary of Changes**: Experiment seeding the entire speed estimate from average wheel speed on the initial brake onset tick.

### V1.39
- **Date**: July 5th, 2026
- **Summary of Changes**: High-G Target Exploration build. Expanded `EST_MAX` to 2.25g for high-downforce racing slick configurations.

### V1.40
- **Date**: July 5th, 2026
- **Summary of Changes**: Adjusted peak deceleration deflation factor from 0.91 to 0.93.

### V1.41
- **Date**: July 5th, 2026
- **Summary of Changes**: **Introduced `USE_TIRE_SLIP_TARGET`: Directly reads the vehicle tire jbeam `absSlipRatioTarget` to seed baseline slip target.**

### V1.42
- **Date**: July 5th, 2026
- **Summary of Changes**: Toggled `USE_TIRE_SLIP_TARGET = false` to evaluate autonomous D-derived target calculation.

### V1.43
- **Date**: July 5th, 2026
- **Summary of Changes**: Restored 0.91 weight-transfer grip boost calibration.

### V1.44
- **Date**: July 7th, 2026
- **Summary of Changes**: Re-enabled IMU input filtering across all active channels.

### V1.45
- **Date**: July 8th, 2026
- **Summary of Changes**: Dynamic step-size scaling on slip-target adaptation as a function of road speed.

### V1.46
- **Date**: July 8th, 2026
- **Summary of Changes**: Added 2 kHz sensor downsampling accumulator table `dsAccum` for cleaner 200 Hz handoff.

### V1.47
- **Date**: July 8th, 2026
- **Summary of Changes**: Toggled dynamic PID gain scheduling off to evaluate fixed gains.

### V1.48
- **Date**: July 8th, 2026
- **Summary of Changes**: Re-enabled dynamic PID gain scheduling with synchronized sensor accumulation.

### V1.49
- **Date**: July 8th, 2026
- **Summary of Changes**: Lowered `MIN_SPEED` threshold to 5.0 m/s and `MIN_ADAPT_SPEED` to 2.0 m/s.

### V1.50
- **Date**: July 8th, 2026
- **Summary of Changes**: Added vertical z-axis acceleration telemetry logging from FFI sensor table.

### V1.51
- **Date**: July 8th, 2026
- **Summary of Changes**: Computed combined lateral and longitudinal deceleration magnitude.

### V1.52
- **Date**: July 8th, 2026
- **Summary of Changes**: Added vertical Z-acceleration accumulator and sample counter.

### V1.53
- **Date**: July 8th, 2026
- **Summary of Changes**: Piped raw sensor Z into accumulator in `detectMu`.

### V1.54
- **Date**: July 8th, 2026
- **Summary of Changes**: Applied exponential moving average (EMA) smoothing to vertical Z-acceleration (alpha = 0.05).

### V1.55
- **Date**: July 8th, 2026
- **Summary of Changes**: Implemented per-wheel speed accumulator for multi-sample averaging.

### V1.56
- **Date**: July 8th, 2026
- **Summary of Changes**: Tracked peak wheel speed per tick to prevent signal dropout.

### V1.57
- **Date**: July 8th, 2026
- **Summary of Changes**: Switched wheel speed accumulator to track minimum wheel speeds.

### V1.58
- **Date**: July 8th, 2026
- **Summary of Changes**: Added secondary minimum wheel speed tracking buffers `wsMin1` and `wsMin2`.

### V1.59
- **Date**: July 8th, 2026
- **Summary of Changes**: Adjusted speed thresholds: `MIN_SPEED = 2.235 m/s` (5 mph), `MIN_ADAPT_SPEED = 6.705 m/s` (15 mph).

### V1.60
- **Date**: July 8th, 2026
- **Summary of Changes**: Lowered `MIN_ADAPT_SPEED` to 2.235 m/s.

### V1.61
- **Date**: July 8th, 2026
- **Summary of Changes**: Increased `MIN_SPEED` to 3.0 m/s.

### V1.62
- **Date**: July 8th, 2026
- **Summary of Changes**: Increased `MIN_ADAPT_SPEED` to 3.2 m/s.

### V1.63
- **Date**: July 8th, 2026
- **Summary of Changes**: Tuned `TARGET_SMOOTHING = 0.95` and surface smoothing to 0.40.

### V1.64
- **Date**: July 8th, 2026
- **Summary of Changes**: Doubled D-estimator decel window size from 40 to 80 ticks (0.4 s).

### V1.65
- **Date**: July 8th, 2026
- **Summary of Changes**: Fast surface adaptation test: `SMOOTHING = 0.20`, `WINDOW_SIZE = 20` (0.1 s).

### V1.66
- **Date**: July 8th, 2026
- **Summary of Changes**: Balanced surface adaptation: `SMOOTHING = 0.60`, `WINDOW_SIZE = 40`.

### V1.67
- **Date**: July 8th, 2026
- **Summary of Changes**: Zeroed target smoothing (`TARGET_SMOOTHING = 0.0`) for instant target changes.

### V1.68
- **Date**: July 8th, 2026
- **Summary of Changes**: Set `TARGET_SMOOTHING = 0.40`.

### V1.69
- **Date**: July 8th, 2026
- **Summary of Changes**: Set `TARGET_SMOOTHING = 0.60`.

### V1.70
- **Date**: July 8th, 2026
- **Summary of Changes**: Restored production default `TARGET_SMOOTHING = 0.95` and `SMOOTHING = 0.80`.

### V1.71
- **Date**: July 8th, 2026
- **Summary of Changes**: Added `isAbsWorking` diagnostic flag across all four wheels.

### V1.72
- **Date**: July 8th, 2026
- **Summary of Changes**: Implemented experimental feedforward baseline brake coefficient.

### V1.73
- **Date**: July 8th, 2026
- **Summary of Changes**: Re-enabled `USE_TIRE_SLIP_TARGET` with feedforward blending.

### V1.74
- **Date**: July 8th, 2026
- **Summary of Changes**: Raised `SLIP_TARGET_MAX` upper ceiling to 0.50.

### V1.75
- **Date**: July 8th, 2026
- **Summary of Changes**: Capped `SLIP_TARGET_MAX` to conservative 0.12 ceiling.

### V1.76
- **Date**: July 8th, 2026
- **Summary of Changes**: Expanded `SLIP_TARGET_MAX` ceiling to 0.60.

### V1.77
- **Date**: July 8th, 2026
- **Summary of Changes**: Blended jbeam tire slip target with consensus D-derived base slip.

### V1.78
- **Date**: July 8th, 2026
- **Summary of Changes**: Pre-Grace transition build. Reverted jbeam target blending in favor of pure `dest.baseTarget`.

### V1.79
- **Date**: July 8th, 2026
- **Summary of Changes**: Added active integral and derivative gain decoupling (`active_KI`, `active_KD`).

### V1.80
- **Date**: July 8th, 2026
- **Summary of Changes**: Alternative PID equation formulation: modulated brake coefficient around 1.0 baseline.

### V1.81
- **Date**: July 8th, 2026
- **Summary of Changes**: Added plant gain compensation scaling PID outputs against vehicle mass and brake torque capacity.

### V1.82
- **Date**: July 8th, 2026
- **Summary of Changes**: Calculated static brake-capacity-to-mass ratio.

### V1.83
- **Date**: July 8th, 2026
- **Summary of Changes**: Encapsulated PID parameters into structured `pid` table with `KP_MAX = 50.0`.

### V1.84
- **Date**: July 8th, 2026
- **Summary of Changes**: Lazy-initialized torque scale factor on the exact first frame of braking.

### V1.85
- **Date**: July 8th, 2026
- **Summary of Changes**: Direct FFI vehicle mass extraction via `obj:getNodeMass()` for exact vehicle inertia.

### V1.86
- **Date**: July 8th, 2026
- **Summary of Changes**: Calculated static axle load distribution based on vehicle center of gravity.

### V1.87
- **Date**: July 8th, 2026
- **Summary of Changes**: Cleaned up torque scaling and restored classical `KP = 6.0`.

### V1.88
- **Date**: July 8th, 2026
- **Summary of Changes**: Lowered gains to `KP = 5.0, KI = 0.3` to suppress hydraulic flutter.

### V1.89
- **Date**: July 8th, 2026
- **Summary of Changes**: Fine-tuned integral accumulation limits.

### V1.90
- **Date**: July 8th, 2026
- **Summary of Changes**: Restored standard gains `KP = 6.0, KI = 0.8`.

### V1.91
- **Date**: July 8th, 2026
- **Summary of Changes**: Hardened slip error calculation and anti-windup clamping.

### V1.92
- **Date**: July 8th, 2026
- **Summary of Changes**: **Implemented physical feedforward baseline: Estimated nominal brake pressure from longitudinal deceleration and normal load.**

### V1.93
- **Date**: July 8th, 2026
- **Summary of Changes**: Scaled feedforward by 2.0 to compensate for drivetrain inertia and aerodynamic downforce.

### V1.94
- **Date**: July 8th, 2026
- **Summary of Changes**: Implemented asymmetric PID gains: Separate proportional gain and integral rate for pressure building vs dumping.

### V1.95
- **Date**: July 8th, 2026
- **Summary of Changes**: Increased pressure-building integral rate to 100.0.

### V1.96
- **Date**: July 8th, 2026
- **Summary of Changes**: Refined asymmetric gains: Gentle P on pressure rise to prevent overshoot, aggressive dump on lockup detection.

### V1.97
- **Date**: July 8th, 2026
- **Summary of Changes**: Added per-wheel baseline cooldown timers and lock tick counters.

### V1.98
- **Date**: July 8th, 2026
- **Summary of Changes**: Accumulated pressure coefficients into per-wheel grip acceptance EMAs.

### V1.99
- **Date**: July 8th, 2026
- **Summary of Changes**: Disabled hard lockup guard temporarily to observe raw unconstrained PID behavior.

### V2.00
- **Date**: July 8th, 2026
- **Summary of Changes**: **Landmark Grace Build: Groundwork for true per-wheel normal load ($F_z$) dynamic transfer calculation and independent corner authority.** Lowered `KD` to 0.02 to eliminate derivative noise.

### V2.01
- **Date**: July 8th, 2026
- **Summary of Changes**: Added active chassis pitch angle tracking via `obj:getPitch()` for slope gravity compensation.

### V2.02
- **Date**: July 8th, 2026
- **Summary of Changes**: Restored `KD = 0.08`.

### V2.03
- **Date**: July 8th, 2026
- **Summary of Changes**: Confirmed `ffiSensors.sensorY` is body-frame gravity-cancelled, streamlined acceleration pipeline.

### V2.04
- **Date**: July 8th, 2026
- **Summary of Changes**: Re-enabled wheel deceleration hard lockup guard.

### V2.05
- **Date**: July 8th, 2026
- **Summary of Changes**: Hardened integrator windup bounds.

### V2.06
- **Date**: July 9th, 2026
- **Summary of Changes**: Wired stock dashboard ABS telltale light (`electrics.values.abs`) to controller activation state.

### V2.07
- **Date**: July 10th, 2026
- **Summary of Changes**: **All-time 120 mph record holder (310.93 ft / 1.547g). Tuned slip stepdown sustain duration to 0.12 s for high-speed aerodynamic stability.**

### V2.08
- **Date**: July 11th, 2026
- **Summary of Changes**: Added surface-change escape-path event counter to telemetry.

### V2.09
- **Date**: July 11th, 2026
- **Summary of Changes**: Decoupled UI gauge publishing to 30 Hz while maintaining 2 kHz internal simulation.

### V2.10
- **Date**: July 11th, 2026
- **Summary of Changes**: Added master toggle for low-speed gain schedule.

### V2.11
- **Date**: July 11th, 2026
- **Summary of Changes**: Toggled low-speed slip deepening off.

### V2.12
- **Date**: July 11th, 2026
- **Summary of Changes**: Re-enabled low-speed slip deepening and added brake effort gate.

### V2.13
- **Date**: July 11th, 2026
- **Summary of Changes**: Introduced normal load reliability gate: Verified minimum vertical load before updating mu.

### V2.14
- **Date**: July 11th, 2026
- **Summary of Changes**: **Implemented slip-error derivative low-pass filter (EMA smoothing) to eliminate numerical derivative spikes.**

### V2.15
- **Date**: July 11th, 2026
- **Summary of Changes**: Tuned derivative low-pass filter time constant `DERIV_TAU`.

### V2.16
- **Date**: July 11th, 2026
- **Summary of Changes**: Added low-speed fused re-anchor: Weighted blend of imuSpeed and wheel speeds below threshold.

### V2.17
- **Date**: July 11th, 2026
- **Summary of Changes**: **Implemented Bumpy-Surface D-Hold: Evaluated vertical acceleration variance (`bumpScore = |avgZ, filtZ|`) to freeze surface estimation on rough roads.**

### V2.18
- **Date**: July 11th, 2026
- **Summary of Changes**: Added state variables `dest.bumpScore`, `dest.bumpy`, and `dest.heldD`.

### V2.19
- **Date**: July 11th, 2026
- **Summary of Changes**: Held slip target at the peak value commanded during the last 0.2s when rough terrain is detected.

### V2.20
- **Date**: July 11th, 2026
- **Summary of Changes**: Toggled `BUMP_HOLD` flag off for comparative testing.

### V2.21
- **Date**: July 11th, 2026
- **Summary of Changes**: Bumpy surface fixed slip mode: Commanded constant slip target on all wheels during high bump scores.

### V2.22
- **Date**: July 11th, 2026
- **Summary of Changes**: Set `BUMP_SLIP = 0.20` fixed rough-road target.

### V2.23
- **Date**: July 11th, 2026
- **Summary of Changes**: Refined bumpy surface confidence gating.

### V2.24
- **Date**: July 11th, 2026
- **Summary of Changes**: Reset effort gate and freeze speed parameters.

### V2.25
- **Date**: July 11th, 2026
- **Summary of Changes**: Combined base gate with load reliability check.

### V2.26
- **Date**: July 11th, 2026
- **Summary of Changes**: Enabled effort gate below 15 mph (6.7 m/s).

### V2.27
- **Date**: July 11th, 2026
- **Summary of Changes**: Toggled effort gate off to evaluate pure slip response.

### V2.28
- **Date**: July 12th, 2026
- **Summary of Changes**: Toggled `SEED_FUSED_FROM_AVG = true`.

### V2.29
- **Date**: July 12th, 2026
- **Summary of Changes**: Implemented onset clean-start logic: Synchronized wheel speeds on the first braking tick.

### V2.30
- **Date**: July 12th, 2026
- **Summary of Changes**: Temporarily disabled 2D speed calculation to test longitudinal-only integral.

### V2.31
- **Date**: July 12th, 2026
- **Summary of Changes**: Re-enabled 2D speed calculation with rolling wheel IMU ceiling gate.

### V2.32
- **Date**: July 12th, 2026
- **Summary of Changes**: Added coasting exception to allow faster wheels to pull up fused speed when throttle is released.

### V2.33
- **Date**: July 12th, 2026
- **Summary of Changes**: Tightened coasting throttle threshold to 2%.

### V2.34
- **Date**: July 12th, 2026
- **Summary of Changes**: Replaced fastest wheel tracking with average of the two fastest rolling wheels.

### V2.35
- **Date**: July 12th, 2026
- **Summary of Changes**: Added internal fused-pipeline diagnostic telemetry signals.

### V2.36
- **Date**: July 12th, 2026
- **Summary of Changes**: De-spiked wheel speeds using two-wheel median ranking.

### V2.37
- **Date**: July 12th, 2026
- **Summary of Changes**: Added high-speed cutout preventing braking wheels from corrupting fused speed.

### V2.38
- **Date**: July 12th, 2026
- **Summary of Changes**: Disabled low-speed re-anchor to measure raw integral drift.

### V2.39
- **Date**: July 12th, 2026
- **Summary of Changes**: Restored low-speed re-anchor for stopping distance safety.

### V2.40
- **Date**: July 12th, 2026
- **Summary of Changes**: Lowered re-anchor trigger speed to 5.0 m/s (11.2 mph).

### V2.41
- **Date**: July 12th, 2026
- **Summary of Changes**: Tested removing 0.91 D bias factor (`1.00` scaling) to match peak friction.

### V2.42
- **Date**: July 12th, 2026
- **Summary of Changes**: Verified 1.00 D scaling matches peak grip 1.245g on ETK800.

### V2.43
- **Date**: July 12th, 2026
- **Summary of Changes**: Adopted 1.00 D scaling permanently for dry asphalt calibration.

### V2.44
- **Date**: July 12th, 2026
- **Summary of Changes**: Added peak-hunter state telemetry logging.

### V2.45
- **Date**: July 12th, 2026
- **Summary of Changes**: Converted peak-hunter settle phase from distance-based to time-based gating.

### V2.46
- **Date**: July 12th, 2026
- **Summary of Changes**: Disabled peak hunter to establish flat baseline.

### V2.47
- **Date**: July 12th, 2026
- **Summary of Changes**: Initiated fixed slip-target trim sweep: Commanded -0.06 trim.

### V2.48
- **Date**: July 12th, 2026
- **Summary of Changes**: Sweep iteration: Commanded -0.04 slip trim.

### V2.49
- **Date**: July 12th, 2026
- **Summary of Changes**: Sweep iteration: Commanded -0.02 slip trim.

### V2.50
- **Date**: July 12th, 2026
- **Summary of Changes**: Sweep iteration: Commanded 0.00 baseline trim.

### V2.51
- **Date**: July 12th, 2026
- **Summary of Changes**: Sweep iteration: Commanded +0.02 slip trim.

### V2.52
- **Date**: July 12th, 2026
- **Summary of Changes**: Concluded sweep, disabled experimental peak-hunter.

### V2.53
- **Date**: July 12th, 2026
- **Summary of Changes**: Added configurable snap gap and speed parameters.

### V2.54
- **Date**: July 12th, 2026
- **Summary of Changes**: Re-enabled IMU input filtering across all test suites.

### V2.55
- **Date**: July 12th, 2026
- **Summary of Changes**: High-speed brake stability tuning with IMU filters active.

### V2.56
- **Date**: July 12th, 2026
- **Summary of Changes**: **All-time 60 mph braking champion (76.18 ft / 1.577g). Peak friction clamping calibration with median acceleration filtering.**

### V2.57
- **Date**: July 12th, 2026
- **Summary of Changes**: Removed deprecated `USE_TIRE_SLIP_TARGET` in favor of self-contained mathematical slip model.

### V2.58
- **Date**: July 12th, 2026
- **Summary of Changes**: Added low-speed eruption damper to suppress proportional kick below 22 mph.

### V2.59
- **Date**: July 12th, 2026
- **Summary of Changes**: **Implemented asymmetric brake-command slew limiter (`FALL_SCALE = 0.2`) to prevent deep brake dumps.**

### V2.60
- **Date**: July 12th, 2026
- **Summary of Changes**: Tuned brake pressure release rate to 20% of nominal drop.

### V2.61
- **Date**: July 12th, 2026
- **Summary of Changes**: Disabled low-speed KP boost to test flat proportional control.

### V2.62
- **Date**: July 12th, 2026
- **Summary of Changes**: Relaxed brake decrease scale to `FALL_SCALE = 0.5` (50% retention).

### V2.63
- **Date**: July 12th, 2026
- **Summary of Changes**: Toggled off low-speed slip deepening term `(1+D)/carSpeed`.

### V2.64
- **Date**: July 13th, 2026
- **Summary of Changes**: Raw low-speed experiment: Disabled slip stepdown to observe unassisted PID.

### V2.65
- **Date**: July 13th, 2026
- **Summary of Changes**: Reanchor-only test: Disabled stepdown trigger.

### V2.66
- **Date**: July 13th, 2026
- **Summary of Changes**: Diagnostic override routing true physics velocity to reference speed.

### V2.67
- **Date**: July 13th, 2026
- **Summary of Changes**: Diagnostic sweep forcing fixed slip target via electrics.

### V2.68
- **Date**: July 13th, 2026
- **Summary of Changes**: **Introduced Edge-Rider Hunter (Mode 1): Disregarded fixed target to actively track maximum longitudinal grip derivative.**

### V2.69
- **Date**: July 13th, 2026
- **Summary of Changes**: Implemented per-axle brake linking (fronts paired, rears paired) to guarantee zero yaw induced by ABS.

### V2.70
- **Date**: July 13th, 2026
- **Summary of Changes**: Configured independent front/rear axle brake pressure limits.

### V2.71
- **Date**: July 13th, 2026
- **Summary of Changes**: **Introduced Extremum Seeker (Mode 2): Online sliding-mode perturbation adapting slip target toward peak friction.**

### V2.72
- **Date**: July 13th, 2026
- **Summary of Changes**: Re-enabled slip stepdown and low-speed deepening, clean reference build.

### V2.73
- **Date**: July 13th, 2026
- **Summary of Changes**: Synchronized runtime slip target reading with jbeam definitions.

### V2.74
- **Date**: July 13th, 2026
- **Summary of Changes**: True velocity A/B diagnostic verification.

### V2.75
- **Date**: July 13th, 2026
- **Summary of Changes**: Cached per-wheel rotator tables and front/rear logical flags for reduced CPU overhead.

### V2.76
- **Date**: July 13th, 2026
- **Summary of Changes**: SBR platform calibration: Floored grip multiplier at 1.0 to guarantee high gain on low friction.

### V2.77
- **Date**: July 13th, 2026
- **Summary of Changes**: Low-mu ABS extension: Kept ABS active deeper into the stop on slick surfaces.

### V2.78
- **Date**: July 13th, 2026
- **Summary of Changes**: Ice friction calibration: Mu-scaled slip target to prevent wheel stall on slick terrain.

### V2.79
- **Date**: July 14th, 2026
- **Summary of Changes**: **Introduced 'Weissach' High-Mu Cutout: On confirmed high grip (D > 1.1), cleanly terminates ABS intervention near standstill.**

### V2.80
- **Date**: July 14th, 2026
- **Summary of Changes**: Stabilized high-grip termination boundaries.

### V2.81
- **Date**: July 15th, 2026
- **Summary of Changes**: **Introduced Common-Mode Slip Governor (`slipGov`): 4-bin Recursive Least Squares (RLS) Pacejka estimator attempting online peak-slip tracking.**

### V2.82
- **Date**: July 16th, 2026
- **Summary of Changes**: Wired Slip Governor internal signals (`lambdaStar`, `govMult`, `trueSlipPack`, `govEvents`) into the pushed telemetry stream.

### V2.83
- **Date**: July 16th, 2026
- **Summary of Changes**: Widened Slip Governor authority trim bounds to `GM_MIN = 0.80, GM_MAX = 1.20`.

### V2.84
- **Date**: July 18th, 2026
- **Summary of Changes**: Prepared Slip Governor to directly replace jbeam slip target (`TARGET_MODE = false`).

### V2.85
- **Date**: July 18th, 2026
- **Summary of Changes**: Burckhardt RLS cadence and decimation timing fix.

### V2.86
- **Date**: July 18th, 2026
- **Summary of Changes**: Activated `TARGET_MODE = true`: Slip governor lambda* drove target slip directly.

### V2.87
- **Date**: July 19th, 2026
- **Summary of Changes**: Deactivated `TARGET_MODE = false` after A/B testing revealed online governor estimation choked braking force. SBR set 75.81 ft record.

### V2.88
- **Date**: July 19th, 2026
- **Summary of Changes**: **Completely stripped out the jbeam slip-target system (`USE_JBEAM_SLIP_TARGET` removed) in favor of pure self-contained mathematics.**

### V2.89
- **Date**: July 18th, 2026
- **Summary of Changes**: Purged all residual `absTargetBase` variables, seeded with static defaults.

### V2.90
- **Date**: July 18th, 2026
- **Summary of Changes**: **Introduced Raw Mode: Commanded constant `0.04 + Dj*0.10` target across all vehicle speeds.**

### V2.91
- **Date**: July 18th, 2026
- **Summary of Changes**: Re-enabled low-speed slip deepening to ensure smooth final vehicle stop.

### V2.92
- **Date**: July 18th, 2026
- **Summary of Changes**: Snapshotted 2 kHz fastest wheel speed `lastMaxWs` for high-refresh UI display.

### V2.93
- **Date**: July 18th, 2026
- **Summary of Changes**: Zeroed target smoothing (`TARGET_SMOOTHING = 0.0`) for zero-lag raw slip tracking.

### V2.94
- **Date**: July 18th, 2026
- **Summary of Changes**: **Introduced Physics Feedforward: Computed nominal brake duty cycle required to hold each wheel at its grip limit.**

### V2.95
- **Date**: July 18th, 2026
- **Summary of Changes**: Flat slip-target override sweep to benchmark peak grip without feedforward droop.

### V2.96
- **Date**: July 18th, 2026
- **Summary of Changes**: Derived 'honest target' calibration for ETK800 platform (0.12, 0.24 band).

### V2.97
- **Date**: July 18th, 2026
- **Summary of Changes**: Retuned integral gain for feedforward era (evaluated KI = 0.3 vs 0.8).

### V2.98
- **Date**: July 18th, 2026
- **Summary of Changes**: Confirmed KI = 0.8 provides superior transient bite over KI = 0.3.

### V2.99
- **Date**: July 19th, 2026
- **Summary of Changes**: **Introduced Stop-Scored Extremum Seeker (Slip Seeker v1): Automatically adjusted target slip between consecutive brake stops based on stopping distance.**

### V3.00
- **Date**: July 19th, 2026
- **Summary of Changes**: **Introduced Loop-Reconciliation Logging: Decomposed and logged individual P, I, and D terms per logical wheel at 2 kHz.**

### V3.01
- **Date**: July 19th, 2026
- **Summary of Changes**: Fixed single-payload forward declaration between `runTick` telemetry push and UI hooks.

### V3.02
- **Date**: August 29th, 2026
- **Summary of Changes**: Tightened slip stepdown sustain duration to 0.02 s for instant recovery.

### V3.03
- **Date**: July 25th, 2026
- **Summary of Changes**: Restructured vertical Z-acceleration filtering and multi-sample wheel speed integration.

### V3.04
- **Date**: July 25th, 2026
- **Summary of Changes**: Added automatic tire identity reseeding from dynamic grip law `clamp(0.06 + 0.12*D, 0.10, 0.22)`.

### V3.05
- **Date**: July 25th, 2026
- **Summary of Changes**: Restored faithful V2.72 baseline graft with optional jbeam target bypass.

### V3.06
- **Date**: July 25th, 2026
- **Summary of Changes**: Fixed wheel object property mapping (`slipRatioTarget` vs `absSlipRatioTarget`).

### V3.07
- **Date**: July 27th, 2026
- **Summary of Changes**: Set `SLIP_STEPDOWN_VMIN = 2.235 m/s` minimum speed gate for stepdown logic.

### V3.08
- **Date**: July 27th, 2026
- **Summary of Changes**: Re-added isolated `(1+D)/carSpeed` slip deepener as the sole dynamic target modifier.

### V3.09
- **Date**: July 27th, 2026
- **Summary of Changes**: Fixed slip target test: Commanded `FIXED_SLIP_TARGET = 0.145`.

### V3.10
- **Date**: July 27th, 2026
- **Summary of Changes**: Fixed slip target test: Commanded `FIXED_SLIP_TARGET = 0.146`.

### V3.11
- **Date**: July 27th, 2026
- **Summary of Changes**: Fixed slip target test: Commanded `FIXED_SLIP_TARGET = 0.147`.

### V3.12
- **Date**: July 27th, 2026
- **Summary of Changes**: **Integrated Flat-Pack Stop-Scored Extremum Seeker adapting slip targets across multi-run testing.**

### V3.13
- **Date**: July 27th, 2026
- **Summary of Changes**: Disabled low-speed slip deepening during active seeker operation.

### V3.14
- **Date**: August 26th, 2026
- **Summary of Changes**: Production release candidate. Consolidated 160-column telemetry export, tightened stepdown timing, and finalized sensor fusion pipeline.

### V3.15
- **Date**: September 3rd, 2026
- **Summary of Changes**: **Introduced Snap-Undo Logic: Upward speed snaps are treated as provisional and immediately reverted if wheel decelerates.**

### V3.16
- **Date**: September 3rd, 2026
- **Summary of Changes**: Added post-undo latch: Holds pre-snap D estimate until the live estimator stabilizes without snaps.

### V3.17
- **Date**: September 4th, 2026
- **Summary of Changes**: **Introduced Unload Gate: Freezes D-estimator when tires carry less than `UNLOAD_SUPPORT_MIN` normal force (crest, jump, dip).**

### V3.18
- **Date**: September 4th, 2026
- **Summary of Changes**: Added gradient pitch-rate compensation to prevent slope changes from corrupting longitudinal acceleration.

### V3.19
- **Date**: September 4th, 2026
- **Summary of Changes**: **Introduced Airborne Axle Detection: Pre-arms without pre-loading, cuts brake command to floor when an axle becomes airborne.**

### V3.20
- **Date**: September 4th, 2026
- **Summary of Changes**: **Introduced Flight Gate: Senses total vehicle body support ($F_z$ normal load) to inhibit false lockup triggers during jumps.**

### V3.21
- **Date**: September 4th, 2026
- **Summary of Changes**: Configured Flight Gate operational mode to restore baseline D upon ground touchdown.

### V3.22
- **Date**: September 4th, 2026
- **Summary of Changes**: **Introduced D-Estimator v2: Per-wheel independent grip estimator using suspension geometry and linear regression.**

### V3.23
- **Date**: September 4th, 2026
- **Summary of Changes**: Added linear detrending against time in D-Estimator v2 to eliminate speed-induced mu drift.

### V3.24
- **Date**: September 5th, 2026
- **Summary of Changes**: Hardened D2 failure timers and baseline parameters before loose-surface expansion.

### V3.25
- **Date**: September 5th, 2026
- **Summary of Changes**: **Introduced Loose-Surface Deep-Slip Regime (v1): Probes deep slip targets (1.00 = full wheel lock) on gravel/sand/snow for wedge-plow braking.**

### V3.26
- **Date**: September 5th, 2026
- **Summary of Changes**: Implemented gated recovery timers and exit thresholds for deep-slip regime.

### V3.27
- **Date**: September 5th, 2026
- **Summary of Changes**: Deep-slip v3 banded: Added surface level gate and bounded recovery window (0.4 s to 1.5 s).

### V3.28
- **Date**: September 7th, 2026
- **Summary of Changes**: Added diagnostics tracking support sum, axle sum, and level averages during deep slip.

### V3.29
- **Date**: September 7th, 2026
- **Summary of Changes**: Added derivative filter settling gate and tightened low-mu threshold (`MU_LO = 0.35`).

### V3.30
- **Date**: September 7th, 2026
- **Summary of Changes**: **`EXP_pidfix` Landmark: Integrated Integral Anti-Windup, Derivative Low-Pass Smoothing (`DERIV_SMOOTH`), and `SAMPLE_ACCUM` (average wheel speed across tick).**

### V3.31
- **Date**: July 12th, 2026
- **Summary of Changes**: Historical archive state capturing pre-median sensor fusion configuration.

### V3.32
- **Date**: July 14th, 2026
- **Summary of Changes**: Desktop repository development tree snapshot.

### V3.33
- **Date**: July 19th, 2026
- **Summary of Changes**: Pre-dprobe controller state captured from vehicle runtime directory.

### V3.34
- **Date**: September 7th, 2026
- **Summary of Changes**: Pre-repository synchronization build of the classical controller.

### V4.00
- **Date**: September 7th, 2026
- **Summary of Changes**: **Public Repository Milestone Release: Streamlined, fully-instrumented DynamicABS core with clean architectural numbering restart.**

## Note on the release candidate

The build listed below was renamed rather than superseded. It carries the id V4.00 now, so the two entries describe one build.

### V3.37
- **Date**: September 7th, 2026
- **Summary of Changes**: Cleaned and refactored V2.82 controller baseline with legacy debug code purged, telemetry paths streamlined, and comments modernized, serving as the direct release candidate prior to the formal repository version numbering restart as V4.00.

## Appendix: builds outside the main lineage

These were registered briefly and then unregistered, because they belong to different controller families rather than to this lineage. The files are kept in the archive under an unregistered folder. They are listed here so the record stays complete.

### V3.35
- **Date**: September 7th, 2026
- **Summary of Changes**: **`GEMINI-ABS / IPT Adaptation Landmark`: Introduced Per-Wheel Inflection Peak Trimming (IPT) ,  a model-free real-time extremum observer detecting incipient wheel breakaway ($\dot{\omega}$ rate of drop diverging vs vehicle deceleration by $> 1.5\times$), dynamically latching the measured peak slip ratio, and clamping the dynamic slip target to 92% of peak ($0.92 \times \lambda_{peak}$) for the remainder of the stop, avoiding active seeker oscillation with surface softening un-latch and flight gate interlocks.**

### V3.36
- **Date**: September 7th, 2026
- **Summary of Changes**: Experimental machine-learning residual ABS controller branch (`dynamicabs_ml`). Investigated neural network policy intervention and learned slip compensation overlaid on classical hydraulic boundaries.
