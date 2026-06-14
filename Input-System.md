[English](Input-System) | [Русский](Input-System-RU)

# Input System

This section describes the architecture of the Neo 3D Input system, detailing how it bypasses standard .NET console reading limitations, handles platform-specific native polling, and resolves focus management.

---

## Architectural Challenges of Console Input

Standard .NET input methods (`Console.ReadKey`) are designed for synchronous, text-based CLI applications. They present several critical limitations for real-time interactive games:
1. **Thread Blocking**: `Console.ReadKey` blocks the calling thread until a key is pressed.
2. **No "Key Release" Events**: Standard console buffers only register key presses, making it impossible to detect when a player releases a key.
3. **No Multi-key Support**: Standard terminal buffers cannot track multiple keys being pressed simultaneously (e.g., diagonal movement via `W` and `D` together).
4. **Limited Modifier Detection**: Tracking modifier keys (`Shift`, `Ctrl`, `Alt`) independently is highly restricted.

Neo 3D solves these issues by executing direct, platform-specific asynchronous hardware polling via OS APIs.

---

## Provider Selection Logic

At startup, the static `Input` class evaluates the running platform and environment variables to instantiate the most efficient `IInputProvider` available.

<img width="1136" alt="Starup input" src="https://github.com/user-attachments/assets/8e20a376-40d3-4322-8c2b-f069f2f206bf" />

If the engine falls back to `DotNetInputProvider` (e.g., under Wayland or on incompatible platforms), a warning is displayed and startup is paused for 2 seconds to alert the developer.

---

## Native Windows Polling (`User32InputProvider`)

The Windows provider bypasses the standard console buffer by querying the virtual key state directly from the operating system using `user32.dll` and `kernel32.dll`.

### Direct Key State Polling
It imports the native Win32 function `GetAsyncKeyState`:
```csharp
[DllImport("user32.dll")]
private static extern short GetAsyncKeyState(int vKey);
```
Checking the high-order bit (`0x8000`) of the returned short evaluates whether the key is currently held down:
```csharp
public bool IsGetKey(ConsoleKey key)
{
    if(!_isFocused) return false;
    return (GetAsyncKeyState((int)key) & 0x8000) != 0;
}
```

### Focus Verification
To prevent the engine from intercepting keystrokes globally (e.g., when the player is Alt-Tabbed to another application), the provider compares the system's foreground window with the actual console window:
```csharp
private bool IsAppFocused()
{
    IntPtr foreground = GetForegroundWindow();
    IntPtr console = GetActualConsoleWindow(); // Resolves nested terminal hosts

    if (foreground == IntPtr.Zero || console == IntPtr.Zero) return false;
    return foreground == console;
}
```

---

## Native Linux Polling (`LibX11InputProvider`)

On Linux (outside of Wayland), the engine directly queries the X Server using `libX11.so.6`.

### Keymap Querying
The provider polls the complete state of the physical keyboard layout at once:
```csharp
[DllImport("libX11.so.6")]
private static extern int XQueryKeymap(IntPtr display, [Out] byte[] keys_return);
```
During each `Update()` loop, the system fills a 32-byte array (`_keyState`), where each bit represents a physical keycode. Checking if a key is held down involves calculating its byte offset and bit position:
```csharp
return (_keyState[keyCode / 8] & (1 << (keyCode % 8))) != 0;
```

### Startup Key Sym-to-Keycode Translation
Because different keyboards map physical keycodes differently, the provider maps .NET `ConsoleKey` structures to standard X11 Virtual Key Syms (`keysymdef.h`) during initialization, compiling a localized keycode cache using `XKeysymToKeycode`:
```csharp
byte physicalKeycode = XKeysymToKeycode(_display, keysym);
_keyCodeCache[consoleKeyIndex] = physicalKeycode != 0 ? physicalKeycode : -1;
```

### Focus and Window Tree Traversal
X11 terminals often run nested inside complex desktop window hierarchies. To verify focus, `LibX11InputProvider` queries the focused window ID and traverses up the window parent-child tree to verify if the root matches the engine's `WINDOWID` or matches `Frame.Title`:
```csharp
if (XQueryTree(_display, curr, out _, out IntPtr parent, out IntPtr children, out _) != 0)
{
    if (children != IntPtr.Zero) XFree(children);
    curr = parent; // Ascend parent hierarchy
}
```

---

## Agnostic Fallback (`DotNetInputProvider`)

When running inside environments that restrict native API calls (such as secure Linux Wayland terminals), the engine falls back to `DotNetInputProvider`.

### Time-Decay Simulation of Key Release
Since the .NET console stream does not emit key-release events, the provider stores key press events inside a `ConcurrentDictionary` along with their timestamp.

During every frame, the provider drains the console buffer via `Console.ReadKey(true)`. It then evaluates and removes any keys that haven't received a repeat event within a **90-millisecond window**:

```csharp
private readonly TimeSpan _keyReleaseTimeout = TimeSpan.FromMilliseconds(90);

public void Update()
{
    while (Console.KeyAvailable)
    {
        var keyInfo = Console.ReadKey(intercept: true);
        _pressedKeys[keyInfo.Key] = DateTime.UtcNow;
        _modifiers = keyInfo.Modifiers;
    }

    var now = DateTime.UtcNow;
    foreach (var kvp in _pressedKeys)
    {
        if ((now - kvp.Value) > _keyReleaseTimeout)
        {
            _pressedKeys.TryRemove(kvp.Key, out _);
        }
    }
}
```
This time-decay strategy approximates continuous input states, allowing the engine to run without crashing under restricted platforms, albeit with limited support for simultaneous keystrokes.

---

## Input Interlocking for Text Chat

To support in-game textual chat features (`PriviewNetworkScene`), the static `Input` class features a polling interlock:

```csharp
public static bool IsPollingEnabled { get; set; } = true;
```

* **Game State (Polling Enabled)**: The system polls hardware key states. Games process quick, non-blocking navigation keys (e.g., WASD).
* **Chat State (Polling Disabled)**: When the player presses `T`, `IsPollingEnabled` is set to `false`. The engine pauses hardware queries, allowing the chat handler to securely read normal blocking keyboard inputs through native console character streams without camera movement conflicts.****