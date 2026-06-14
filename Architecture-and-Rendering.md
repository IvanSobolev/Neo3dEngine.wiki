[English](Architecture-and-Rendering) | [Русский](Architecture-and-Rendering-RU)

# Architecture & Rendering Pipeline

This section describes the core architecture of Neo 3D, detailing the execution loop, the multi-threaded CPU raytracing process, and console buffer optimizations.

---

## Core Execution Loop

The engine's lifecycle is managed by the `Frame` class. It hosts the blocking `MainLoop()`, which synchronizes frame timing, input polling, game state updates, and rendering.

<img width="1036" alt="Game Loop" src="https://github.com/user-attachments/assets/aa865b54-e537-4c97-9f4a-8f6b3dcab93d" />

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

<img width="1036" alt="Raytracing render pipline" src="https://github.com/user-attachments/assets/43c08783-22a6-4e33-9af3-1793be1e6d90" />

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

## Scene Graph & Geometry Queries (Display Managers)

To decouple the raytracer from concrete geometry types (such as `Sphere` or `Object3d`), Neo 3D introduces the `IDisplays` interface. Any class that implements `IDisplays` must define how it intersects with a ray by returning a `RenderData` structure:

```csharp
public interface IDisplays
{
    RenderData GetRenderData(Ray ray);
}
```

The coordination and querying of these objects are managed by implementations of `IDisplaysManager` or `IDisplaysManagerAsync`. The engine features two distinct managers, each serving a different architectural purpose based on thread safety.

<img width="1036" alt="ScenGeometryQuery" src="https://github.com/user-attachments/assets/77d0c111-62d5-4f34-ac9d-5b56f91e7320" />

### 1. Stateful Querying: `DisplaysManager`
The standard `DisplaysManager` implements `IDisplaysManager`. It uses internal state storage to process and sort intersection results:

```csharp
public class DisplaysManager : IDisplaysManager
{
    List<RenderData> _renderDatas = new List<RenderData>{ };
    
    public void FindAllRenderData(Ray ray, List<IDisplays> displays)
    {
        _renderDatas.Clear();
        // Traverses and stores all valid hits in a class-level list...
    }
    
    public RenderData GetNearbyRenderData()
    {
        // Finds and returns the closest RenderData from the stored list...
    }
}
```

* **Architectural Trade-Off**: Because `_renderDatas` is a private, mutable field of the class, **`DisplaysManager` is not thread-safe**. If multiple threads invoke `FindAllRenderData` simultaneously, they will corrupt the internal list. It is designed strictly for single-threaded execution.

### 2. Stateless Querying: `DisplayManagerAsync`
To support fast multi-threaded raytracing over multiple CPU cores without race conditions, Neo 3D introduces the stateless `DisplayManagerAsync`:

```csharp
public class DisplayManagerAsync : IDisplaysManagerAsync
{
    public RenderData FindClosestIntersection(Ray ray, List<IDisplays> displays)
    {
        RenderData closestData = RenderData.NoRender;

        foreach (var display in displays)
        {
            var currentData = display.GetRenderData(ray);
            if (currentData.Intersection > -1)
            {
                if (closestData.Intersection == -1 || currentData.Intersection < closestData.Intersection)
                {
                    closestData = currentData;
                }
            }
        }
        return closestData;
    }
}
```

* **Architectural Advantage**: `DisplayManagerAsync` holds absolutely no instance state. All calculations, comparisons, and `RenderData` tracking occur strictly on the execution thread's local stack. 
* **Parallel Execution**: Because it is completely stateless, it is **100% thread-safe**. This design allows the parallel loop inside `ConsoleScreenAsync.RenderFrame` to invoke `FindClosestIntersection` from dozens of threads concurrently, avoiding mutex locks, garbage collection pressure, or shared-memory data corruption.

---

## Console Output: Performance Bottlenecks & Solutions

Writing graphics to a terminal emulator faces severe performance limitations. In .NET, standard methods like `Console.Write` and `Console.SetCursorPosition` wrap native OS terminal API calls. These calls are slow due to:
* **User-to-Kernel Context Switches**: Every standard write operation triggers a system call.
* **Stream Synchronization & Locking**: Standard output streams perform thread-safe locking on every character written.
* **Frequent Console Buffer Flushes**: Changing console state (such as colors or positions) forces immediate flushing of output stream buffers.

Neo 3D evolves from a naive "dirty-pixel" synchronous approach to an optimized, parallelized, double-buffered system.

---

### Phase 1: Naive "Dirty-Pixel" Renderer (`ConsoleScreen`)

The older `ConsoleScreen` class attempts to minimize terminal updates by tracking current state inside a character array (`_screenChar`).

```csharp
public void Paint(char sim)
{
    if (_screenChar[_pixelPos.Y * _resolution.X + _pixelPos.X] != sim && 
        _pixelPos.X < Console.WindowWidth && 
        _pixelPos.Y < Console.WindowHeight)
    {
        Console.SetCursorPosition(_pixelPos.X, _pixelPos.Y);
        Console.Write(sim);
        _screenChar[_pixelPos.Y * _resolution.X + _pixelPos.X] = sim;
    }
}
```

#### How it works:
1. It allocates a flat character array `_screenChar` of size `Width * Height`.
2. Before rendering a pixel, it compares the target character with the character currently printed at that coordinate.
3. If they are identical, the write is skipped.
4. If they differ, it calls `Console.SetCursorPosition` and writes the new character.

#### Limitations:
While this optimization successfully avoids writing static regions of the screen, it becomes a major bottleneck under dynamic conditions. If the scene changes rapidly (e.g., during camera movement or light source manipulation), thousands of random pixels become "dirty" at once. This triggers thousands of individual `SetCursorPosition` and `Console.Write` system calls per frame, dropping performance to single-digit frames per second.

---

### Phase 2: Double-Buffered & Color-Run Optimized Renderer (`ConsoleScreenAsync`)

The modern `ConsoleScreenAsync` class decouples calculations from terminal updates using a double-buffering architecture and flat array structures.

<img width="1036" alt="Console Printing pipline" src="https://github.com/user-attachments/assets/076ae3e2-9ee9-4273-b55c-4d35abe64155" />

#### Parallel Shading & Character Mapping
Calculations are separated into independent, thread-safe stages. Ray intersections write into simple integer and enum arrays:
```csharp
BrightnessBuffer = new int[width * height];
ColorBuffer = new ConsoleColor[width * height];
```
Because `Parallel.For` iterations write exclusively to distinct, pre-allocated array indices (`j * Width + i`), the operation is thread-safe and executes across all CPU cores without locks. 

After completing pixel calculations, a separate parallel loop maps brightness integers to a 17-character ASCII gradient:
```csharp
const string Gradient = " .:!/r(l1Z4H9W8$@";
// ...
Parallel.For(0, BrightnessBuffer.Length, i =>
{
    int brightness = BrightnessBuffer[i];
    brightness = int.Clamp(brightness, 0, Gradient.Length - 1);
    _charBuffer[i] = Gradient[brightness];
});
```

#### UI Superimposition
Before flushing the frame, user interface elements managed by `UIManager` are written directly into `_charBuffer` and `ColorBuffer`. This allows text to be drawn exactly at defined coordinates, overwriting 3D rendering data below it.

<img width="417" alt="screenshots" src="https://github.com/user-attachments/assets/6e0a747a-8c7a-4e24-bee9-c75ec029838c" />

#### The "Color-Run" Drawing Algorithm (`Present`)
Instead of repositioning the cursor for individual pixels, `ConsoleScreenAsync` repositions the console cursor exactly once per frame using `Console.SetCursorPosition(0, 0)`.

It then scans `ColorBuffer` in a single pass to group adjacent characters that share the same `ConsoleColor` into segments ("runs").

```csharp
protected override void Present()
{
    Console.SetCursorPosition(0, 0);

    int bufferLength = _charBuffer.Length;
    int currentIndex = 0;

    while (currentIndex < bufferLength)
    {
        ConsoleColor currentColor = ColorBuffer[currentIndex];
        int runLength = 0;

        // Count contiguous pixels of identical color
        while (currentIndex + runLength < bufferLength &&
               ColorBuffer[currentIndex + runLength] == currentColor)
        {
            runLength++;
        }

        // Change the terminal color state exactly once per block
        if (Console.ForegroundColor != currentColor)
        {
            Console.ForegroundColor = currentColor;
        }

        // Write the whole segment to standard output stream
        Console.Out.Write(_charBuffer, currentIndex, runLength);
        currentIndex += runLength;
    }
}
```

#### Why this is highly efficient:
1. **Cursor Stability**: It calls `SetCursorPosition` exactly once per frame instead of thousands of times.
2. **Reduced Color Calls**: Modifying `Console.ForegroundColor` is a costly operation. By grouping characters, the color is updated only when crossing a color boundary.
3. **Buffered Stdout Writing**: `Console.Out.Write(char[] buffer, int index, int count)` writes directly to the standard output buffer in memory. The runtime transfers whole text segments to the operating system's terminal buffer in bulk, bypassing character-by-character synchronization locks and yielding playable frame rates.