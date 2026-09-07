# Results: cornering

> The measured results on this wiki are withdrawn pending a validation check. The campaigns ran with the simulation faster than real time, which may have handicapped the baseline they were measured against. See the repository results page for the detail. The data is kept offline in full.

Sweeping left corners on flat ground at 60 miles per hour with full brake. The three steer angles were chosen from a campaign of 864 corner stops, at the angles where the controllers actually separate. The response is not smooth across steer angle, so all three regimes have to be sampled.

Stopping distance in metres, lower is better.

| Rank | Build | Steer 0.20 | Steer 0.50 | Steer 1.00 | Average against stock |
|---|---|---|---|---|---|
| 1 | V3.03 | 34.58 | 38.25 | 41.92 | -7.86 |
| 2 | V2.82 | 34.40 | 39.29 | 42.66 | -7.32 |
| 3 | V3.06 | 34.57 | 39.23 | 42.64 | -7.29 |
| 4 | V2.80 | 34.34 | 39.30 | 42.85 | -7.28 |
| 5 | V2.81 | 34.71 | 39.41 | 42.77 | -7.14 |
| 6 | V1.16 | 34.62 | 39.80 | 43.09 | -6.93 |
| 7 | V2.07 | 34.49 | 40.29 | 43.78 | -6.58 |
| 8 | V2.23 | 35.15 | 40.57 | 43.10 | -6.50 |
| 9 | V2.00 | 35.42 | 41.11 | 44.05 | -5.91 |
| 10 | V1.79 | 35.70 | 41.13 | 43.99 | -5.83 |
| 11 | V2.53 | 35.75 | 41.64 | 43.97 | -5.65 |
| 12 | V2.54 | 35.87 | 42.15 | 43.61 | -5.56 |
| 13 | V2.55 | 36.13 | 41.91 | 44.31 | -5.32 |
| 14 | V2.56 | 35.88 | 42.52 | 43.99 | -5.31 |
| 15 | V3.14 | 36.97 | 44.81 | 45.54 | -3.67 |
| 16 | V1.10 | 35.55 | 45.47 | 46.86 | -3.48 |
| 17 | V1.15 | 35.55 | 45.64 | 47.28 | -3.28 |
| 18 | V1.12 | 35.83 | 45.56 | 47.43 | -3.17 |
| 19 | V1.44 | 35.65 | 45.67 | 47.59 | -3.13 |
| 20 | V1.09 | 35.85 | 45.73 | 47.55 | -3.06 |
| 21 | V1.17 | 35.72 | 46.92 | 47.43 | -2.75 |
| 22 | V1.40 | 38.30 | 46.79 | 47.04 | -2.06 |
| 23 | live_pidfix | 38.31 | 47.64 | 47.49 | -1.63 |
| 24 | ABS-1F | 38.79 | 48.16 | 47.63 | -1.25 |
| 25 | V1.39 | 39.35 | 47.71 | 47.58 | -1.23 |
| 26 | V3.13 | 43.26 | 47.04 | 44.73 | -1.09 |
| 27 | banded_0905 | 39.64 | 47.99 | 47.84 | -0.95 |

Stock ABS reference: 41.93 metres at steer 0.20, 46.46 metres at steer 0.50, 49.93 metres at steer 1.00.

![Cornering](https://raw.githubusercontent.com/ITakeCake/DynamicABS/main/results/charts/sheet_combined_8k.png)
