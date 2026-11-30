# Rate Limiter

This model caps how quickly an output can rise or fall. It compares the input with the previous output and clamps that difference before updating the output. With a 10 ms sample interval, the limits of −0.8 and +1.4 units per second allow changes of −0.008 to +0.014 per sample. The output starts at zero.

## Open in Modeloop

[Open Rate Limiter in Modeloop](https://modeloop.app/examples/rate-limiter)

The [standalone MDL](RateLimiter.mdl) works with the `mdlp` CLI. To recreate the model in Modeloop, paste the sections below into the MDL editor.

```mdl
inputs:
    xK: float32
outputs:
    yK: float32
parameters:
    Rdwn: float32 = -0.8
    Rup: float32 = 1.4
    Ts: float32 = 0.01
diagram:
    previous = UnitDelay(limited, initial=0, type=float32)
    requested_increment = xK - previous
    lower_increment = Rdwn * Ts
    upper_increment = Ts * Rup
    increment = Saturation(requested_increment, lower_increment, upper_increment)
    limited = increment + previous
    yK = limited
```

## Simulation

The input ramps from 0 to 8 over 4 s and then holds. Its rising slope is 2 units per second, so the output rises at the 1.4-unit-per-second limit and catches up at 5.72 s. The chart shows the first 6.5 s.

![Input ramp and rate-limited output. The output rises more slowly than the input and catches up after the input levels off.](simulation.png)

The trace comes from compiled C generated from the standalone MDL. All 1,000 samples match the bundled Modeloop example under the same input and timing.
