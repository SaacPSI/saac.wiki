# Unreal Integration

## Summary

The Unreal integration provides Unreal Engine C++ classes to communicate with a [\psi](https://github.com/microsoft/psi) pipeline over WebSockets. Messages are serialized as binary frames with a .NET tick timestamp (`int64`, 8 bytes, little-endian), matching the format expected by `WebSocketSource` and `WebSocketWriter` on the \psi side.

Source files are located in the [`Unreal`](https://github.com/SaacPSI/saac/tree/master/Components/Unreal) folder.

---

## Setup

### Prerequisites

- Unreal Engine project with the **WebSockets** plugin enabled.
- A running \psi pipeline exposing WebSocket endpoints (see [WebSocketSource](https://github.com/SaacPSI/saac/tree/master/Components/InteropExtension/src/WebSocketSource.cs) / [WebSocketWriter](https://github.com/SaacPSI/saac/tree/master/Components/InteropExtension/src/WebSocketWriter.cs)).

### Adding the WebSocket module

In your project's `.Build.cs` file, add the WebSockets module to your public dependencies:

```csharp
PublicDependencyModuleNames.AddRange(new string[] { "WebSockets" });
```

### Configuring the World Settings

`APsiWebsocketsManager` must be set as the **World Settings** class for the level that will use WebSocket communication:

1. Open **Project Settings → Maps & Modes → World Settings Class** and select `PsiWebsocketsManager`.
2. Open the level, select the **World Settings** actor, and set the **WebSocket URL** property (default: `ws://localhost:8080/`).

---

## Classes

### `APsiWebsocketsManager`

`AWorldSettings` subclass that acts as the central WebSocket manager for a level. It handles the lifecycle of all WebSocket connections used by components in that level.

**Key property:**

| Property | Type | Default | Description |
|---|---|---|---|
| `WebSocketUrl` | `FString` | `ws://localhost:8080/` | Base URL of the \psi WebSocket server. The topic name is appended as a path segment (e.g. `ws://localhost:8080/HotTopic`). |

**Key methods:**

| Method | Description |
|---|---|
| `CreateWebSocket(Topic)` | Returns an existing or new `IWebSocket` for the given topic. |
| `ShutdownWebSockets()` | Closes all open connections and frees resources. |

The constructor automatically loads the `WebSockets` module if it is not already loaded, and sets the binary sub-protocol (`bin`) and default upgrade headers.

---

### `UPsiWebsocketComponent`

Abstract `UActorComponent` base class. Handles connection to `APsiWebsocketsManager`, binds all WebSocket event delegates, and provides shared timestamp helpers.

On `BeginPlay`, the component retrieves the `APsiWebsocketsManager` from the World Settings, calls `CreateWebSocket(Topic)`, and connects immediately.

**Key property:**

| Property | Type | Default | Description |
|---|---|---|---|
| `Topic` | `FString` | `"Topic"` | WebSocket topic / path segment. Must match the stream name on the \psi side. |

**Overridable event callbacks:**

| Callback | Description |
|---|---|
| `OnConnected()` | Fired when the connection is established. |
| `OnConnectionError(error)` | Fired on connection failure. |
| `OnClosed(StatusCode, Reason, bWasClean)` | Fired when the connection is closed. |
| `OnRawMessage(Data, Size, BytesRemaining)` | Fired for every raw incoming frame. |
| `OnTextMessage(Data)` | Fired for text frames. |
| `OnBinaryMessage(Data, Size, bIsLastFragment)` | Fired for binary frames. Override this in derived classes to decode payloads. |

**Timestamp helpers:**

| Helper | Description |
|---|---|
| `WriteTick(Buffer)` | Appends the current UTC time as .NET ticks (`int64`, 8 bytes, little-endian) to `Buffer`. |
| `ReadTick(Bytes, Size, Offset)` | Reads 8 bytes from `Bytes` at `Offset`, advances `Offset`, and returns a Unix timestamp in seconds (`double`). Returns `0.0` on underflow. |

The .NET tick epoch conversion used is:

```
UnixSeconds = (Ticks - 621355968000000000) / 10000000
```

---

## Example Classes

### `UPsiStringComponent`

Concrete component for sending and receiving **UTF-8 string** messages. Inherits from `UPsiWebsocketComponent`.

**Delegate:**

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FStringTimestampDelegate, const FString&, Message, double, OriginatingTime);

UPROPERTY(BlueprintAssignable, Category = "Delegate")
FStringTimestampDelegate StringMessageDelegate;
```

Fired on every received binary frame after decoding the timestamp and string payload.

**Wire format:**

```
[int64 .NET ticks (8 bytes LE)] [UTF-8 string bytes]
```

Matches `PsiFormatString` on the \psi side.

**Key method:**

```cpp
void SendBinaryMessage(const FString& Message);
```

---

### `UPsiVector3Component`

Concrete component for sending and receiving **`FVector`** (3 × `float`) messages. Inherits from `UPsiWebsocketComponent`.

**Delegate:**

```cpp
DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FVectorTimestampDelegate, const FVector&, Message, double, OriginatingTime);

UPROPERTY(BlueprintAssignable, Category = "Delegate")
FVectorTimestampDelegate VectorMessageDelegate;
```

Fired on every received binary frame after decoding the timestamp and vector payload.

**Wire format:**

```
[int64 .NET ticks (8 bytes LE)] [float X (4 bytes LE)] [float Y (4 bytes LE)] [float Z (4 bytes LE)]
```

Matches `PsiFormatVector3` on the \psi side.

**Key method:**

```cpp
void SendBinaryMessage(const FVector& Message);
```

---

## Class Hierarchy

```
AWorldSettings
└── APsiWebsocketsManager

UActorComponent
└── UPsiWebsocketComponent  (Abstract)
    ├── UPsiStringComponent
    └── UPsiVector3Component
```

---

## Examples

### Sending and receiving a string

Place a `UPsiStringComponent` on any actor. Set `Topic` to match the \psi stream name (e.g. `"HotTopic"`). Bind to the delegate to react to incoming messages:

```cpp
// BeginPlay of your Actor
UPsiStringComponent* StringComp = CreateDefaultSubobject<UPsiStringComponent>(TEXT("StringComp"));
StringComp->Topic = TEXT("HotTopic");
StringComp->StringMessageDelegate.AddDynamic(this, &AMyActor::OnStringReceived);

// Callback
void AMyActor::OnStringReceived(const FString& Message, double OriginatingTime)
{
    UE_LOG(LogTemp, Log, TEXT("Received '%s' at t=%.6f"), *Message, OriginatingTime);
}

// Sending
StringComp->SendBinaryMessage(TEXT("Hello PSI"));
```

---

### Sending and receiving a Vector3

Place a `UPsiVector3Component` on any actor. Set `Topic` to match the \psi stream name (e.g. `"HeadPosition"`). Bind to the delegate:

```cpp
UPsiVector3Component* VecComp = CreateDefaultSubobject<UPsiVector3Component>(TEXT("VecComp"));
VecComp->Topic = TEXT("HeadPosition");
VecComp->VectorMessageDelegate.AddDynamic(this, &AMyActor::OnVectorReceived);

// Callback
void AMyActor::OnVectorReceived(const FVector& Value, double OriginatingTime)
{
    UE_LOG(LogTemp, Log, TEXT("Received (%.2f, %.2f, %.2f) at t=%.6f"),
        Value.X, Value.Y, Value.Z, OriginatingTime);
}

// Sending
VecComp->SendBinaryMessage(GetActorLocation());
```

---

### Implementing a custom component

Derive from `UPsiWebsocketComponent` and override `OnBinaryMessage` to decode your own payload:

```cpp
UCLASS(ClassGroup=(Custom), meta=(BlueprintSpawnableComponent))
class SAAC_API UPsiMyCustomComponent : public UPsiWebsocketComponent
{
    GENERATED_BODY()

protected:
    void OnBinaryMessage(const void* Data, SIZE_T Size, bool bIsLastFragment) override
    {
        const uint8* Bytes = static_cast<const uint8*>(Data);
        SIZE_T Offset = 0;
        double OriginatingTime = ReadTick(Bytes, Size, Offset);
        // Read your custom payload starting at Offset ...
    }
};
```

---

## Current Issues & Future Work

See the [Unreal README](Unreal/README.md) for an up-to-date list of known issues and planned features (additional message types, Blueprint-friendly send functions, editor utilities, etc.).
