[English](Home) | [Русский](Home-RU)

# Neo 3D Wiki

Welcome to the Neo 3D documentation. Neo 3D is a minimalist, CPU-bound console 3D engine written in C# without external graphical libraries. 

This Wiki serves as a technical manual describing the engine's architecture, mathematics, platform-specific input polling, and custom networking stack.

## Wiki Navigation & Structure

To understand or extend the engine, refer to the corresponding sections below:

### 1. [Quick Start & Setup](Quick-Start)
System requirements, compilation guides for Windows and Linux (including Wayland compatibility issues), and controls overview.

### 2. [Core Concepts for Beginners](Concepts-for-Beginners)
An accessible, high-level overview of the engine's core principles (Raytracing, Double-Buffering, Input Polling, and Networking) explained using simple real-world analogies. Recommended for beginners before diving into the code.

### 3. [Architecture & Rendering Pipeline](Architecture-and-Rendering)
The relationship between the main engine loop (`Frame`), `Scene` management, and the optimized double-buffered output (`ConsoleScreenAsync`). This section explains how parallelized CPU raytracing renders directly to the system console.

### 4. [Mathematics & Geometry](Math-and-Geometry)
Internal implementations of `Vector3`, `Vector2`, and `Ray` structures. It details:
* The Möller–Trumbore algorithm used for ray-triangle intersections.
* Geometry rotation using Euler angles.
* Bounding sphere checks used to optimize complex mesh intersections.

### 5. [Input System](Input-System)
How Neo 3D bypasses standard .NET blocking console input. Technical details of:
* Direct OS polling using `user32.dll` on Windows.
* Direct X11 polling using `libX11.so.6` on Linux.
* Standard `DotNetInputProvider` fallback mechanism.

### 6. [Network Module](Networking)
The TCP client-server architecture, custom binary serialization, packet routing via stable type-hashes, and the event subscription system.

### 7. [API Reference & Scripting Examples](API-Reference)
Code examples demonstrating how to:
* Create custom scenes and manage cameras/lights.
* Import and render `.obj` models.
* Register and transmit custom network packets.