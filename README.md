# Blob Engine

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)

Blob Engine is a 2D physics sandbox written in C++17 using SFML. It explores soft-body-style motion through points connected by springs, with interactive controls for experimenting with physics in real time.

![Blob Engine preview](https://github.com/user-attachments/assets/49c0833f-3977-4410-8063-ea471bbf5d38)

## Features

- Point and spring simulation
- Circle-to-circle and window boundary collisions
- Mouse dragging and throwing
- Live gravity, damping and point property controls
- SFML rendering and a Dear ImGui debug interface

## Getting started

1. Clone the repository and open `Blob.sln` in Visual Studio 2022.
2. Select the `x64` platform and configure SFML 3.
3. Build and run the `Blob` project.

Follow the [setup guide](docs/getting-started.md) for detailed instructions.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Build, run and interact with the simulation. |
| [Architecture](docs/architecture.md) | Project structure and the main application loop. |
| [Simulation objects](docs/simulation-objects.md) | Points, shapes and springs. |
| [Physics](docs/physics.md) | Motion, collisions, spring forces and damping. |
| [Input and debug menu](docs/input-and-debug.md) | Mouse controls, live settings and configuration. |

## License

Licensed under the [GNU General Public License v3.0](LICENSE).

## AI declaration

Blob Engine was developed without AI. AI assistance was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.
