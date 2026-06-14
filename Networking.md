[English](Networking) | [Русский](Networking-RU)

# Network Module

This section describes the architecture of the Neo 3D Network module, detailing the custom binary framing protocol, thread synchronization, and packet routing system.

---

## Binary Protocol & Framing

Neo 3D uses a lightweight binary protocol over TCP. To minimize packet size and avoid JSON/Reflection-based serialization overhead, every network transaction relies on manual stream serialization and a strict **12-byte header**.

<img width="1036" alt="Binary Protocol" src="https://github.com/user-attachments/assets/53d82026-f956-4b5e-8219-d38c1f0f2944" />

### Framing Layout Breakdown
1. **Packet Type ID (4 bytes)**: A unique integer identifier generated dynamically via a stable hash of the packet's class name.
2. **Sender ID (4 bytes)**: A unique identifier assigned to the sending client.
3. **Payload Length (4 bytes)**: Specifies the size of the serialized packet data in bytes.
4. **Payload (Variable size)**: The raw serialized byte data processed by `INetworkPacket.Serialize()`.

---

## Connection Management (`NetworkManager`)

The `NetworkManager` coordinates TCP connections. It can function either as a Server or a Client.

### Handling Fragmentation (Reassembly)
Since TCP is stream-oriented, packets can arrive fragmented into multiple TCP window frames. To guarantee complete packet reassembly, `ReceiveLoopAsync` continuously reads from the network stream in a loop until the expected `Payload Length` is fully retrieved:

```csharp
byte[] data = new byte[length];
int totalRead = 0;
while (totalRead < length)
{
    totalRead += await _stream.ReadAsync(data, totalRead, length - totalRead);
}
```

### Current Architectural Limitation
In `NetworkManager.AcceptClientsAsync()`, the class instance fields `_client` and `_stream` are overwritten when a new client connects:
```csharp
private async Task AcceptClientsAsync()
{
    while (true)
    {
        var client = await _server.AcceptTcpClientAsync();
        _client = client;   // Overwrites previous client connection
        _stream = _client.GetStream(); 
        Task.Run(ReceiveLoopAsync);
    }
}
```
* **Implication**: Currently, the network module behaves as a **1-on-1 multiplayer server**. While the asynchronous receive loop continues to process incoming data from older clients, outgoing packets via `SendPacket` will only be transmitted to the latest connected client.

---

## Serialization & Automatic Packet Routing

Packet registration and routing are managed by the static `PacketManager` class.

### Stable Hash Generation
Rather than maintaining manual enumerations of Packet IDs across the client and server projects, `PacketManager` calculates a stable polynomial rolling hash from the packet's class name at startup:

```csharp
private static int GetStableHash(string str)
{
    unchecked
    {
        int hash = 23;
        foreach (char c in str)
            hash = hash * 31 + c;
        return hash;
    }
}
```
This guarantees that both the client and server generate identical, non-conflicting IDs for the same packet definitions.

### Registering and Serializing Packets
Packets must implement `INetworkPacket`:
```csharp
public interface INetworkPacket
{
    void Serialize(BinaryWriter writer);
    void Deserialize(BinaryReader reader);
}
```

Scenes register packets and subscribe to incoming notifications:
```csharp
// Initialization
PacketManager.RegisterPacket<TransformPacket>();

// Subscription
PacketManager.Subscribe<TransformPacket>((packet, senderId) => {
    // Process incoming packet...
});
```

---

## Thread Synchronization (Main Loop Queueing)

To maximize connection throughput and keep the rendering loop responsive, all network I/O runs asynchronously on background thread pool threads (`ReceiveLoopAsync`). 

### Thread-Safe Queueing
Because scene updates and rendering are not thread-safe, background threads cannot modify game state directly. Instead, parsed packets are enqueued in a thread-safe `ConcurrentQueue`:

```csharp
private readonly ConcurrentQueue<(INetworkPacket packet, int senderId)> _packetQueue = new();
```

### Main Thread Synchronization
During `Scene.Update()`, the main thread calls `NetworkManager.ProcessEvents()`. This method flushes the queue sequentially, invoking handlers safely on the main thread:

```csharp
public void ProcessEvents()
{
    while (_packetQueue.TryDequeue(out var item))
    {
        PacketManager.InvokeHandler(item.packet, item.senderId);
    }
}
```
This architecture cleanly separates background networking operations from rendering state modifications, preventing thread collisions.