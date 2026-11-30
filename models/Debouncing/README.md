# Debouncing

This model holds its accepted output until the input differs from it for three consecutive samples. A counter increases on each differing sample, saturates at `N = 3`, and resets whenever the input matches the accepted output. At the threshold the model publishes the current input. Both the accepted value `y` and the counter `c` are available as outputs.

## Open in Modeloop

[Open Debouncing in Modeloop](https://modeloop.app/examples/debouncing)

The [standalone MDL](Debouncing.mdl) works with the `mdlp` CLI. To recreate the model in Modeloop, paste the sections below into the MDL editor.

```mdl
inputs:
    x: float64
outputs:
    y: float64
    c: int32
parameters:
    N: int32 = 3
diagram:
    previous_output = UnitDelay(next_output, initial=0.0)
    previous_count = UnitDelay(next_count, initial=0, type=int32)
    same = LogicalAnd(LessEqual(x, previous_output), GreaterEqual(x, previous_output))
    incremented = Saturation(previous_count + 1.0, 0.0, N)
    next_count = Selector(same, incremented, 0.0)
    accepted = GreaterEqual(next_count, N)
    next_output = Selector(accepted, previous_output, x)
    c = next_count
    y = next_output
```

## Simulation

The input starts at 1 and steps to 2 at 2 s. With a 10 ms sample interval, the counter reaches three at 2.02 s and the output changes from 1 to 2. The chart zooms in on that transition and shows the counter below the input and output.

![Input and output around the step at 2 s. The counter reaches three at 2.02 s and the output updates on the same sample.](simulation.png)

The trace comes from compiled C generated from the standalone MDL. All 1,000 samples match the bundled Modeloop example under the same input and timing.
