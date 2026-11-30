# Exponential Moving Average

This model smooths an input by combining 15% of the current sample with 85% of the previous output. A unit delay stores the output between samples and starts at zero. The weights sum to one, so the output approaches a constant input without a steady-state offset.

## Open in Modeloop

[Open Exponential Moving Average in Modeloop](https://modeloop.app/examples/exponential-moving-average)

The [standalone MDL](ExponentialMovingAverage.mdl) works with the `mdlp` CLI. To recreate the model in Modeloop, paste the sections below into the MDL editor.

```mdl
inputs:
    in: float64
outputs:
    out: float64
diagram:
    previous = UnitDelay(average, initial=0.0)
    average = in * 0.15 + 0.85 * previous
    out = average
```

## Simulation

The input ramps from 0 to 6 over 8 s and then holds. During the ramp the average trails the input by about 0.0425 signal units. The chart zooms in around 8 s, where the input stops rising and the average closes the gap.

![Input ramp and exponential moving average near the end of the ramp at 8 s. The average gradually converges to 6.](simulation.png)

The trace comes from compiled C generated from the standalone MDL. All 1,000 samples match the bundled Modeloop example under the same input and timing.
