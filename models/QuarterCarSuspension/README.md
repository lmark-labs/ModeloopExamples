# Quarter-Car Suspension

This model represents one corner of a vehicle as two coupled masses. A spring and damper connect the body to the wheel, and a tire spring connects the wheel to the road. A 1 ms callback computes the forces and integrates each mass’s acceleration and velocity. The model exposes body and wheel position and acceleration.

## Watch the suspension respond

![Animated quarter-car test rig with synchronized displacement and acceleration plots. The wheel follows the oscillating road platform while the body mass moves through a larger range and lags behind.](quarter-car-suspension.gif)

The road platform moves with the 1.2 Hz, ±25 mm sine input. The wheel hub and body mass follow `wheel_position_m` and `body_position_m`, and the tire’s contact patch follows the road. The animation tracks five seconds of samples from the callback generated from [QuarterCarSuspension.mdl](QuarterCarSuspension.mdl).

## How the animation maps to the model

- `SuspensionForceModel` combines the spring force from relative displacement with the damping force from relative velocity.
- `SprungMassAcceleration` applies that force to the body with the opposite sign. The callback integrates the resulting acceleration to obtain body velocity and the displacement shown in green.
- `WheelTireAcceleration` applies the suspension force to the wheel and includes the tire force from the difference between wheel and road displacement. The callback integrates the resulting acceleration to obtain wheel velocity and displacement.

![Quarter-Car Suspension in the Modeloop canvas, with the road source, dynamics callback, and body and wheel outputs.](overview.png)

## Open in Modeloop

[Open Quarter-Car Suspension in Modeloop](https://modeloop.app/examples/suspension)

To recreate the model from text, open a model in Modeloop and paste the sections below into the MDL editor. The editor takes the component name from the open model.

```mdl
outputs:
    body_position_m: float64
    wheel_position_m: float64
    body_acceleration_mps2: float64
    wheel_acceleration_mps2: float64
parameters:
    SuspensionStiffness: float64 = 16000.0
    SuspensionDamping: float64 = 1000.0
    TireStiffness: float64 = 190000.0
diagram:
    road = SineSource(amplitude=0.025, frequency=1.2, offset=0.0, phase=0.0)
    body_position_m, wheel_position_m, body_acceleration_mps2, wheel_acceleration_mps2 = callback QuarterCarSusp(road) every 1ms:
        body_position = Integral(body_velocity, initial=0.0)
        wheel_position = Integral(wheel_velocity, initial=0.0)
        body_velocity = Integral(body_acceleration, initial=0.0)
        wheel_velocity = Integral(wheel_acceleration, initial=0.0)
        suspension_force = container SuspensionForceModel(body_position, wheel_position, body_velocity, wheel_velocity):
            deflection = body_position - wheel_position
            relative_velocity = body_velocity - wheel_velocity
            force = deflection * SuspensionStiffness + relative_velocity * SuspensionDamping
            output force
        body_acceleration = container SprungMassAcceleration(suspension_force):
            acceleration = (suspension_force * -1.0) * 0.0034482758620689655
            output acceleration
        wheel_acceleration = container WheelTireAcceleration(suspension_force, road, wheel_position):
            tire_deflection = wheel_position - road
            net_force = suspension_force - tire_deflection * TireStiffness
            acceleration = net_force * 0.01694915254237288
            output acceleration
        output body_position, wheel_position, body_acceleration, wheel_acceleration
```

## Simulation

The built-in road source generates a 1.2 Hz sine wave with a 25 mm amplitude. The body and wheel start at rest. The wheel follows the road closely, while the body oscillates with a larger amplitude and a phase lag at this frequency.

Run MIL from 0 to 5 s with a 0.001 s step size. The input source is part of the model.

![Road, body, and wheel displacement over the first 5 seconds. The body oscillates more than the wheel at the chosen road frequency.](simulation.png)

### Try more suspension damping

In the MDL editor, change `SuspensionDamping` from `1000.0` to `1800.0` N·s/m, apply the change, and rerun the same simulation. Between 2 and 5 s, the peak absolute body displacement falls from **64.3 mm** to **43.0 mm**.

![Body displacement under the same road input with two damping values. The response has a smaller amplitude with 1,800 N·s/m.](parameter-comparison.png)
