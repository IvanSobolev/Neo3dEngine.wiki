[English](Architecture-and-Rendering) | [Русский](Architecture-and-Rendering-RU)

# Architecture & Rendering Pipeline

This section describes the core architecture of Neo 3D, detailing the execution loop, the multi-threaded CPU raytracing process, and console buffer optimizations.

---

## Core Execution Loop

The engine's lifecycle is managed by the `Frame` class. It hosts the blocking `MainLoop()`, which synchronizes frame timing, input polling, game state updates, and rendering.

<img width="1036" height="582" alt="Game Loop" src="https://github.com/user-attachments/assets/aa865b54-e537-4c97-9f4a-8f6b3dcab93d" />

### Execution Flow per Frame
1. **Time Measurement**: `GameTime.StartFrame()` captures the starting timestamp of the current loop iteration.
2. **Input Polling**: `Input.Update()` polls the OS-specific API or terminal buffer to update keyboard states.
3. **Scene Logic**: `_activeScene.Update()` executes custom behaviors (object movement, rotations, custom scripts) using the calculated `GameTime.GetDeltaTime()`.
4. **Scene Rendering**: `_screen.RenderFrame(_activeScene)` triggers the raytracing process on the CPU.
5. **Debug UI**: System statistics (like current FPS) and custom debug overlays are drawn on top of the rendered scene.
6. **Time Delta Calculation**: `GameTime.EndFrame()` calculates the exact execution duration of the frame, updating the delta-time and FPS counter.

---

## Raytracing Rendering Pipeline

The engine uses a pure Software Raytracer. All color and depth calculations are distributed across CPU cores using `Parallel.For`.

<img width="1036" height="787" alt="Raytracing render pipline" src="https://github.com/user-attachments/assets/43c08783-22a6-4e33-9af3-1793be1e6d90" />

### Detailed Pipeline Stages:
1. **UV Mapping**: The system converts 2D pixel coordinates `(i, j)` into normalized coordinates in the range of `[-1, 1]` via `ConsoleScreenAsync.CalculateUV`, correcting for the terminal window's aspect ratio and the custom pixel aspect ratio (`11.0f / 24.0f`).
2. **Ray Generation**: Using the camera's rotation matrices and global position, `Camera.GetRayForUv` outputs a `Ray` with a defined origin and direction.
3. **Closest Intersection Search**: `DisplayManagerAsync.FindClosestIntersection` traverses the scene objects (`IDisplays`). It tests candidate intersections, updating `RenderData` with the nearest intersection distance, surface normal, and point of impact.
4. **Shading & Shadow Inquiries**:
   * If a hit is registered, the engine iterates over all active `Light` sources.
   * A shadow ray is cast from the hit point (offset slightly along the surface normal by an `epsilon` of `0.01f`) toward the light source.
   * If an obstacle blocks the shadow ray before it reaches the light, the point is treated as in shadow. Otherwise, Lambertian diffuse lighting and distance-based light attenuation are calculated.
5. **Writing Buffers**: Computed values are stored in `BrightnessBuffer` and `ColorBuffer`.

---

## Buffer Optimization & Console Drawing

Console output interfaces (`Console.Write`) are historically slow. Neo 3D bypasses this limitation with double-buffering and a color-run optimization implemented in `ConsoleScreenAsync.Present()`.

### Character Mapping
After the rendering step, the raw values in `BrightnessBuffer` are mapped to a 17-character ASCII gradient:
```csharp
const string Gradient = " .:!/r(l1Z4H9W8$@";
```
Every intensity is clamped and stored in `_charBuffer` as an ASCII character representing the surface brightness.

### UI Superimposition
Before flushing the frame, user interface elements managed by `UIManager` are written directly into `_charBuffer` and `ColorBuffer`. This allows text to be drawn exactly at defined coordinates, overwriting 3D rendering data below it.

<img width="417" height="360" alt="screenshots" src="https://github.com/user-attachments/assets/6e0a747a-8c7a-4e24-bee9-c75ec029838c" />

### Color-Run Rendering Optimization
Writing characters to the console one by one while changing colors is highly inefficient. `ConsoleScreenAsync` analyzes the buffer to find continuous segments ("runs") of pixels that share the exact same `ConsoleColor`.

```csharp
while (currentIndex < bufferLength)
{
    ConsoleColor currentColor = ColorBuffer[currentIndex];
    int runLength = 0;

    // Measure the length of identical color pixels
    while (currentIndex + runLength < bufferLength &&
           ColorBuffer[currentIndex + runLength] == currentColor)
    {
        runLength++;
    }

    // Apply color change only once per segment
    if (Console.ForegroundColor != currentColor)
    {
        Console.ForegroundColor = currentColor;
    }

    // Write the entire segment in one operation
    Console.Out.Write(_charBuffer, currentIndex, runLength);
    currentIndex += runLength;
}
```

This ensures that `Console.ForegroundColor` is modified only when a color boundary is crossed, speeding up the terminal update rates.