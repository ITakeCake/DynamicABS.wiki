# Test vehicles

Every car in these results runs a custom configuration rather than a factory trim, so the parts that
affect braking are listed instead of a trim name. The same configuration is used for both controllers,
and only the ABS part changes between a Dynamic ABS run and a Stock ABS run.

## Game versions

| Build | Version | Used for |
|---|---|---|
| BeamNG.drive | 0.39.4.0.20972 | the Surface Suite, which needs the recorded gridmap areas |
| BeamNG.tech | 0.37.6.0.18775 | straight line, cornering and the build comparison |

The two builds are different versions on purpose. The recorded test points and the terrain areas live in
the drive install, and the headless install loads no terrain, so surface testing cannot run there. Every
comparison is made against a Stock ABS baseline measured in the same install and the same session, so a
version difference between installs never enters a result.

## ETK 800

Custom configuration.

| Item | Part |
|---|---|
| Body | Sedan |
| Engine | 4.4 litre V8, race ECU, sport internals |
| Transmission | 8 speed automatic |
| Differentials | Active limited slip, front and rear |
| Brakes | Track discs front and rear, sport pads |
| Tyres | 245 35 R19 front, 265 35 R19 rear, sport plus |

## Hirochi SBR4

Custom configuration, race prepared. This is the SBR4, the mid engine model, not the Sunburst.

| Item | Part |
|---|---|
| Drivetrain | All wheel drive, race differentials front and rear, 3.44 final drive |
| Engine | 2.5 litre, race ECU, ultra internals, ultra mounts |
| Brakes | Race discs front and rear, race pads |
| Suspension | Race coilovers front and rear |
| Tyres | 210 650 R19 front, 295 25 R19 rear, race |
| Body | Custom bumpers, carbon rear lip and diffuser |

## Hirochi Scintilla

Custom configuration.

| Item | Part |
|---|---|
| Engine | 5.0 litre V10 |
| Differential | Rear |
| Brakes | Standard discs front and rear, semi race pads |
| Tyres | 245 30 R20 front, 305 30 R20 rear, sport plus |

## Gavril Roamer

Custom configuration. This is the outlier of the set and the reason its numbers sit well below the others.

| Item | Part |
|---|---|
| Engine | 5.5 litre V8, sport ECU, stage 3 internals |
| Transmission | 6 speed automatic |
| Differential | Rear limited slip |
| Brakes | Heavy discs at the front, **drums at the rear**, premium pads |
| Tyres | 265 75 R16 all terrain heavy, front and rear |

The rear drums matter. Measured over a 60 mile per hour stop, the Roamer's rear brakes sit within two
percent of their maximum torque for 90 percent of the braking window, against 18 percent on the ETK 800.
The rear axle runs out of clamping force before it reaches the grip limit, so there is nothing for any
ABS to regulate back there. That is a property of the vehicle, not of a controller, and it holds the
Roamer to roughly 0.9 g where the other cars reach 1.1 g and above.
