# Simulation objects

[Back to README](../README.md)

The simulation uses three types. A point holds physical state, a shape groups points, and a spring connects two points.

## Point

Defined in [`point.h`](../Blob/include/core/gameobjects/point.h), with shared property defaults in [`point.cpp`](../Blob/src/core/gameobjects/point.cpp).

| Member | Description |
| --- | --- |
| `position` | Center of the point in window coordinates, measured in pixels. |
| `velocity` | Movement along X and Y, measured in pixels per second. |
| `color` | Display color. |
| `mass` | Shared mass of all points. Defaults to `5`. |
| `radius` | Shared circle radius in pixels. Defaults to `10`. |
| `restitution` | Shared coefficient used in circle collisions. Defaults to `0.85`. |

Mass, radius and restitution are static members, so changing them affects every point. Position, velocity and color belong to each individual point.

## Shape

Defined in [`shape.h`](../Blob/include/core/gameobjects/shape.h) and implemented in [`shape.cpp`](../Blob/src/core/gameobjects/shape.cpp).

- `maxPoints` determines how many points to create and defaults to four.
- `points` is the vector that owns the individual `Point` objects.
- `Initialize(window)` appends points with random positions and velocities.
- `Draw(window)` draws each point as an SFML circle centered at its position.

The main loop initializes the shape once before constructing its springs.

## Spring

Defined in [`spring.h`](../Blob/include/core/gameobjects/spring.h).

| Member | Description |
| --- | --- |
| `a`, `b` | Pointers to the two connected points. |
| `restLength` | Target distance between points, assigned by the main loop each frame. |
| `springConstant` | Stiffness of the connection, assigned during construction. |

The spring stores connection data. `PhysicsEngine::Spring::ApplyForce()` calculates the forces.

## Changing the number of points

In [`main.cpp`](../Blob/src/main.cpp), set the desired count before calling `Initialize()`.

```cpp
Shape shape;
shape.maxPoints = 6;
shape.Initialize(window);
```

The existing nested loop creates one spring for every pair. For `n` points, there are `n * (n - 1) / 2` springs. Four points produce six springs, and six points produce fifteen.

The springs and mouse selection store pointers to points inside `Shape::points`. Adding or removing points after initialization can invalidate these pointers. To change the shape dynamically, clear any active selection and rebuild the connections when the point storage changes. Calling `Initialize()` again will append additional points.

See [physics](physics.md) for how the objects interact during the simulation.
