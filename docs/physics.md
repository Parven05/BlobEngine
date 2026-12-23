# Physics

[Back to README](../README.md)

The physics functions are declared in [`physics.h`](../Blob/include/core/physics/physics.h) and implemented in [`physics.cpp`](../Blob/src/core/physics/physics.cpp). They operate directly on point positions and velocities.

## Coordinates and time

The window's top-left corner is `(0, 0)`. Positive X moves right and positive Y moves down. Point coordinates are measured in pixels. `dt` is the variable time step in seconds, measured once per frame.

## Motion integration

`PhysicsEngine::Verlet::Apply(Point& p, float dt)` updates a point using gravity, velocity, mass and damping.

The current implementation performs these calculations in order.

```text
force = gravity * mass
velocity += force * dt
position += velocity * dt
```

The `Verlet` namespace currently implements semi-implicit Euler integration. Gravity scales with point mass in this update.

The function then subtracts `damping * dt` from each positive component of velocity, clamping it to zero. Negative components are unaffected by this damping step. Gravity and motion damping default to zero.

## Window collisions

`PhysicsEngine::Collision::ResolveWindow(point, window)` checks whether a circle extends beyond the window edges.

When an edge is crossed, the corresponding position is clamped inside the window and its velocity component is reversed. This creates a bounce from the edge. Point restitution applies only to circle collisions.

## Circle collisions

`PhysicsEngine::Collision::ResolveCircle(a, b)` calculates the distance between point centers. They overlap when that distance is smaller than the sum of their radii.

For an overlapping pair, the function performs four steps.

1. Rotates both velocities into the coordinate system aligned with the collision normal.
2. Calculates new normal velocities using the masses, incoming velocities and restitution.
3. Rotates the velocities back to window coordinates.
4. Moves each point half of the overlap distance away from the other.

Pairs whose centers coincide exactly are skipped to avoid dividing by zero.

## Springs

`PhysicsEngine::Spring::ApplyForce(a, b, restLength, springConstant, dt)` applies Hooke's law and spring damping.

```text
displacement = currentLength - restLength
springForce = springConstant * displacement * direction
dampingForce = damping * dot(b.velocity - a.velocity, direction) * direction
totalForce = springForce + dampingForce
```

Here, `direction` is the normalized vector from `a` to `b`. Springs pull stretched points together and push compressed points apart. Spring damping reduces relative motion along the connection.

The function applies equal and opposite forces to the endpoints, divides by each mass to calculate acceleration and updates the velocities using `dt`. It also records endpoint positions in `linesToDraw` so the main loop can draw the connection. Springs with zero current length are skipped.

| Property | Default |
| --- | ---: |
| Spring stiffness (`springConstant`) | 60 |
| Rest length (`restLength`) | 100 pixels |
| Spring damping (`PhysicsEngine::Spring::damping`) | 10 |

## Tuning the simulation

- Change spring stiffness at construction in [`main.cpp`](../Blob/src/main.cpp) to adjust the force produced by an extension or compression.
- Change `spring.restLength` in the main loop to adjust the target separation.
- Change spring damping in [`physics.h`](../Blob/include/core/physics/physics.h) to adjust how quickly oscillations settle.
- Use the [debug menu](input-and-debug.md) to change point properties and motion settings while running.

The system uses a variable time step and checks collision pairs once per frame. Large time steps, stiff springs or crowded points can reduce stability. The number of pair checks and springs grows quadratically with the point count.
