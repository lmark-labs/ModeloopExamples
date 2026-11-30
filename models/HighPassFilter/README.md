# High-Pass Filter

This first-order filter responds to changes in the input. It adds the current input minus the previous input to the previous output, then multiplies the result by `a = 0.9`. Both stored samples start at zero. A constant input produces an output that decays toward zero.

![High-Pass Filter diagram in Modeloop showing the input and output delays and the filter coefficient.](overview.png)

## Open in Modeloop

[Open High-Pass Filter in Modeloop](https://modeloop.app/examples/high-pass-filter)

To recreate the model from text, open a model in Modeloop and paste the sections below into the MDL editor. The editor takes the component name from the open model.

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

### Try a larger filter coefficient

In the MDL editor, change `a` from `0.9` to `0.98`, apply the change, and rerun the same scenario. At 1 Hz, the peak output magnitude rises from about 0.49 to 0.94 for an input amplitude of 1. The larger coefficient attenuates this sine wave less. The chart shows one cycle after the startup transient.

![One cycle of the input sine and two high-pass outputs. The output with a equal to 0.98 is closer in amplitude to the input.](parameter-comparison.png)
