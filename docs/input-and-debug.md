# Input and debug menu

[Back to README](../README.md)

Blob Engine lets you interact with points directly and experiment with simulation properties through the debug menu.

## Mouse interaction

[`input.cpp`](../Blob/src/core/input.cpp) implements `Input::Mouse::Drag(points, window)`, which is called before motion integration each frame.

| Action | Result |
| --- | --- |
| Hover over a point | Highlights it in yellow. |
| Hold the left mouse button over a point | Selects the point and moves it to the mouse position. It appears green. |
| Release the left mouse button | Releases the point and calculates a throw velocity. |

Hover detection compares the squared distance from the mouse to the point's center with its squared radius. A selected point is tracked through `selectedPoint` until the mouse button is released.

The release velocity uses this calculation.

```text
velocity = (mousePosition - previousMousePosition) * throwMultiplier
```

`throwMultiplier` defaults to `15.0f` and can be changed in [`input.h`](../Blob/include/core/input.h). The release calculation uses the mouse displacement since the previous update.

## Debug menu

`Editor::DrawDebugMenu(shape)` in [`debugmenu.cpp`](../Blob/src/editor/debugmenu.cpp) builds the ImGui panel. Values can be changed while running.

| Control | Default | Effect |
| --- | --- | --- |
| Gravity X | 0 | Horizontal gravity. |
| Gravity Y | 0 | Vertical gravity. Positive values pull points downward. |
| Damping | 0 | Reduces positive velocity components during integration. |
| Mass | 5 | Shared mass, affecting motion and spring acceleration. |
| Radius | 10 | Drawn and collision radius of every point. |
| Restitution | 0.85 | Controls normal velocity after circle collisions. |

The fields accept raw floating-point values. For typical behavior, use positive mass and radius, nonnegative damping, and restitution between zero and one. Keep the radius within half of the smaller dimension of the window so that the points fit inside the boundaries.

## Configuration

[`config.h`](../Blob/include/core/config.h) stores the default window and random generation settings.

| `GameWindow` setting | Default |
| --- | --- |
| `WINDOW_TITLE` | Blob Engine |
| `WINDOW_WIDTH` | 1400 |
| `WINDOW_HEIGHT` | 800 |
| `FRAME_RATE` | 60 |
| `VERTICAL_SYNC` | true |
| `ANTI_ALIASING` | 8 |

The main loop applies the window's title, dimensions, and frame rate limit. It creates anti-aliasing context settings but does not pass them to the window constructor. Currently, the vertical sync flag is unused.

[`random.cpp`](../Blob/src/core/random.cpp) uses `RandomValue` when generating initial conditions. Positions are sampled between zero and the window dimension minus `MIN_POSITION` (100 pixels). Each initial velocity component is sampled between `MIN_VELOCITY` (5) and `MAX_VELOCITY` (20). The random utility can also generate RGB colors.

Rebuild the application after changing source defaults.
