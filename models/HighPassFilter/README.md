# High-Pass Filter

This first-order filter responds to changes in the input. It adds the current input minus the previous input to the previous output, then multiplies the result by `a = 0.9`. Both stored samples start at zero. A constant input produces an output that decays toward zero.

## Open in Modeloop

[Open High-Pass Filter in Modeloop](https://modeloop.app/examples/high-pass-filter)

The [standalone MDL](HighPassFilter.mdl) works with the `mdlp` CLI. To recreate the model in Modeloop, paste the sections below into the MDL editor.

```mdl
inputs:
    in: float64
outputs:
    out: float64
parameters:
    a: float32 = 0.9
diagram:
    previous_input = UnitDelay(in, initial=0.0)
    previous_output = UnitDelay(filtered, initial=0.0)
    filtered = a * (in - previous_input + previous_output)
    out = filtered
```

## Simulation

The input is a 1 Hz sine wave with amplitude 1. The chart shows the first two cycles, including the initial transient. After settling, the filter output leads the input in phase and has lower amplitude for this frequency.

![First two cycles of a 1 Hz sine and the high-pass output. The output settles into a sine that leads the input and has lower amplitude.](simulation.png)

The trace comes from compiled C generated from the standalone MDL. All 1,000 samples match the bundled Modeloop example under the same input and timing.
