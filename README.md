# Blob Engine

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)
[![Maintenance: inactive](https://img.shields.io/badge/maintenance-inactive-orange)](#project-status)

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
| [Limitations](docs/limitations.md) | Known issues with code organization, ownership and simulation |

## Project status

Development and maintenance of this project have ended. The source code and documentation are available for learning and reference. You can also fork the project and improve it under its license.

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
