# Hysteresis

This model converts a numeric input to a Boolean state. The output switches on at or above the upper threshold of 0.6 and off at or below the lower threshold of 0.4. Between the thresholds a unit delay preserves the previous state. The stored state starts off.

## Open in Modeloop

[Open Hysteresis in Modeloop](https://modeloop.app/examples/hysteresis)

The [standalone MDL](Hysteresis.mdl) works with the `mdlp` CLI. To recreate the model in Modeloop, paste the sections below into the MDL editor.

```mdl
inputs:
    x: float64
outputs:
    y: bool
parameters:
    Low: float64 = 0.4
    High: float64 = 0.6
diagram:
    previous = UnitDelay(next_state, initial=0, type=bool)
    hold_or_off = Selector(LessEqual(x, Low), previous, Constant(value=0, type=bool))
    next_state = Selector(GreaterEqual(x, High), hold_or_off, Constant(value=1, type=bool))
    y = next_state
```

## Simulation

The input is a 0.4 Hz sine wave with amplitude 1.2, offset 0.1, and phase 0.9 rad. The chart shows the first 3 s of the run. The state switches off at about 0.80 s and back on at about 2.32 s as the sine crosses the two thresholds in opposite directions.

![Sine input and its two thresholds above the on/off output. The output retains its state while the input is between the thresholds.](simulation.png)

The trace comes from compiled C generated from the standalone MDL. All 1,000 samples match the bundled Modeloop example under the same input and timing.
