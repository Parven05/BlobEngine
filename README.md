# Blob Engine

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)

A 2D physics sandbox written in C++17 using SFML 3 and Dear ImGui. It explores soft-body motion through points connected by springs.

![Blob Engine preview](https://github.com/user-attachments/assets/49c0833f-3977-4410-8063-ea471bbf5d38)

## Features

- Point and spring simulation
- Circle-to-circle and window boundary collisions
- Mouse dragging and throwing
- Live gravity, damping and point property controls

## Getting started

Requires Visual Studio 2022 with C++ support and vcpkg.

1. Set up vcpkg and restore SFML 3.0.2.
2. Open [Blob.sln](Blob.sln) and select **x64**.
3. Enable vcpkg manifest mode, then build and run with **F5**.

Follow the [setup guide](docs/getting-started.md) for detailed instructions.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Setup, build and simulation controls |
| [Architecture](docs/architecture.md) | Components, data flow and frame loop |
| [Simulation objects](docs/simulation-objects.md) | Points, shapes and springs |
| [Physics](docs/physics.md) | Motion, collisions and spring forces |
| [Input and debug menu](docs/input-and-debug.md) | Mouse interaction and simulation settings |

## Limitations

- **Physics accuracy.** Gravity is scaled by mass, and damping only reduces positive velocity components. These choices can produce asymmetric motion. See [Physics](docs/physics.md).
- **Stability.** Variable time steps, stiff springs and one-pass collision handling can produce instability or tunneling.
- **Scalability.** Every pair of points is connected by a spring and checked for collision, so computation grows quadratically.
- **Ownership.** Springs retain pointers into the point vector. Adding or removing points may invalidate those pointers. See [Simulation objects](docs/simulation-objects.md).

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
