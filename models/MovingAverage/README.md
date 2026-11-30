# Moving Average

This model smooths a scalar input by averaging the current sample and the two preceding samples. Two cascaded Unit Delay blocks store the previous samples, and the model divides the sum of the three values by three.

```text
out[k] = (in[k] + in[k-1] + in[k-2]) / 3
```

Both delays start at zero. The first output is one third of the first input, and the second output still includes one zero. From the third execution onward, all three terms come from the input.

![Moving Average diagram in Modeloop showing two unit delays, the sum, and division by three.](overview.png)

## Open in Modeloop

[Open Moving Average in Modeloop](https://modeloop.app/examples/moving-average)

To recreate the model from text, open a model in Modeloop and paste the sections below into the MDL editor. The editor takes the component name from the open model.

```mdl
inputs:
    in: float64
outputs:
    out: float64
diagram:
    previous = UnitDelay(in, initial=0.0)
    two_samples_ago = UnitDelay(previous, initial=0.0)
    sample_sum = in + previous + two_samples_ago
    observe movingAverage = sample_sum / 3.0
    out = movingAverage
```

## Simulation

The input ramps from 1 to 2 over the first second and then holds at 2. The run lasts 10 seconds with a 10 ms sample interval. The plot shows the ramp through settling and a close-up of the first six samples.

![Moving average simulation with a close-up of the first six samples. The shaded interval marks the first 20 ms, while the three-sample window fills.](simulation.png)

Given Ts = 10 ms, the output starts at approximately 0.333, reaches 0.67 at 10 ms, and settles at 2 by 1.02 s. Once the three-sample window fills, the output trails the linear ramp by one sample.
