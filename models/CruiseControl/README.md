# Cruise Control

A PI controller regulates the speed of a 1,500 kg vehicle. The controller converts speed error into drive force, and the vehicle model subtracts rolling resistance and speed-dependent aerodynamic drag before integrating acceleration. A 1 ms callback publishes speed, drive force, and acceleration.

## Watch the vehicle respond

![Animated side view of the vehicle with synchronized speed and drive-force plots. At 2 seconds the target jumps from 72 to 100 km/h, the drive force rises to 6.44 kN, and the vehicle accelerates toward the target.](cruise-control.gif)

The road scrolls according to the simulated distance traveled. The readouts and plot cursors show the same instant in the 25-second run, sampled from the callback generated from [CruiseControl.mdl](CruiseControl.mdl).

## How the animation maps to the model

- `target_speed` supplies the setpoint. Its step at 2 s raises the requested speed from 20 to 27.78 m/s (72 to 100 km/h).
- `SpeedController_PI` compares the setpoint with the speed from the `Integral` block, published as `vehicle_speed_mps`, and produces `drive_force_n`. The force peaks at the step, then falls as the speed error shrinks.
- `VehicleAccelerationModel` subtracts road load from the drive force and divides by the vehicle mass to produce `vehicle_acceleration_mps2`. The `Integral` block converts acceleration to vehicle speed and feeds it back to the controller.

![Cruise Control in the Modeloop canvas, with the target-speed source, dynamics callback, and vehicle outputs.](overview.png)

## Open in Modeloop

[Open Cruise Control in Modeloop](https://modeloop.app/examples/cruise-control)

To recreate the model from text, open a model in Modeloop and paste the sections below into the MDL editor. The editor takes the component name from the open model.

```mdl
outputs:
    vehicle_speed_mps: float64
    drive_force_n: float64
    vehicle_acceleration_mps2: float64
parameters:
    Kp: float64 = 800.0
    Ki: float64 = 40.0
diagram:
    target_speed = StepSource(initial_value=20.0, final_value=27.78, step_time=2.0)
    vehicle_speed_mps, drive_force_n, vehicle_acceleration_mps2 = callback CruiseControlDynamics(target_speed) every 1ms:
        vehicle_speed = Integral(acceleration, initial=20.0)
        drive_force = container SpeedController_PI(target_speed, vehicle_speed):
            error = target_speed - vehicle_speed
            integrated_error = Integral(error, initial=0.0)
            force = Kp * error + integrated_error * Ki
            output force
        acceleration = container VehicleAccelerationModel(drive_force, vehicle_speed):
            speed_squared = vehicle_speed * vehicle_speed
            road_load = speed_squared * 0.42 + 150.0
            net_force = drive_force - road_load
            vehicle_acceleration = net_force * 0.0006666666666666666
            output vehicle_acceleration
        output vehicle_speed, drive_force, acceleration
```

## Simulation

The vehicle starts at 20 m/s. The built-in target steps from 20 to 27.78 m/s at 2 s. The drive force peaks at about 6.44 kN at the step and falls as the vehicle approaches the target speed.

Run MIL from 0 to 25 s with a 0.001 s step size. The input source is part of the model.

![The vehicle follows the target speed step. The drive force rises sharply at 2 s and falls as the speed error shrinks.](simulation.png)

### Try a larger proportional gain

In the MDL editor, change `Kp` from `800.0` to `1200.0`, apply the change, and rerun the same simulation. At 5 s, the vehicle reaches **26.97 m/s** instead of **26.13 m/s**. The drive-force peak at the target step rises from **6.44 kN** to **9.59 kN**.

![Speed and drive force with two proportional gains. The higher gain raises speed faster after the step and requires a larger peak force.](parameter-comparison.png)
