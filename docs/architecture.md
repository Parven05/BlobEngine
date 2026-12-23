# Architecture

[Back to README](../README.md)

Blob Engine is a single C++ application. SFML handles the window, events and drawing. The engine coordinates simulation state, input, physics and debug controls.

## Project structure

```text
BlobEngine/
├── Blob.sln
├── Blob/
│   ├── Blob.vcxproj
│   ├── include/
│   │   ├── core/
│   │   │   ├── config.h
│   │   │   ├── gameobjects/
│   │   │   ├── physics/
│   │   │   ├── input.h
│   │   │   └── random.h
│   │   └── editor/
│   ├── src/
│   │   ├── core/
│   │   ├── editor/
│   │   └── main.cpp
│   └── external/
│       ├── Imgui/
│       └── Imgui-SFML/
└── docs/
```

The `include/` directory defines the engine's types and function interfaces. Most implementations live in `src/`, following the same structure.

## Main components

| Component | Responsibility |
| --- | --- |
| [`main.cpp`](../Blob/src/main.cpp) | Initializes the scene and coordinates each frame. |
| [`gameobjects/`](../Blob/include/core/gameobjects/) | Data for points, shapes and springs. |
| [`physics.cpp`](../Blob/src/core/physics/physics.cpp) | Updates motion, resolves collisions and applies spring forces. |
| [`input.cpp`](../Blob/src/core/input.cpp) | Selects, drags and throws points with the mouse. |
| [`random.cpp`](../Blob/src/core/random.cpp) | Generates random initial conditions. |
| [`config.h`](../Blob/include/core/config.h) | Window and random generation defaults. |
| [`debugmenu.cpp`](../Blob/src/editor/debugmenu.cpp) | Editable physics parameters in Dear ImGui. |

## Startup

`main()` creates the SFML window, initializes ImGui-SFML, sets the frame rate limit and starts a clock. It initializes a `Shape` and creates one spring for each unique pair of points. Each spring receives a stiffness of `60.0f`, and the points are colored white.

## Frame lifecycle

Every iteration of the main loop performs these steps in order.

1. **Process events** through SFML and forward them to ImGui-SFML. A close event closes the window.
2. **Measure time** using `sf::Clock::restart()`. Convert elapsed time to seconds (`dt`) and update ImGui.
3. **Handle input** by moving a selected point or assigning a release velocity.
4. **Integrate motion** and resolve window boundary collisions for each point.
5. **Resolve circle collisions** for every unique pair of points.
6. **Apply spring forces** to connected points, with a rest length of `100.0f`.
7. **Render** by clearing the window, building the debug menu, drawing points and spring lines, rendering ImGui and displaying the frame.

Spring forces update velocities after positions have been integrated. Their effect on position is seen during the next integration step. Debug menu changes are also applied after the current physics step.

## Data flow

The `Shape` owns its vector of points. Input and physics receive references to those points and modify their state. The spring collection holds pointers into that vector. Rendering reads the resulting state from the same objects.

For details on ownership and expanding the scene, see [simulation objects](simulation-objects.md).
