[English](API-Reference) | [Русский](API-Reference-RU)

# Справочник API и примеры кода

Этот раздел содержит готовые шаблоны кода и описание программных интерфейсов для создания пользовательских сцен, импорта полигональных моделей, работы с текстовым интерфейсом и запуска игрового цикла Neo 3D.

---

## 1. Создание пользовательской сцены

Для создания новой игровой или демонстрационной сцены унаследуйте класс от абстрактного класса `Scene`. Вам потребуется переопределить жизненные циклы `Start()` и `Update()`.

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

    // Этап настройки: Вызывается один раз при инициализации сцены
    public override void Start()
    {
        // 1. Инициализация и привязка главной камеры
        _camera = new Camera(new Vector3(-5, 0, 0), Vector3.Zero);
        SetMainCamera(_camera);

        // 2. Создание и регистрация геометрического примитива
        _sphere = new Sphere(Vector3.Zero, Vector3.Zero, r: 1.2f);
        _sphere.Color = ConsoleColor.Red;
        AddDisplaysObject(_sphere);

        // 3. Создание динамического освещения
        _light = new Light(new Vector3(-3, 2, -2), lightPower: 120f);
        AddLight(_light);
    }

    // Этап обновления: Вызывается на каждой итерации игрового цикла
    public override void Update()
    {
        float dt = GameTime.GetDeltaTime();
        float speed = 3.0f;

        // Чтение состояния клавиш для перемещения камеры
        if (Input.IsGetKey(ConsoleKey.W))
            _camera.Position.X += speed * dt;
        if (Input.IsGetKey(ConsoleKey.S))
            _camera.Position.X -= speed * dt;
    }
}
```

---

## 2. Загрузка и трансформация 3D-моделей (.obj)

Движок поддерживает загрузку полигональных мешей из текстовых файлов формата `.obj` в экземпляры класса `Object3d`.

* **Критически важный паттерн**: Поскольку координаты вершин изначально хранятся в локальной системе координат объекта, необходимо вызывать метод `UpdateGeometry()` при каждом изменении свойств `Position`, `LocalRotate` или `GlobalRotate`. Без вызова этого метода объект будет рендериться в старом положении.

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
        // Путь к файлу .obj
        string filePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "monkey.obj");

        try
        {
            // Парсинг файла и создание экземпляра Object3d
            _mesh = ObjLoader.Load(filePath);
            _mesh.Position = new Vector3(3, 0, 0);
            _mesh.Color = ConsoleColor.Yellow;

            // Расчет мировых координат вершин на основе локальных
            _mesh.UpdateGeometry();

            // Регистрация объекта на сцене для последующего рендеринга
            AddDisplaysObject(_mesh);
        }
        catch (FileNotFoundException ex)
        {
            Console.WriteLine($"Ресурс отсутствует: {ex.Message}");
        }
    }

    public override void Update()
    {
        if (_mesh != null)
        {
            // Плавное вращение объекта вокруг оси Y
            _mesh.LocalRotate.Y += 1.0f * GameTime.GetDeltaTime();

            // Пересчет координат вершин в мировом пространстве
            _mesh.UpdateGeometry();
        }
    }
}
```

---

## 3. Работа с пользовательским интерфейсом (UI)

Текстовый интерфейс выводится поверх трехмерной сцены с помощью системы `UI`. Отрисовка элементов UI должна производиться внутри игрового цикла `Update()`.

* **Паттерн**: Вызывайте метод `UI.Clear()` в начале каждого метода `Update()`. Это предотвратит накопление старых текстовых элементов на экране.

```csharp
public override void Update()
{
    // Очистка текстовых объектов прошлого кадра
    UI.Clear();

    // Отрисовка динамических параметров
    UI.AddText("--- СТАТИСТИКА ---", new Vector2Int(2, 2), ConsoleColor.DarkGray);
    UI.AddText($"Текущий FPS: {Math.Round(GameTime.GetFps(), 1)}", new Vector2Int(2, 3), ConsoleColor.Green);
}
```

---

## 4. Инициализация игрового цикла

Для запуска созданных сцен настройте точку входа приложения (`Program.cs`), связав сцену, буфер экрана и игровой цикл:

```csharp
using _3dEngine;
using _3dEngine.Implementation;

class Program
{
    static void Main()
    {
        // Инициализация потокобезопасного диспетчера отображения
        var displayManager = new DisplayManagerAsync();

        // Инициализация параллельного асинхронного буфера экрана
        var screenBuffer = new ConsoleScreenAsync();

        // Создание сцены, связывание и запуск главного цикла
        var demoScene = new CustomDemoScene(displayManager);
        var gameFrame = new Frame(demoScene, screenBuffer);

        gameFrame.MainLoop();
    }
}
```