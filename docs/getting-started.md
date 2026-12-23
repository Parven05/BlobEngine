# Getting started

[Back to README](../README.md)

## Requirements

- Windows and Visual Studio 2022 with the **Desktop development with C++** workload, MSVC v143 and a Windows SDK.
- Git and a network connection.
- [vcpkg](https://github.com/microsoft/vcpkg) for SFML dependencies.

Dear ImGui and ImGui-SFML are already included in `Blob/external/`. Keep their existing project include paths.

## Build and run

### Set up vcpkg

If vcpkg is already installed and available on PATH, run `vcpkg integrate install` once if needed. Otherwise, in PowerShell, choose a directory outside the project and run:

```powershell
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg.exe integrate install
$env:Path = "$PWD;$env:Path"
```

The PATH assignment applies to this PowerShell session. You only need to enable Visual Studio's user-wide integration once per vcpkg installation.

### Restore dependencies

Open the project's root directory in the same PowerShell session. Create a local project manifest and add the dependency. Run the command to create the manifest only once.

```powershell
vcpkg new --application
vcpkg add port sfml
```

Use SFML 3.0.2 because the source targets the SFML 3 API. In the generated `vcpkg.json`, keep the dependencies and add this version override. Retain the generated `vcpkg-configuration.json` for the baseline.

```json
{
  "dependencies": ["sfml"],
  "overrides": [
    { "name": "sfml", "version": "3.0.2" }
  ]
}
```

### Build in Visual Studio

1. Open [Blob.sln](../Blob.sln).
2. Select **Debug | x64** or **Release | x64**.
3. Open the C++ project's properties. Select **All Configurations** and **x64**. Then, under **vcpkg**, set **Use Vcpkg Manifest** to **Yes** and the triplet to `x64-windows`. Keep automatic linking enabled.
4. Build with **Ctrl+Shift+B** and run with **F5**. If ImGui-SFML's direct OpenGL calls require it, retain or add the Windows SDK's `opengl32.lib` as a system dependency.

Visual Studio uses vcpkg to restore, include and link the package and copy required runtime DLLs. See [Microsoft's MSBuild integration guide](https://learn.microsoft.com/en-us/vcpkg/users/buildsystems/msbuild-integration/) for details.

## First run

Four circular points start at random positions with six springs connecting them.

- Hover over a point to highlight it.
- Hold the left mouse button to drag it and release to throw it.
- Use the **DebugMenu** panel to change gravity, damping and point properties.


## Troubleshooting

| Problem | Check |
| --- | --- |
| Dependency headers cannot be found | Verify vcpkg integration, manifest mode and the x64 triplet. |
| Library or runtime errors | Check the vcpkg build output and ensure automatic linking and app-local DLL deployment are enabled. |
| Compiler or API errors | Verify the toolset and SFML 3.0.2 override. |

Continue with the [architecture guide](architecture.md).