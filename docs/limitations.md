# Limitations

[Back to README](../README.md)

Blob Engine is an experimental physics sandbox. Its current code structure and implementation reflect an early learning project.

## Code structure and practices

- **Application organization.** [main.cpp](../Blob/src/main.cpp) directly manages window setup, input, simulation, spring construction and rendering. These responsibilities are tightly coupled, making individual systems harder to reuse or test.
- **Shared mutable state.** [Point](../Blob/include/core/gameobjects/point.h) stores mass, radius and restitution as static fields. The physics and input modules also use mutable namespace variables. This prevents independent configuration of points and simulation instances.
- **Separation of responsibilities.** [Spring force calculations](../Blob/src/core/physics/physics.cpp) also append lines for rendering. Graphics and simulation updates depend on the same state.
- **Object lifetime.** Springs and mouse selection store raw pointers to points owned by a vector. Modernizing ownership or using stable identifiers would make dynamic changes to the scene safer.

## Simulation correctness

- The integration function is named `Verlet::Apply()`, although it performs semi-implicit Euler integration. Gravity is also multiplied by mass before updating velocity.
- Damping affects only positive velocity components. Collision response can run for points already moving apart, and coincident centers are skipped.
- The debug menu permits unchecked mass and radius values. Zero mass can cause division by zero in spring calculations. The restitution control is also overwritten by the cached editor value.

## Performance and stability

Variable time steps, stiff springs and single-pass collision resolution can introduce unstable motion. Creating a spring for every pair of points and checking every pair for collision both require quadratic work as the point count grows.

See [physics](physics.md) and [simulation objects](simulation-objects.md) for implementation details.