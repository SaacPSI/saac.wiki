# WebSocket Connection

## Overview

The SAAC framework provides WebSocket connectivity through the `WebSocketsManager` component, which handles both server and client WebSocket connections. This component enables bidirectional communication between applications, allowing real-time data streaming and control messaging.

The `WebSocketsManager` is part of the `Microsoft.Psi.Interop.Transport` namespace and implements the `ISourceComponent` interface, making it fully compatible with the \\psi streaming infrastructure.

## Architecture

### WebSocketsManager Component

The `WebSocketsManager` class provides a unified interface for managing WebSocket connections in both server and client modes:

```csharp
public class WebSocketsManager : ISourceComponent, IDisposable
```

#### Key Features

- **Dual Mode Operation**: Supports both server and client modes
- **Topic-Based Routing**: WebSockets are organized by remote name and topic
- **Secure Connection Support**: Optional SSL/TLS for secure WebSocket connections (wss://)
- **Pipeline Integration**: Creates `WebSocketSource<T>` and `WebSocketWriter<T>` components that integrate with \\psi pipelines
- **Event-Driven Architecture**: Provides event handlers for connection notifications

#### Configuration Parameters

When creating a `WebSocketsManager`, you configure:

- **isServer**: Whether the instance runs as a server (`true`) or client (`false`)
- **prefixAddress**: List of addresses to listen on (server mode only)
- **restrictToSecure**: Forces the use of SSL WebSocket connections (`wss://`)

```csharp
// Server mode example
var manager = new WebSocketsManager(
    isServer: true,
    prefixAddress: new List<string> { "http://localhost:8080/" },
    restrictToSecure: false
);

// Client mode example
var manager = new WebSocketsManager(
    isServer: false,
    prefixAddress: null,
    restrictToSecure: false
);
```

## Server Mode

In server mode, the `WebSocketsManager` sets up an HTTP listener that accepts WebSocket upgrade requests:

### Connection Flow

1. The HTTP listener starts when the component starts
2. Incoming HTTP requests are processed on a dedicated thread
3. WebSocket upgrade requests are accepted if:
   - The request is a valid WebSocket request
   - If `restrictToSecure` is enabled, the connection must be secure
4. Upon acceptance, the WebSocket is registered with the remote name and topic
5. The `OnNewWebSocketConnectedHandler` event is invoked

### URL Structure

WebSocket connections use the following URL pattern:

```
ws://host:port/ws/{topic}?name={remoteName}
```

Or for secure connections:

```
wss://host:port/ws/{topic}?name={remoteName}
```

- **topic**: Identifies the data stream or channel
- **name** (query parameter): Optional identifier for the client. If not provided, the host name is used

### Example

```csharp
var manager = new WebSocketsManager(
    isServer: true,
    prefixAddress: new List<string> { "http://localhost:8080/" },
    restrictToSecure: false
);

// Subscribe to connection events
manager.OnNewWebSocketConnectedHandler += (sender, args) =>
{
    var (remoteName, topic, uri) = args;
    Console.WriteLine($"New connection: {remoteName} on topic {topic}");
};

// Start the server
var pipeline = Pipeline.Create();
manager.Start(notifyCompletionTime => { });
```

## Client Mode

In client mode, the `WebSocketsManager` initiates connections to remote WebSocket servers:

### Connection Process

1. When creating a `WebSocketSource` or `WebSocketWriter`, if the WebSocket doesn't exist, it's created
2. A `ClientWebSocket` instance is created
3. The connection is established to the specified remote host, port, and topic
4. The WebSocket is registered locally

### Example

```csharp
var manager = new WebSocketsManager(
    isServer: false,
    prefixAddress: null,
    restrictToSecure: false
);

var pipeline = Pipeline.Create();

// Create a WebSocket source for receiving data
var source = manager.CreateWebsocketSource<MyDataType>(
    pipeline,
    deserializer,
    remoteName: "server.example.com",
    topic: "data-stream",
    useSourceTime: true,
    port: 8080
);

// Create a WebSocket writer for sending data
var writer = manager.CreateWebsocketWriter<MyDataType>(
    pipeline,
    serializer,
    remoteName: "server.example.com",
    topic: "commands",
    port: 8080
);
```

## WebSocket Components

### WebSocketSource&lt;T&gt;

Receives messages from a WebSocket and posts them to a \\psi stream:

```csharp
public WebSocketSource<T>? CreateWebsocketSource<T>(
    Pipeline pipeline,
    IFormatDeserializer deserializer,
    string remoteName,
    string topic,
    bool useSourceTime = true,
    string name = nameof(WebSocketSource<T>),
    int port = 8080
)
```

### WebSocketWriter&lt;T&gt;

Sends messages from a \\psi stream through a WebSocket:

```csharp
public WebSocketWriter<T>? CreateWebsocketWriter<T>(
    Pipeline pipeline,
    IFormatSerializer serializer,
    string remoteName,
    string topic,
    string name = nameof(WebSocketSource<T>),
    int port = 8080
)
```

## Binary Message Serialization

WebSocket messages in SAAC use a custom binary format that includes timestamps. This format ensures synchronization with the \\psi pipeline's timing infrastructure.

### Message Format

Each message consists of:

1. **Timestamp** (8 bytes): .NET DateTime ticks as Int64 (little-endian)
2. **String Length** (1-5 bytes): 7-bit encoded integer representing the message length
3. **Message Data** (variable): UTF-8 encoded string

### Timestamp Encoding

The timestamp uses .NET's DateTime binary format:

```javascript
function dateToBinary(date) 
{
    const TICKS_PER_MILLISECOND = 10000n;
    const DOTNET_EPOCH_MS = -62135596800000n;

    const msSinceUnixEpoch = BigInt(date);
    const msSinceDotNetEpoch = msSinceUnixEpoch - DOTNET_EPOCH_MS;
    const ticks = msSinceDotNetEpoch * TICKS_PER_MILLISECOND;

    // Set Utc flag (bit 62)
    return (ticks | 1n << 62n);
}
```

**Key Points**:
- .NET DateTime epoch: January 1, 0001 00:00:00 UTC
- Unix epoch: January 1, 1970 00:00:00 UTC
- Offset: -62135596800000 milliseconds
- 1 tick = 100 nanoseconds
- Bit 62 indicates UTC (1) vs Local (0) time

### 7-Bit Encoded Integer

String length uses a compact 7-bit encoding where:
- Each byte encodes 7 bits of the value
- The most significant bit (0x80) indicates if more bytes follow
- Values are written in little-endian order

```javascript
function write7BitEncodedInt(view, offset, value) {
    let i = 0;
    let v = value;

    while (v >= 0x80) {
        view.setUint8(offset + i, (v & 0x7F) | 0x80);
        v >>= 7;
        i++;
    }
    view.setUint8(offset + i, v);
    return i + 1;
}
```

### JavaScript Implementation

Complete example for sending a binary message from a web client:

```javascript
function sendBinaryMessage(message) {
    const encoder = new TextEncoder();
    const data = encoder.encode(message);
    
    // Create buffer with size timestamp (8 bytes) + string size + data
    const buffer = new ArrayBuffer(8 + 5 + data.length);
    const view = new DataView(buffer);
    
    // Timestamp (8 bytes) as int64
    const ticks = dateToBinary(Date.now());
    view.setBigUint64(0, ticks, true); // true = little-endian
    
    // String length (7-bit encoded)
    const lengthBytes = write7BitEncodedInt(view, 8, data.length);

    // String bytes
    new Uint8Array(buffer, 8 + lengthBytes).set(data);

    // Final buffer (slice exact size)
    const finalBuffer = buffer.slice(0, 8 + lengthBytes + data.length);
    
    if (websocket && isConnected) {
        websocket.send(finalBuffer);
    }
}
```

### Usage Example

```javascript
// Connect to WebSocket with query parameters
websocket = new WebSocket(
    'ws://' + window.location.host + 
    '/ws/annotation?name=' + encodeURIComponent(observerId) + 
    '&schema=' + encodeURIComponent(schemaName)
);

// Send a message
websocket.onopen = function(event) {
    sendBinaryMessage('annotation=value');
};

// Receive messages
websocket.onmessage = function(event) {
    if (event.data instanceof ArrayBuffer) {
        // Handle binary message
        const view = new DataView(event.data);
        const ticks = view.getBigUint64(0, true);
        // ... decode length and message
    } else {
        // Handle text message
        console.log('Message received: ' + event.data);
    }
};
```

## C++ / Unreal Engine Client

For C++ applications and Unreal Engine, you can use the built-in WebSocket support to connect to SAAC's WebSocket server.

### Prerequisites

For Unreal Engine projects, enable the WebSockets module in your `.Build.cs` file:

```csharp
PublicDependencyModuleNames.AddRange(new string[] { 
    "Core", 
    "CoreUObject", 
    "Engine", 
    "WebSockets" 
});
```

### Binary Serialization Helper

Create a helper class to handle the binary format:

```cpp
#pragma once

#include "CoreMinimal.h"

class FWebSocketBinaryHelper
{
public:
    // Convert current time to .NET DateTime binary format
    static int64 DateTimeToBinary()
    {
        // .NET DateTime epoch: January 1, 0001 00:00:00 UTC
        // Unix epoch: January 1, 1970 00:00:00 UTC
        // Difference in milliseconds
        const int64 DotNetEpochOffset = -62135596800000LL;
        const int64 TicksPerMillisecond = 10000LL;

        // Get current time in milliseconds since Unix epoch
        int64 UnixTimeMs = FDateTime::UtcNow().ToUnixTimestamp() * 1000;
        UnixTimeMs += FDateTime::UtcNow().GetMillisecond();

        // Convert to .NET ticks
        int64 DotNetTimeMs = UnixTimeMs - DotNetEpochOffset;
        int64 Ticks = DotNetTimeMs * TicksPerMillisecond;

        // Set UTC flag (bit 62)
        return Ticks | (1LL << 62);
    }

    // Write 7-bit encoded integer
    static int32 Write7BitEncodedInt(TArray<uint8>& Buffer, int32 Value)
    {
        int32 BytesWritten = 0;
        uint32 UValue = static_cast<uint32>(Value);

        while (UValue >= 0x80)
        {
            Buffer.Add(static_cast<uint8>((UValue & 0x7F) | 0x80));
            UValue >>= 7;
            BytesWritten++;
        }

        Buffer.Add(static_cast<uint8>(UValue));
        BytesWritten++;

        return BytesWritten;
    }

    // Read 7-bit encoded integer
    static int32 Read7BitEncodedInt(const uint8* Data, int32& OutBytesRead)
    {
        int32 Result = 0;
        int32 Shift = 0;
        OutBytesRead = 0;
        uint8 Byte;

        do
        {
            Byte = Data[OutBytesRead];
            Result |= (Byte & 0x7F) << Shift;
            Shift += 7;
            OutBytesRead++;
        } while ((Byte & 0x80) != 0);

        return Result;
    }

    // Create binary message
    static TArray<uint8> CreateBinaryMessage(const FString& Message)
    {
        TArray<uint8> BinaryData;

        // 1. Write timestamp (8 bytes, little-endian)
        int64 Timestamp = DateTimeToBinary();
        BinaryData.Add(static_cast<uint8>(Timestamp));
        BinaryData.Add(static_cast<uint8>(Timestamp >> 8));
        BinaryData.Add(static_cast<uint8>(Timestamp >> 16));
        BinaryData.Add(static_cast<uint8>(Timestamp >> 24));
        BinaryData.Add(static_cast<uint8>(Timestamp >> 32));
        BinaryData.Add(static_cast<uint8>(Timestamp >> 40));
        BinaryData.Add(static_cast<uint8>(Timestamp >> 48));
        BinaryData.Add(static_cast<uint8>(Timestamp >> 56));

        // 2. Convert string to UTF-8
        FTCHARToUTF8 UTF8String(*Message);
        int32 StringLength = UTF8String.Length();

        // 3. Write string length (7-bit encoded)
        Write7BitEncodedInt(BinaryData, StringLength);

        // 4. Write string data
        for (int32 i = 0; i < StringLength; i++)
        {
            BinaryData.Add(static_cast<uint8>(UTF8String.Get()[i]));
        }

        return BinaryData;
    }

    // Parse binary message
    static bool ParseBinaryMessage(const uint8* Data, int32 DataSize, int64& OutTimestamp, FString& OutMessage)
    {
        if (DataSize < 8)
        {
            return false;
        }

        // 1. Read timestamp (8 bytes, little-endian)
        OutTimestamp = 0;
        for (int32 i = 0; i < 8; i++)
        {
            OutTimestamp |= static_cast<int64>(Data[i]) << (i * 8);
        }

        // 2. Read string length (7-bit encoded)
        int32 BytesRead = 0;
        int32 StringLength = Read7BitEncodedInt(Data + 8, BytesRead);

        if (DataSize < 8 + BytesRead + StringLength)
        {
            return false;
        }

        // 3. Read string data
        FUTF8ToTCHAR TCHARData(reinterpret_cast<const ANSICHAR*>(Data + 8 + BytesRead), StringLength);
        OutMessage = FString(TCHARData.Length(), TCHARData.Get());

        return true;
    }
};
```

### Unreal Engine WebSocket Client

Create an Actor or Component to manage the WebSocket connection:

```cpp
// WebSocketClient.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "IWebSocket.h"
#include "WebSocketClient.generated.h"

UCLASS()
class YOURPROJECT_API AWebSocketClient : public AActor
{
    GENERATED_BODY()

public:
    AWebSocketClient();

    UFUNCTION(BlueprintCallable, Category = "WebSocket")
    void Connect(const FString& ServerURL, const FString& Topic, const FString& ObserverId);

    UFUNCTION(BlueprintCallable, Category = "WebSocket")
    void Disconnect();

    UFUNCTION(BlueprintCallable, Category = "WebSocket")
    void SendMessage(const FString& Message);

    UFUNCTION(BlueprintCallable, Category = "WebSocket")
    bool IsConnected() const;

protected:
    virtual void BeginPlay() override;
    virtual void EndPlay(const EEndPlayReason::Type EndPlayReason) override;

private:
    TSharedPtr<IWebSocket> WebSocket;

    void OnConnected();
    void OnConnectionError(const FString& Error);
    void OnClosed(int32 StatusCode, const FString& Reason, bool bWasClean);
    void OnMessage(const FString& Message);
    void OnRawMessage(const void* Data, SIZE_T Size, SIZE_T BytesRemaining);
};
```

```cpp
// WebSocketClient.cpp
#include "WebSocketClient.h"
#include "WebSocketsModule.h"
#include "WebSocketBinaryHelper.h"

AWebSocketClient::AWebSocketClient()
{
    PrimaryActorTick.bCanEverTick = false;
}

void AWebSocketClient::BeginPlay()
{
    Super::BeginPlay();
}

void AWebSocketClient::EndPlay(const EEndPlayReason::Type EndPlayReason)
{
    Disconnect();
    Super::EndPlay(EndPlayReason);
}

void AWebSocketClient::Connect(const FString& ServerURL, const FString& Topic, const FString& ObserverId)
{
    if (WebSocket.IsValid() && WebSocket->IsConnected())
    {
        UE_LOG(LogTemp, Warning, TEXT("WebSocket already connected"));
        return;
    }

    // Build WebSocket URL with query parameters
    FString URL = FString::Printf(TEXT("%s/ws/%s?name=%s"), 
        *ServerURL, 
        *Topic, 
        *FGenericPlatformHttp::UrlEncode(ObserverId));

    // Create WebSocket
    if (!FModuleManager::Get().IsModuleLoaded("WebSockets"))
    {
        FModuleManager::Get().LoadModule("WebSockets");
    }

    WebSocket = FWebSocketsModule::Get().CreateWebSocket(URL);

    // Bind events
    WebSocket->OnConnected().AddUObject(this, &AWebSocketClient::OnConnected);
    WebSocket->OnConnectionError().AddUObject(this, &AWebSocketClient::OnConnectionError);
    WebSocket->OnClosed().AddUObject(this, &AWebSocketClient::OnClosed);
    WebSocket->OnMessage().AddUObject(this, &AWebSocketClient::OnMessage);
    WebSocket->OnRawMessage().AddUObject(this, &AWebSocketClient::OnRawMessage);

    // Connect
    WebSocket->Connect();

    UE_LOG(LogTemp, Log, TEXT("Connecting to WebSocket: %s"), *URL);
}

void AWebSocketClient::Disconnect()
{
    if (WebSocket.IsValid() && WebSocket->IsConnected())
    {
        WebSocket->Close();
        WebSocket.Reset();
    }
}

void AWebSocketClient::SendMessage(const FString& Message)
{
    if (!WebSocket.IsValid() || !WebSocket->IsConnected())
    {
        UE_LOG(LogTemp, Warning, TEXT("WebSocket not connected"));
        return;
    }

    // Create binary message
    TArray<uint8> BinaryData = FWebSocketBinaryHelper::CreateBinaryMessage(Message);

    // Send binary data
    WebSocket->Send(BinaryData.GetData(), BinaryData.Num(), true);

    UE_LOG(LogTemp, Log, TEXT("Sent message: %s"), *Message);
}

bool AWebSocketClient::IsConnected() const
{
    return WebSocket.IsValid() && WebSocket->IsConnected();
}

void AWebSocketClient::OnConnected()
{
    UE_LOG(LogTemp, Log, TEXT("WebSocket connected"));
}

void AWebSocketClient::OnConnectionError(const FString& Error)
{
    UE_LOG(LogTemp, Error, TEXT("WebSocket connection error: %s"), *Error);
}

void AWebSocketClient::OnClosed(int32 StatusCode, const FString& Reason, bool bWasClean)
{
    UE_LOG(LogTemp, Log, TEXT("WebSocket closed: %d - %s (Clean: %d)"), 
        StatusCode, *Reason, bWasClean);
}

void AWebSocketClient::OnMessage(const FString& Message)
{
    UE_LOG(LogTemp, Log, TEXT("Received text message: %s"), *Message);
}

void AWebSocketClient::OnRawMessage(const void* Data, SIZE_T Size, SIZE_T BytesRemaining)
{
    // Parse binary message
    int64 Timestamp;
    FString Message;

    if (FWebSocketBinaryHelper::ParseBinaryMessage(
        static_cast<const uint8*>(Data), 
        static_cast<int32>(Size), 
        Timestamp, 
        Message))
    {
        UE_LOG(LogTemp, Log, TEXT("Received binary message: %s (Timestamp: %lld)"), 
            *Message, Timestamp);

        // Process the message here
        // For example, parse annotation data
    }
    else
    {
        UE_LOG(LogTemp, Error, TEXT("Failed to parse binary message"));
    }
}
```

### Usage Example in Blueprints

Once you have the C++ classes, you can use them in Blueprints:

```cpp
// Example usage in another Actor or GameMode
void AMyGameMode::BeginPlay()
{
    Super::BeginPlay();

    // Spawn WebSocket client
    FActorSpawnParameters SpawnParams;
    AWebSocketClient* WSClient = GetWorld()->SpawnActor<AWebSocketClient>(SpawnParams);

    // Connect to server
    WSClient->Connect(TEXT("ws://localhost:8080"), TEXT("annotation"), TEXT("UnrealClient"));

    // Wait for connection, then send a message
    FTimerHandle TimerHandle;
    GetWorld()->GetTimerManager().SetTimer(TimerHandle, [WSClient]()
    {
        if (WSClient->IsConnected())
        {
            WSClient->SendMessage(TEXT("EventName=EventValue"));
        }
    }, 2.0f, false);
}
```

### Standalone C++ Example (Without Unreal)

For non-Unreal C++ applications, you can use a library like `websocketpp` or `libwebsockets`:

```cpp
#include <websocketpp/config/asio_no_tls_client.hpp>
#include <websocketpp/client.hpp>
#include <iostream>
#include <string>
#include <chrono>

typedef websocketpp::client<websocketpp::config::asio_client> client;

class WebSocketClient {
private:
    client ws_client;
    websocketpp::connection_hdl hdl;

    // .NET DateTime binary format conversion
    int64_t DateTimeToBinary() {
        const int64_t DOTNET_EPOCH_OFFSET = -62135596800000LL;
        const int64_t TICKS_PER_MILLISECOND = 10000LL;

        auto now = std::chrono::system_clock::now();
        auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(
            now.time_since_epoch()).count();

        int64_t dotnet_ms = ms - DOTNET_EPOCH_OFFSET;
        int64_t ticks = dotnet_ms * TICKS_PER_MILLISECOND;

        // Set UTC flag (bit 62)
        return ticks | (1LL << 62);
    }

    // Write 7-bit encoded integer
    std::vector<uint8_t> Write7BitEncodedInt(int32_t value) {
        std::vector<uint8_t> result;
        uint32_t uvalue = static_cast<uint32_t>(value);

        while (uvalue >= 0x80) {
            result.push_back(static_cast<uint8_t>((uvalue & 0x7F) | 0x80));
            uvalue >>= 7;
        }

        result.push_back(static_cast<uint8_t>(uvalue));
        return result;
    }

public:
    void Connect(const std::string& uri) {
        ws_client.init_asio();

        ws_client.set_open_handler([this](websocketpp::connection_hdl hdl) {
            this->hdl = hdl;
            std::cout << "Connected" << std::endl;
        });

        ws_client.set_message_handler([](websocketpp::connection_hdl, client::message_ptr msg) {
            std::cout << "Received: " << msg->get_payload() << std::endl;
        });

        websocketpp::lib::error_code ec;
        client::connection_ptr con = ws_client.get_connection(uri, ec);

        if (ec) {
            std::cout << "Connection error: " << ec.message() << std::endl;
            return;
        }

        ws_client.connect(con);
        ws_client.run();
    }

    void SendMessage(const std::string& message) {
        std::vector<uint8_t> binary_data;

        // 1. Write timestamp (8 bytes, little-endian)
        int64_t timestamp = DateTimeToBinary();
        for (int i = 0; i < 8; i++) {
            binary_data.push_back(static_cast<uint8_t>(timestamp >> (i * 8)));
        }

        // 2. Write string length (7-bit encoded)
        auto length_bytes = Write7BitEncodedInt(static_cast<int32_t>(message.length()));
        binary_data.insert(binary_data.end(), length_bytes.begin(), length_bytes.end());

        // 3. Write string data (UTF-8)
        binary_data.insert(binary_data.end(), message.begin(), message.end());

        // Send binary message
        websocketpp::lib::error_code ec;
        ws_client.send(hdl, binary_data.data(), binary_data.size(), 
            websocketpp::frame::opcode::binary, ec);

        if (ec) {
            std::cout << "Send error: " << ec.message() << std::endl;
        } else {
            std::cout << "Sent: " << message << std::endl;
        }
    }
};

int main() {
    WebSocketClient client;

    // Connect to SAAC server
    std::string uri = "ws://localhost:8080/ws/annotation?name=CppClient";
    client.Connect(uri);

    return 0;
}
```

### Key Differences from JavaScript

1. **Endianness**: C++ requires explicit little-endian byte ordering for the timestamp
2. **Memory Management**: Use smart pointers (`TSharedPtr` in Unreal) for WebSocket instances
3. **Threading**: Unreal's WebSocket module handles threading automatically; standalone C++ may require manual thread management
4. **UTF-8 Encoding**: Unreal provides `FTCHARToUTF8` and `FUTF8ToTCHAR` for string conversion

### Testing the Connection

To test your C++ client:

1. Start the SAAC server with WebSocketsManager
2. Run your C++ application
3. Monitor the server logs for connection events
4. Send test messages and verify they're received on the server

## Practical Example: Annotation System

The annotation system in SAAC demonstrates a complete WebSocket implementation:

### Server Side (C#)

```csharp
// Create WebSocket manager
var wsManager = new WebSocketsManager(
    isServer: true,
    prefixAddress: new List<string> { "http://localhost:8080/" },
    restrictToSecure: false
);

// Handle new connections
wsManager.OnNewWebSocketConnectedHandler += (sender, args) =>
{
    var (remoteName, topic, uri) = args;

    // Parse schema from query parameters
    var queryParams = HttpUtility.ParseQueryString(uri.Query);
    var schema = queryParams["schema"];

    // Create WebSocket source for receiving annotations
    var source = wsManager.ConnectWebsocketSource<string>(
        pipeline,
        deserializer,
        remoteName,
        topic,
        useSourceTime: false
    );

    // Process incoming annotations
    source.Do(annotation => {
        // Parse and handle annotation
        Console.WriteLine($"Received: {annotation}");
    });
};
```

### Client Side (HTML/JavaScript)

```html
<script>
    let websocket = null;

    function connectWebSocket() {
        const observerId = document.getElementById('observerId').value;
        const schema = document.getElementById('schemaSelector').value;

        websocket = new WebSocket(
            'ws://localhost:8080/ws/annotation?name=' + 
            encodeURIComponent(observerId) + 
            '&schema=' + encodeURIComponent(schema)
        );

        websocket.onopen = function(event) {
            console.log('Connected');
        };

        websocket.onerror = function(error) {
            console.error('WebSocket error:', error);
        };
    }

    function sendAnnotation(name, value) {
        const message = name + '=' + value;
        sendBinaryMessage(message);
    }
</script>
```

## Best Practices

1. **Topic Organization**: Use meaningful topic names that reflect the data stream purpose
2. **Error Handling**: Always implement error handlers for connection failures
3. **Resource Cleanup**: Properly dispose of WebSocketsManager when done
4. **Security**: Use `restrictToSecure` and SSL certificates for production deployments
5. **Naming**: Use query parameters to provide meaningful client identifiers
6. **Timestamps**: Ensure timestamp synchronization across distributed systems

## Lifecycle Management

### Starting the Component

```csharp
var pipeline = Pipeline.Create();
wsManager.Start(notifyCompletionTime => 
{
    // Called when component is ready
    Console.WriteLine("WebSocket manager started");
});
```

### Stopping the Component

```csharp
wsManager.Stop(DateTime.UtcNow, () => 
{
    // Called when component has stopped
    Console.WriteLine("WebSocket manager stopped");
});
```

### Disposal

```csharp
// Properly dispose to clean up resources
wsManager.Dispose();
```

The `Dispose` method:
- Cancels the listening thread (server mode)
- Stops the HTTP listener (server mode)
- Closes all active WebSocket connections
- Clears the WebSocket registry

## Troubleshooting

### Common Issues

**Connection Refused**
- Verify the server is running and listening on the correct port
- Check firewall settings
- Ensure the URL format is correct

**WebSocket Handshake Failed**
- Verify the server accepts WebSocket upgrade requests
- Check if `restrictToSecure` settings match between client and server
- Ensure the topic exists on the server

**Message Not Received**
- Verify timestamp encoding is correct
- Check serialization format matches between sender and receiver
- Ensure the WebSocket is in the Open state before sending

**Memory Leaks**
- Always call `Dispose()` on the WebSocketsManager
- Close WebSocket connections when no longer needed
- Unsubscribe from events before disposal

## See Also

- [Microsoft \\psi Documentation](https://github.com/microsoft/psi)
- [WebSocket Protocol (RFC 6455)](https://tools.ietf.org/html/rfc6455)
- [Annotation Components](AnnotationComponents.md)
- [Examples](Examples.md)
