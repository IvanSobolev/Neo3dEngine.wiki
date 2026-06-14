[English](Quick-Start) | [Русский](Quick-Start-RU)

# Quick Start & Setup

This guide describes the system requirements, installation process, execution steps, scene configuration, and controls for the Neo 3D engine.

## Prerequisites

To build and run Neo 3D, you need:
* **.NET 8.0 SDK** or newer installed on your system.
* A terminal emulator that supports basic ANSI/VT100 escape sequences.

## Installation & Running

Follow these steps to clone, compile, and launch the sample game:

1. Clone the repository:
   ```bash
   git clone https://github.com/IvanSobolev/Neo3dEngine.git
   cd Neo3dEngine
   ```

2. Navigate to the sample game directory and run the project in **Release** configuration (running in Debug configuration significantly reduces CPU raytracing performance):
   ```bash
   cd SampleGame
   dotnet run --configuration Release
   ```

<img width="1125" alt="image" src="https://github.com/user-attachments/assets/2521f2ce-0021-47dc-8652-0a87cc5c432f" />

---

### Switching Between Scenes (Offline vs. Online)

By default, the `SampleGame` entry point initiates the multiplayer network scene (`PriviewNetworkScene`), prompting for client-server configuration at startup. 

To run the offline demo scene (`PreviewScene`), which showcases 3D model loading, custom geometry, and dynamic shadow rendering:

1. Open `SampleGame/Program.cs` in your code editor.
2. Locate the final lines in the `Main` method.
3. Comment out the network scene initialization and uncomment the offline preview scene line:

```csharp
// Comment out the network scene initialization:
// new Frame(new PriviewNetworkScene(new DisplayManagerAsync(), isServer, ip, port), new ConsoleScreenAsync()).MainLoop();

// Uncomment the offline preview scene line:
new Frame(new PreviewScene(new DisplayManagerAsync()), new ConsoleScreenAsync()).MainLoop();
```

4. Save the file and re-run the run command:
   ```bash
   dotnet run --configuration Release
   ```

---

## OS-Specific Requirements

### Linux & Wayland
By default, Wayland sessions restrict direct global keyboard polling for security reasons. Because of this, the high-performance `LibX11InputProvider` cannot interface with X11 directly if Wayland is active. 

If you run the engine under Wayland, you will see a warning message, and the engine will fall back to the standard .NET console input provider, which limits simultaneous key presses and modifier tracking.

**Workaround (XWayland Compatibility Mode):**
To run the engine on Linux with responsive X11 controls, force-launch an independent terminal emulator (like `xterm`) in XWayland compatibility mode:

1. Install `xterm`:
   ```bash
   # Debian / Ubuntu
   sudo apt install xterm
   ```
2. Launch `xterm` with the Wayland display variable cleared:
   ```bash
   WAYLAND_DISPLAY= xterm
   ```
3. Inside the newly opened `xterm` window, navigate to your project directory and run the compilation command.

---

## Controls Reference

When running the sample scene, use the following keyboard mappings to control the camera, light source, and engine settings:

### Movement & Camera Controls
| Key | Action |
| --- | --- |
| `W` | Move camera forward |
| `S` | Move camera backward |
| `A` | Move camera left |
| `D` | Move camera right |
| `Spacebar` | Move camera upward |
| `Left Shift` | Move camera downward |
| `Arrow Up` / `Arrow Down` | Pitch camera (tilt up / down) |
| `Arrow Left` / `Arrow Right` | Yaw camera (rotate left / right) |
| `Escape` | Terminate the application and close the engine loop |

### Lighting & Environment
| Key | Action |
| --- | --- |
| `+` (OemPlus) | Increase global light power |
| `-` (OemMinus) | Decrease global light power |
| `Hold Left Ctrl` | Redirects WASD, Space, and Shift keys to move the **light source** instead of the camera (supported in the offline `PreviewScene` only) |

### Multiplayer & Networking
| Key | Action |
| --- | --- |
| `T` | Open Chat Input (suspends direct game polling, enabling standard text input) |
| `Enter` | Send chat message and return to game control |
| `Escape` (when chatting) | Cancel chat input and return to game control |

<img width="1280" height="720" alt="Episode 01_3" src="https://github.com/user-attachments/assets/8973b113-445c-4ac1-a5df-76798750ddda" />