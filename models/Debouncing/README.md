# Debouncing

This model accepts a new input value after it stays stable for `N = 3` consecutive samples. The counter `c` returns to zero when the input matches the accepted output `y`. A different candidate starts at one, even on the sample immediately after an output change. The output updates when the counter reaches three.

## Open in Modeloop

[Open Debouncing in Modeloop](https://modeloop.app/examples/debouncing)

To recreate the model from text, open a model in Modeloop and paste the sections below into the MDL editor. The editor takes the component name from the open model.

```mdl
inputs:
    x: float64
outputs:
    y: float64
    c: int32
parameters:
    N: int32 = 3
diagram:
    previous_input = UnitDelay(x, initial=0.0)
    previous_output = UnitDelay(next_output, initial=0.0)
    previous_count = UnitDelay(next_count, initial=0, type=int32)
    matches_output, matches_previous = container InputMatch(x, previous_output, previous_input):
        matches_output = LogicalAnd(LessEqual(x, previous_output), GreaterEqual(x, previous_output))
        matches_previous = LogicalAnd(LessEqual(x, previous_input), GreaterEqual(x, previous_input))
        output matches_output, matches_previous
    next_count = container CounterUpdate(matches_output, matches_previous, previous_count, N):
        incremented = Saturation(previous_count + 1.0, 0.0, N)
        candidate_count = Selector(matches_previous, 1.0, incremented)
        count = Selector(matches_output, candidate_count, 0.0)
        output count
    next_output = container OutputUpdate(next_count, N, x, previous_output):
        accepted = GreaterEqual(next_count, N)
        selected = Selector(accepted, previous_output, x)
        output selected
    c = next_count
    y = next_output
```

## Simulation

The input starts at 1 and steps to 2 at 2 s. With a 10 ms sample interval, the counter reaches three at 2.02 s and the output changes from 1 to 2. The chart zooms in on that transition and shows the counter below the input and output.

![Input and output around the step at 2 s. The counter reaches three at 2.02 s and the output updates on the same sample.](simulation.png)

With the initial output at zero, two consecutive transitions give this trace.

| Sample | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|
| Input `x` | 1 | 1 | 1 | 2 | 2 | 2 |
| Counter `c` | 1 | 2 | 3 | 1 | 2 | 3 |
| Output `y` | 0 | 0 | 1 | 1 | 1 | 2 |
