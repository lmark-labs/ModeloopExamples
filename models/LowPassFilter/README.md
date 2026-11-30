# Low-Pass Filter

This first-order filter computes `y[k] = 0.4 × x[k] + 0.5 × y[k−1]`, with the stored output initialized to zero. The previous-output term smooths rapid changes. The steady-state gain is 0.8, so a constant input of 4 gives an output of 3.2.

## Open in Modeloop

[Open Low-Pass Filter in Modeloop](https://modeloop.app/examples/low-pass-filter)

The [standalone MDL](LowPassFilter.mdl) works with the `mdlp` CLI. To recreate the model in Modeloop, paste the sections below into the MDL editor.

```mdl
inputs:
    xK: float64
outputs:
    yK: float64
parameters:
    a: float64 = 0.5
    b: float64 = 0.4
diagram:
    previous = UnitDelay(filtered, initial=0.0)
    filtered = xK * b + a * previous
    yK = filtered
```

## Simulation

The input ramps from 0 to 4 over 2 s and then holds. The chart shows the first 3 s, including the transition to steady state. The output reaches 3.184 at 2 s and is within 0.001 of 3.2 by 2.05 s.

![Input ramp and low-pass output. The input levels off at 4, and the filtered output settles at 3.2.](simulation.png)

The trace comes from compiled C generated from the standalone MDL. All 1,000 samples match the bundled Modeloop example under the same input and timing.
