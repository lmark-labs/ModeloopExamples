# Inverted Pendulum

A cart moves horizontally to balance an inverted pendulum near its upright position. The model uses linearized cart and pendulum dynamics. A feedback controller calculates the cart force from cart position and velocity, pendulum angle and angular rate, and a reference force. A 1 ms callback updates the dynamics and publishes cart position, pendulum angle, and control force.

## Watch the pendulum balance

![Animated test rig with synchronized plots. The cart moves left as the pendulum recovers from a 2.86° tilt. The arrow shows the direction of the applied control force.](inverted-pendulum.gif)

The cart follows `cart_position_m`, and the rod rotates by `pendulum_angle_rad` relative to the dashed upright guide. The arrow follows the sign and magnitude of `control_force_n`. The animation and traces use the same samples from the callback generated from [InvertedPendulum.mdl](InvertedPendulum.mdl).

## How the animation maps to the model

- `StateFeedbackController` subtracts the weighted cart position, cart velocity, pendulum angle, and angular rate from the 0.2 N reference. The initial tilt produces an applied force of −2.30 N.
- `CartAccelerationModel` uses the applied force, cart velocity, and pendulum angle to compute the cart acceleration. The integrators turn that acceleration into velocity and position, which moves the cart along the rail.
- `PendulumAngleDynamics` uses the same force, velocity, and angle to compute angular acceleration. The integrators produce angular rate and angle, which rotate the rod and feed back into the controller.

![Inverted Pendulum in the Modeloop canvas, with the reference force, dynamics callback, and its three outputs.](overview.png)

## Open in Modeloop

[Open Inverted Pendulum in Modeloop](https://modeloop.app/examples/inverted-pendulum)

To recreate the model from text, open a model in Modeloop and paste the sections below into the MDL editor. The editor takes the component name from the open model.

```mdl
outputs:
    cart_position_m: float64
    pendulum_angle_rad: float64
    control_force_n: float64
parameters:
    PositionGain: float64 = -5.0
    VelocityGain: float64 = -5.0
    AngleGain: float64 = 50.0
    RateGain: float64 = 12.0
diagram:
    reference_force = StepSource(initial_value=0.0, final_value=0.2, step_time=0.0)
    cart_position_m, pendulum_angle_rad, control_force_n = callback InvertedPendulumDynamics(reference_force) every 1ms:
        cart_position = Integral(cart_velocity, initial=0.0)
        cart_velocity = Integral(cart_acceleration, initial=0.0)
        angle = Integral(angular_rate, initial=0.05)
        angular_rate = Integral(angular_acceleration, initial=0.0)
        control_force = container StateFeedbackController(cart_position, cart_velocity, angle, angular_rate, reference_force):
            feedback = cart_position * PositionGain + cart_velocity * VelocityGain + angle * AngleGain + angular_rate * RateGain
            force = reference_force - feedback
            output force
        cart_acceleration = container CartAccelerationModel(cart_velocity, control_force, angle):
            acceleration = control_force * 1.8181818181818181 + cart_velocity * -0.18181818181818182 + angle * 2.6754545454545453
            output acceleration
        angular_acceleration = container PendulumAngleDynamics(control_force, cart_velocity, angle):
            acceleration = control_force * 4.545454545454546 + cart_velocity * -0.4545454545454546 + angle * 31.213636363636365
            output acceleration
        output cart_position, angle, control_force
```

## Simulation

The pendulum starts at 0.05 rad from upright, and the built-in reference force steps to 0.2 N at the start. The angle crosses zero and settles back near upright. The cart initially moves in the negative direction and is about 41 mm from its starting point at 8 s.

Run MIL from 0 to 8 s with a 0.001 s step size. The input source is part of the model.

![Pendulum angle returns close to zero as the cart moves away from its starting position and settles.](simulation.png)
