# Getting started

[Back to README](../README.md)

Blob Engine runs as an interactive desktop application. The repository contains a Visual Studio solution for Windows and the engine's C++ source code.

## Requirements

- Visual Studio 2022 with the **Desktop development with C++** workload, MSVC v143 and a Windows SDK.
- SFML 3 built for x64 and a compatible Visual C++ toolset.
- Git, if cloning from the command line.

Dear ImGui and ImGui-SFML are included in `Blob/external/` and compiled by the project. SFML itself must be supplied separately.

## Build and run

```powershell
git clone https://github.com/Parven05/BlobEngine.git
cd BlobEngine
```

1. Open [Blob.sln](../Blob.sln) in Visual Studio.
2. Select **Debug** and **x64** in the toolbar. Use **Release** for an optimized build.
3. Open the `Blob` project's properties for the selected configuration and platform.
4. Under **C/C++ > General > Additional Include Directories**, add the SFML `include` directory. Retain the existing ImGui paths.
5. Under **Linker > General > Additional Library Directories**, add the SFML `lib` directory.
6. Under **Linker > Input > Additional Dependencies**, add the appropriate SFML graphics, window and system libraries, plus `opengl32.lib` for ImGui-SFML. For dynamic linking, Debug libraries typically use `sfml-graphics-d.lib`, `sfml-window-d.lib` and `sfml-system-d.lib`. Release uses the corresponding names without `-d`.
7. Build with **Ctrl+Shift+B**. For dynamic linking, copy the matching SFML DLLs from its `bin` directory next to the resulting `Blob.exe`.
8. Run with **F5**.

The checked-in project places x64 builds under `build/x64/<Configuration>/Engine/`. Configure SFML locally or through your existing Visual Studio environment.

## First run

Four circular points start at random positions in a black window. Six springs connect every pair, pulling or pushing points toward their target separation.

- Hover over a point to highlight it in yellow.
- Hold the left mouse button over a point to drag it. The selected point turns green.
- Release the mouse button while moving it to throw the point.
- Change values in **DebugMenu** to explore how gravity, damping and point properties affect the simulation.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| `SFML/Graphics.hpp` cannot be found | SFML's include directory is configured for the active platform and configuration. |
| Unresolved external symbols | The SFML and OpenGL libraries are configured in the linker settings. |
| Missing DLL at startup | The SFML DLLs are beside `Blob.exe` and match the build. |
| SFML event API errors | The source uses SFML 3 event and window APIs. Check the installed version. |

Continue with the [architecture guide](architecture.md) to follow how the engine works.
