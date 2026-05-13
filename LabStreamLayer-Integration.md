# LabStreamLayer Integration

## Summary

The LabStreamLayer integration provides [\psi](https://github.com/microsoft/psi) components to receive data from any [LSL](https://labstreaminglayer.org/) compatible device. It uses [liblsl-CSharp](https://github.com/labstreaminglayer/liblsl-Csharp) to automatically discover active LSL streams on the network, create the corresponding \psi components, and record their data inside the pipeline.

Source files are located in the [`LabStreamLayer`](https://github.com/SaacPSI/saac/tree/master/Components/LabStreamLayer) folder.

---

## Setup

### Prerequisites

- .NET Framework 4.8 (x64).
- [`lsl.dll`](https://github.com/sccn/liblsl/releases) and [`lsl_csharp.dll`](https://github.com/labstreaminglayer/liblsl-Csharp) placed in the `dep/` folder (already included in the repository).
- A running \psi pipeline (e.g. via **ServerApplication**).
- One or more LSL-compatible devices broadcasting streams on the local network.

### Adding the project reference

Add a reference to the `LabStreamLayer` project in your `.csproj`:

```xml
<ProjectReference Include="path\to\LabStreamLayer\LabStreamLayer.csproj" />
```

Make sure `lsl.dll` is copied to the output directory so it can be found at runtime.

---

## ServerApplication Integration

When using the **ServerApplication**, LabStreamLayer support can be toggled directly from the **Annotation & LSL** tab via a dedicated checkbox.

[[/images/ServerApplication_AnnotationANDLSLTab.png]]

When the checkbox is enabled, a `LabStreamLayerManager` is started automatically alongside the pipeline. All LSL-compatible devices that are broadcasting on the network will be discovered automatically and their streams will be recorded into the current session store — no additional configuration is required.

---

## Devices

### SifiBridge

Example using [SiFi Bridge CLI](https://docs.sifilabs.com/sifibridge/commands), use this [version](https://github.com/SiFiLabs/sifi-bridge-pub/releases/tag/2.0.0-b9) for multi-sensor support. 

```
>sifibridge --lsl -q
>>list ble
*You will have the list of devices with their mac address, for each device available. For for each device you want, do the two following commands:*
>>new NAME_OF_YOUR_DEVICE
*For example "new GreenBiopoint"*
>>connect xx:xx:xx:xx:xx (mac adress)
...
>>start --all
...
>>stop --all
>>command --all power-off
```

### Extract from store to CSV
See [PsiToolStore](https://github.com/microsoft/psi/tree/master/Sources/Tools/PsiStoreTool)

## Classes

### `LabStreamLayerManager`

The central manager that continuously resolves available LSL streams and creates or destroys `LabStreamLayerComponent<T>` instances accordingly. Each component runs inside its own `Subpipeline`.

**Constructor:**

```csharp
public LabStreamLayerManager(
    Pipeline pipeline,
    LogStatus? log = null,
    int updateSleepTime = 500,
    int maxBufferLength = 512)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `pipeline` | `Pipeline` | — | The parent \psi pipeline. |
| `log` | `LogStatus?` | `Console.WriteLine` | Optional logging delegate. |
| `updateSleepTime` | `int` | `500` | Milliseconds between stream discovery polls. |
| `maxBufferLength` | `int` | `512` | Maximum number of samples buffered per pull. |

**Key properties:**

| Property | Type | Description |
|---|---|---|
| `IsRunning` | `bool` | Whether the manager discovery loop is active. |
| `LabStreamComponents` | `Dictionary<string, ILabStreamLayerComponent>` | Active components keyed by `"name-type"`. |

**Key events:**

| Event | Signature | Description |
|---|---|---|
| `NewStream` | `EventHandler<string>` | Raised when a new LSL stream is discovered and a component is created. |
| `RemovedStream` | `EventHandler<string>` | Raised when a stream disappears and its component is disposed. |

**Key methods:**

| Method | Description |
|---|---|
| `Start()` | Starts the background discovery thread. |
| `Stop()` | Stops discovery and disposes all managed components. |
| `Dispose()` | Releases all resources. |

The component key follows the format `"{streamName}-{streamType}"` (e.g. `"EEG-EEG"` or `"Markers-Markers"`).

---

### `LabStreamLayerComponent<T>`

Generic \psi source component that pulls samples from a single LSL `StreamInlet` and posts them on one or more typed `Emitter<T>` — one per LSL channel.

**Supported channel formats and mapped .NET types:**

| LSL `channel_format_t` | .NET type |
|---|---|
| `cf_string` | `string` |
| `cf_double64` | `double` |
| `cf_float32` | `float` |
| `cf_int64` | `long` |
| `cf_int32` | `int` |
| `cf_int16` | `short` |
| `cf_int8` | `char` |
| `cf_undefined` | *(skipped)* |

**Key properties:**

| Property | Type | Description |
|---|---|---|
| `Out` | `List<Emitter<T>>` | One emitter per LSL channel, named `"{name}-{type}-Out{n}"`. |
| `StreamInfo` | `StreamInfo` | The LSL stream metadata. |
| `IsRunning` | `bool` | Whether the pull loop is active. |
| `Name` | `string` | Identifier in the form `"{streamName}-{streamType}"`. |
| `MaxBufferLength` | `int` | Maximum samples per pull chunk. |

Timing is synchronized with the \psi pipeline clock: each sample's originating time is computed from the LSL timestamp and `time_correction`, anchored to the pipeline start time.

---

### `ILabStreamLayerComponent`

Interface implemented by `LabStreamLayerComponent<T>`, used by `LabStreamLayerManager` to manage components without knowing their concrete type parameter.

| Method | Description |
|---|---|
| `GetChannels<TChannelType>()` | Returns the list of output emitters cast to the requested type. |
| `GetStreamInfo()` | Returns the LSL `StreamInfo` for the stream. |
| `GetStreamChannelType()` | Returns the .NET type of the channel data, or `null` if unknown. |
| `GetParent()` | Returns the `Subpipeline` that hosts this component. |
| `Dispose()` | Closes the LSL inlet and stops the pull thread. |

---

## Class Hierarchy

```
LabStreamLayerManager
└── creates / disposes LabStreamLayerComponent<T>  (one per discovered stream)

ILabStreamLayerComponent  (interface)
└── LabStreamLayerComponent<T>  (ISourceComponent, IDisposable)
    └── Out : List<Emitter<T>>  (one per LSL channel)
```

---

## Examples

### Starting the manager in a pipeline

```csharp
using var pipeline = Pipeline.Create();
var manager = new LabStreamLayerManager(pipeline, log: Console.WriteLine);
manager.Start();

manager.NewStream += (sender, key) =>
    Console.WriteLine($"New LSL stream connected: {key}");

manager.RemovedStream += (sender, key) =>
    Console.WriteLine($"LSL stream disconnected: {key}");

pipeline.RunAsync();
Console.ReadLine();
pipeline.Dispose();
```

### Accessing emitters of a discovered stream

Once a stream is discovered, retrieve its component from `LabStreamComponents` and subscribe to its outputs:

```csharp
manager.NewStream += (sender, key) =>
{
    if (!manager.LabStreamComponents.TryGetValue(key, out var component))
        return;

    // Example: float stream (e.g. EEG data)
    var channels = component.GetChannels<float>();
    foreach (var emitter in channels)
    {
        emitter.Do((sample, envelope) =>
            Console.WriteLine($"[{key}] {envelope.OriginatingTime}: {sample}"));
    }
};
```

### Subscribing to a string marker stream

```csharp
manager.NewStream += (sender, key) =>
{
    if (!key.EndsWith("-Markers"))
        return;

    var component = manager.LabStreamComponents[key];
    var channels = component.GetChannels<string>();
    channels[0].Do((marker, envelope) =>
        Console.WriteLine($"Marker received at {envelope.OriginatingTime}: {marker}"));
};
```