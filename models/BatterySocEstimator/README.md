# Battery State-of-Charge Estimator

Estimate the remaining charge of a single lithium-ion cell. The estimator starts at 60% SoC, counts charge in and out on every sample, and uses relaxed terminal voltage to correct drift during rest.

![Model of Battery SOC directly in Modeloop canvas](<BatterySOC.png>)

## Watch the cell charge and discharge

![Animated lithium-ion cell cross-section with synchronized current and state-of-charge traces. Ion and electron flow reverses during charging and pauses at rest.](battery-soc.gif)

Each frame uses the same MIL sample for the readouts and plot cursors. The sign of `current` determines the illustrated direction of ion flow through the electrolyte and electron flow through the external circuit. In the last phase, at −20 °C, the capacity curve makes the same 6 A discharge reduce SoC faster than at 25 °C.

During the open-circuit rest, estimated SoC starts rising at 149 s as the voltage correction takes effect. The particle motion is schematic. The model estimates charge from the electrical inputs and temperature.

| Signal | Direction | Type | Unit | Meaning |
| --- | --- | --- | --- | --- |
| `current` | Input | `float32` | A | Positive when discharging, negative when charging |
| `voltage` | Input | `float32` | V | Cell terminal voltage |
| `temperature` | Input | `float32` | °C | Cell temperature |
| `soc` | Output | `float32` | Fraction | Estimated charge in the range [0, 1] |

## How it works

- **Coulomb counting.** Each step subtracts `current × sample_seconds / capacity_as` from the last bounded SoC. The capacity curve gives 3.0 Ah at 25 °C, 2.4 Ah at 0 °C and 1.8 Ah at −20 °C, with linear interpolation and endpoint clamping. The model stores capacity in ampere-seconds.
- **Rest detection.** Voltage correction is enabled on the 30th consecutive 1 s sample with `|current| ≤ 0.05 A`. A sample above the threshold resets the timer.
- **Voltage correction.** At rest, a bilinear `map_2d` converts voltage and temperature to an OCV-based SoC estimate. Each qualified sample moves the counted SoC 5% of the way toward that estimate. The updated value is clamped to [0, 1] before storage, so reversing current at a limit moves SoC immediately back into range.

The calibration values and 30 s rest window are illustrative. A real cell needs measured OCV and capacity data and a rest criterion that accounts for voltage relaxation.

## Open in Modeloop

Create a model named `BatterySocEstimator`, paste the following into the MDL editor and apply it. Run the model with a **1 s fixed step** to match `sample_seconds`. The [standalone MDL file](BatterySocEstimator.mdl) includes the component declaration for CLI use.

```mdl
inputs:
    current: float32
    voltage: float32
    temperature: float32
outputs:
    soc: float32
parameters:
    sample_seconds: float32 = 1.0
    rest_current_a: float32 = 0.05
    rest_seconds: float32 = 30.0
    correction_gain: float32 = 0.05
diagram:
    previous_soc = UnitDelay(bounded_soc, initial=0.6, type=float32)
    counted_soc = container CoulombCounting(current, temperature, previous_soc, sample_seconds):
        capacity_as = Block(temperature, kind="curve", ports=[{"name":"in","direction":"input"},{"name":"out","direction":"output"}], parameters={"x_data": [-20.0, 0.0, 25.0, 45.0], "y_data": [6480.0, 8640.0, 10800.0, 10800.0], "interpolation_type": "linear"})
        charge_removed_as = current * sample_seconds
        soc_removed = charge_removed_as / capacity_as
        counted_soc = previous_soc - soc_removed
        output counted_soc
    rested = container RestDetection(current, sample_seconds, rest_current_a, rest_seconds):
        zero_seconds = Constant(value=0.0, type=float32)
        previous_elapsed = UnitDelay(elapsed, initial=0.0, type=float32)
        near_zero_current = LessEqual(Abs(current), rest_current_a)
        elapsed_candidate = Saturation(previous_elapsed + sample_seconds, zero_seconds, rest_seconds)
        elapsed = Selector(near_zero_current, zero_seconds, elapsed_candidate)
        rested = GreaterEqual(elapsed, rest_seconds)
        output rested
    corrected_soc = container VoltageCorrection(counted_soc, voltage, temperature, rested, correction_gain):
        voltage_soc = Block(voltage, temperature, kind="map_2d", ports=[{"name":"x_in","direction":"input"},{"name":"y_in","direction":"input"},{"name":"out","direction":"output"}], parameters={"x_data": [3.0, 3.4, 3.7, 3.9, 4.2], "y_data": [-20.0, 0.0, 25.0, 45.0], "z_data": [[0.0, 0.0, 0.0, 0.0], [0.10, 0.08, 0.06, 0.05], [0.45, 0.40, 0.35, 0.33], [0.75, 0.72, 0.70, 0.68], [1.0, 1.0, 1.0, 1.0]]})
        voltage_error = voltage_soc - counted_soc
        adjustment = voltage_error * correction_gain
        zero_correction = Constant(value=0.0, type=float32)
        correction = Selector(rested, zero_correction, adjustment)
        corrected_soc = counted_soc + correction
        output corrected_soc
    observe bounded_soc = Saturation(corrected_soc, lower=0.0, upper=1.0)
    soc = bounded_soc
```

## Simulation

Set the stop time to 480 s. Give each input a table profile with **Previous** interpolation so the values hold between breakpoints.

| Start time (s) | Current (A) | Voltage (V) | Temperature (°C) |
| ---: | ---: | ---: | ---: |
| 0 | 6 | 3.60 | 25 |
| 120 | 0 | 3.90 | 25 |
| 240 | −3 | 4.10 | 25 |
| 360 | 6 | 3.55 | −20 |

Plot the logged `bounded_soc` signal, which feeds the public `soc` output. The warm discharge takes SoC from 60% to 53.3%. It holds there until the 30th rest sample at 149 s, then approaches the map value of 70%. Charging raises SoC to 73.2%. At −20 °C, the same 6 A discharge lowers SoC by 11.1 percentage points in 120 s, compared with 6.7 points at 25 °C.

![Model-in-the-loop traces showing SoC, current, voltage and temperature through warm discharge, rest, charge and cold discharge.](simulation.png)
