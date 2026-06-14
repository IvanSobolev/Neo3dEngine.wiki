[English](API-Reference) | [Русский](API-Reference-RU)

# API Reference & Scripting Examples

This section provides code templates and programmatic patterns for creating custom scenes, manipulating 3D models, drawing UI elements, and initializing the Neo 3D engine.

---

## 1. Creating a Custom Scene

To create a new scene, inherit from the abstract `Scene` class. You must implement the lifecycle methods `Start()` and `Update()`.

```csharp
using _3dEngine;
using _3dEngine.AbstractClass;
using _3dEngine.Implementation;
using _3dEngine.Inputs;
using _3dEngine.Interfaces;
using _3dEngine.Shape;
using _3dEngine.StaticClass;

public class CustomDemoScene : Scene
{
    private Camera _camera;
    private Sphere _sphere;
    private Light _light;

    public CustomDemoScene(IDisplaysManagerAsync manager) : base(manager) { }

    // Setup stage: Executed once when the scene loads
    public override void Start()
    {
        // 1. Initialize and bind the main camera
        _camera = new Camera(new Vector3(-5, 0, 0), Vector3.Zero);
        SetMainCamera(_camera);

        // 2. Instantiate and add a geometric primitive
        _sphere = new Sphere(Vector3.Zero, Vector3.Zero, r: 1.2f);
        _sphere.Color = ConsoleColor.Red;
        AddDisplaysObject(_sphere);

        // 3. Set up dynamic lighting
        _light = new Light(new Vector3(-3, 2, -2), lightPower: 120f);
        AddLight(_light);
    }

    // Frame update stage: Executed once every game tick
    public override void Update()
    {
        float dt = GameTime.GetDeltaTime();
        float speed = 3.0f;

        // Query input to modify camera position
        if (Input.IsGetKey(ConsoleKey.W))
            _camera.Position.X += speed * dt;
        if (Input.IsGetKey(ConsoleKey.S))
            _camera.Position.X -= speed * dt;
    }
}
```

---

## 2. Loading and Transforming 3D Models (.obj)

The engine parses wavefront `.obj` files into `Object3d` instances. 

* **Critical Pattern**: Because vertex coordinates are stored in local coordinates, you must call `UpdateGeometry()` whenever an object's `Position`, `LocalRotate`, or `GlobalRotate` property is modified. Failing to call this method will result in the model rendering in its stale position.

```csharp
using _3dEngine;
using _3dEngine.AbstractClass;
using _3dEngine.Shape;
using _3dEngine.StaticClass;

public class ModelLoadingScene : Scene
{
    private Object3d _mesh;

    public ModelLoadingScene(IDisplaysManagerAsync manager) : base(manager) { }

    public override void Start()
    {
        // Path to the .obj asset
        string filePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "monkey.obj");

        try
        {
            // Parse wavefront file and construct Object3d
            _mesh = ObjLoader.Load(filePath);
            _mesh.Position = new Vector3(3, 0, 0);
            _mesh.Color = ConsoleColor.Yellow;

            // Compute global vertex coordinates from local coordinates
            _mesh.UpdateGeometry();

            // Register mesh to the scene rendering list
            AddDisplaysObject(_mesh);
        }
        catch (FileNotFoundException ex)
        {
            Console.WriteLine($"Resource missing: {ex.Message}");
        }
    }

    public override void Update()
    {
        if (_mesh != null)
        {
            // Rotate the mesh around the Y-axis over time
            _mesh.LocalRotate.Y += 1.0f * GameTime.GetDeltaTime();

            // Re-calculate the world vertices coordinates
            _mesh.UpdateGeometry();
        }
    }
}
```

---

## 3. UI and Text Overlays

Text elements are managed via the `UI` system. The interface must be updated inside the `Update()` loop.

* **Pattern**: Call `UI.Clear()` at the beginning of `Update()` to wipe previous elements. If omitted, the screen will accumulate text buffers over time.

```csharp
public override void Update()
{
    // Clear previously written interface objects
    UI.Clear();

    // Re-draw dynamic data
    UI.AddText("--- STATS ---", new Vector2Int(2, 2), ConsoleColor.DarkGray);
    UI.AddText($"Current FPS: {Math.Round(GameTime.GetFps(), 1)}", new Vector2Int(2, 3), ConsoleColor.Green);
}
```

---

## 4. Engine Loop Initialization

To run your compiled scenes, specify the scene and screen provider in your application's entry point (`Program.cs`):

```csharp
using _3dEngine;
using _3dEngine.Implementation;

class Program
{
    static void Main()
    {
        // Initialize the stateless, thread-safe displays manager
        var displayManager = new DisplayManagerAsync();

        // Initialize the optimized parallel console screen buffer
        var screenBuffer = new ConsoleScreenAsync();

        // Bind the scene and launch the blocking main loop
        var demoScene = new CustomDemoScene(displayManager);
        var gameFrame = new Frame(demoScene, screenBuffer);

        gameFrame.MainLoop();
    }
}
```