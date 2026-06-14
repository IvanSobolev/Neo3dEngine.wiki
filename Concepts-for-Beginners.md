[English](Concepts-for-Beginners) | [Русский](Concepts-for-Beginners-RU)

# Core Concepts for Beginners

If you are new to 3D graphics, system programming, or game development, this page explains how the Neo 3D engine operates behind the scenes using real-world analogies.

---

## 1. Raytracing: Rendering the 3D World

How does the engine convert mathematically defined spheres, triangles, and 3D meshes into a flat image made of characters on your screen? It uses a technique called **Raytracing**.

* **The Analogy**: Imagine you are standing in a pitch-black room with a laser pointer. In front of you is a glass window divided into a grid of small squares (pixels). You shine the laser pointer through each square, one by one.
* **The Math**:
  * If the laser beam hits an object in the dark room, you measure the distance to it. 
  * To check if that point is lit, you shine another "shadow" laser beam from the hit point directly toward the light bulb. If another object blocks this second beam, the point is in shadow; if not, it is illuminated.
  * Depending on the distance and illumination, you write a specific symbol on the glass (e.g., `@` for very bright areas, `.` for dark areas, and a blank space for empty air).

Once you have pointed the laser through every single grid square, you get a complete picture. This process is repeated 30+ times per second to create a moving 3D scene.

---

## 2. Double-Buffering: Smooth Rendering Without Flickering

Updating a computer terminal screen character-by-character while calculations are running makes the display flicker or show half-finished frames. To solve this, the engine uses **Double-Buffering**.

* **The Analogy**: Imagine a painter who wants to showcase their work.
  * **Naive Method**: The painter draws directly on the gallery wall in front of the audience. The audience sees the guidelines, half-painted faces, and erased mistakes. The image is constantly shifting and looks messy.
  * **Double-Buffered Method**: The painter works in a private, closed studio behind a curtain (this is the `ColorBuffer` and `BrightnessBuffer` in RAM). Once the painting is finished, the painter pulls back the curtain and displays the complete artwork instantly (this is the `Present()` step). While the audience looks at the finished piece, the painter is already working on a new canvas in the back.

---

## 3. Input Polling: Listening to the Keyboard

When making real-time games, the engine needs to support holding down multiple keys at once (like pressing `W` and `D` to run diagonally) and immediately react when a key is released. Standard console input programs cannot do this, so Neo 3D uses **Direct OS Input Polling**.

* **The Analogy**:
  * **Standard Method (DotNet Input)**: This is like having a physical mailbox. You walk to the mailbox once in a while. If a letter is inside, you read it. But you do not know when the letter was dropped off, and you cannot tell if the sender is still holding down their pen. If you press multiple keys, they pile up in a queue, causing delays.
  * **Polling Method (WinAPI/X11)**: This is like having a direct telephone connection to the keyboard keys. Every frame, the engine calls the operating system and asks: *"Is the 'W' key pressed right now? Yes or no?"*, *"Is 'Shift' held down right now? Yes or no?"*. Because the engine gets immediate, real-time answers directly from the hardware, controls are highly responsive and support simultaneous keystrokes.

---

## 4. Network Module: Sending Game Data

When you play the multiplayer lobby (`PriviewNetworkScene`), the engine must continuously transmit player positions and chat messages over the network. It does this by packaging data into **Binary Frames**.

* **The Analogy**: Imagine you want to send packages to a friend through a mail courier.
  * Instead of sending a messy box with loose contents, you write a strict, standardized letter on the outside of the envelope (the **Header**).
  * The header always has a fixed length (12 bytes) and tells the post office exactly three things:
    1. What kind of package this is (e.g., "This is a Player Position update").
    2. Who sent it (e.g., "Player ID: 45").
    3. How heavy the contents inside the box are (e.g., "Payload Length: 24 bytes").
  * When your friend receives the envelope, they read the 12-byte header first. This tells them exactly how much data they need to unpack from the envelope to read the message inside safely without losing any fragmented pages.