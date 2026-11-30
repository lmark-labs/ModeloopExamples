# Hysteresis

This model converts a numeric input to a Boolean state. The output switches on at or above the upper threshold of 0.6 and off at or below the lower threshold of 0.4. Between the thresholds a unit delay preserves the previous state. The stored state starts off.

![Hysteresis diagram in Modeloop showing the upper and lower threshold comparisons and the stored state.](overview.png)

## Open in Modeloop

[Open Hysteresis in Modeloop](https://modeloop.app/examples/hysteresis)

To recreate the model from text, open a model in Modeloop and paste the sections below into the MDL editor. The editor takes the component name from the open model.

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

### Try a higher switch-on threshold

In the MDL editor, change `High` from `0.6` to `1.0`, apply the change, and rerun the same scenario. The output switches back on at 2.48 s instead of 2.32 s, a delay of 160 ms. The switch-off threshold stays at `0.4`, so both runs switch off at 0.80 s.

![The rising sine crosses the 0.6 threshold before the 1.0 threshold. The shaded interval shows where only the original output is on.](parameter-comparison.png)
