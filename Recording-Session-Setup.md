# Recording Session Setup

This page describes how to set up a recording session with the **ServerApplication** and the remote applications **CameraRemoteApp**, **VideoRemoteApp** and **WhisperRemoteApp**: the configuration to check before the session, the order in which the applications start and stop, and how to verify that each one records.

Each section is also available as a PDF guide, to print or keep beside the recording computers. The user guide of each application describes all its options.

| Application | Setup guide (PDF) | User guide |
|-------------|-------------------|------------|
| ServerApplication | [ServerApplication-Setup-Guide.pdf](files/ServerApplication-Setup-Guide.pdf) | [ServerApplication](ServerApplication) |
| CameraRemoteApp | [CameraRemoteApp-Setup-Guide.pdf](files/CameraRemoteApp-Setup-Guide.pdf) | [CameraRemoteApp](CameraRemoteApp) |
| VideoRemoteApp | [VideoRemoteApp-Setup-Guide.pdf](files/VideoRemoteApp-Setup-Guide.pdf) | [VideoRemoteApp](VideoRemoteApp) |
| WhisperRemoteApp | [WhisperRemoteApp-Setup-Guide.pdf](files/WhisperRemoteApp-Setup-Guide.pdf) | [WhisperRemoteApp](WhisperRemoteApp) |

## Order of operations

1. **ServerApplication**: check the configuration, then click "Start Session". The server is started first and stopped last.
2. **Remote applications**: on each recording computer, configure CameraRemoteApp, VideoRemoteApp and WhisperRemoteApp, then click "Start Network Only". Each application appears in the "Connected Devices" section of the ServerApplication.
3. **Recording**: in the ServerApplication, click "Start All", then check in the log that each application has started its streams.
4. **End of the session**: click "Stop All" (the remote applications close), then "Stop Session", then "Quit".
5. **Check**: open the dataset in PsiStudio and verify its quality and integrity.

All the remote applications, and Unity, point to the IP shown in the "RendezVous Host" field of the ServerApplication. Each remote application uses its own "CommandPort": the default value can be kept as long as no other application connected to the ServerApplication uses it.

Once connected, a remote application is started and stopped by the ServerApplication: do not use its local start and stop controls.

## ServerApplication

[Download this guide (PDF)](files/ServerApplication-Setup-Guide.pdf)

The ServerApplication is the central hub that orchestrates all remote recording applications. It must be started first and stopped last in every recording session. All external applications (CameraRemoteApp, VideoRemoteApp, WhisperRemoteApp, Unity) connect to it via the network.

### Before the session: Configuration tab

- Verify that the "RendezVous Host" field displays the IP address of the current computer. To find it, open a Command Prompt and run `ipconfig`, then use the IPv4 address shown. All external applications and Unity point to this IP.
- Set "Store Mode" to "Independant" or "Dictionnary" according to your experimental needs (see [Store Mode Configuration](ServerApplication#store-mode-configuration)).
- Update the "Dataset Path" for the current session, using the format `[Name]_[Year]/[DayMonth]/[SessionNumber]/[RecordingType]`. Example: `MyStudy_2026/2206/1/F2F` (session 1 of 22 June, face-to-face recording).
- Update the "Dataset Name" if necessary.
- Set "Session Mode" to **Increment**.
- Update the "Session Name" if necessary.
- Uncheck "Get Streams Logs".
- Only if your experiment uses a DLL with classes specific to it: update the "Extra Configuration" folder path to match your experiment.
- Click "Save Configuration".

### Before the session: Annotation and LSL tab

> **⚠ Note:** annotations currently work on the computer of the ServerApplication only (localhost), not over the network.

- Check "Enable Annotations".
- Verify that the "Annotation Schema Directory" is set correctly. If not, navigate to `...\Documents\PsiStudio\AnnotationSchemas\`.
- Verify that the "Annotation Web Page (HTML)" path is set correctly. If not, navigate to `[saac folder]\Components\AnnotationsComponents\AnnotationFiles\annotation.html`.
- Set "Annotation Port" to 8080.
- Click "Save Configuration".
- Once the server is started, the annotation page is accessible at http://localhost:8080. Complete the configuration of the annotation page for your experiment.

### Starting the recording: Overview tab

- Click "Start Session". A successful start produces the entry "Server started" in the "Log" tab.
- Once all external applications are configured and waiting, click "Start All".
- For each connected application, verify that the following log sequence appears:

```
Process [ExternalApp Name]
    Stream [Name]
    ...
Process [ExternalApp Name] sources added: [number of streams]
SubPipeline [ExternalApp Name] started.
```

> **⚠ Note:** if the expected log output does not appear for an application, data collection is not active: the application has likely crashed. Restart the full setup from the beginning.

### Stopping the recording: Overview tab

- Click "Stop All" to stop recording on all connected external applications. They are closed automatically.
- Click "Stop Session" to stop the ServerApplication recording.
- Click "Quit" to close the ServerApplication.
- Open PsiStudio and verify the quality and integrity of the recorded dataset.

## CameraRemoteApp

[Download this guide (PDF)](files/CameraRemoteApp-Setup-Guide.pdf)

The CameraRemoteApp streams video from an external camera to the ServerApplication. It must be configured before the recording session starts.

### Step 1: Hardware

- Connect and set up the external camera on the recording computer.
- Open the CameraRemoteApp.

### Step 2: Network tab

- Check the "Activate" box.
- Enter the server IP address in the "Server IP" field: the IP shown in the ServerApplication "RendezVous Host" field.
- Set a value in the "CommandPort" field. You may use the default value, but it must be unique across all external applications connected to the ServerApplication.
- In the "IP To Use" drop-down, select the IPv4 address of the current computer. If CameraRemoteApp runs on a different computer from the server, this IP differs from the server IP.
- No other changes are required on this tab.

### Step 3: Video Sources tab

- Select your camera from the "Video Source" drop-down menu.
- Select the appropriate sensor type from the "Sensor type" drop-down menu. The available configuration options update automatically to match the selected sensor.
- Set the image encoding level to a value between 75% and 90%. This reduces video quality slightly but prevents saturation of the network.

### Step 4: General tab

- Verify that both "Network" and "Streaming" are checked.
- Click "Save Configuration".

### Connecting: General tab

- Confirm that the recording session has been started in the ServerApplication.
- Click "Start Network Only". The CameraRemoteApp connects to the server and appears in the "Connected Devices" section of the ServerApplication. Its connection is also reflected in the ServerApplication logs.
- The ServerApplication now manages all Start and Stop commands for this application.

> **⚠ Note:** "Start" and "Stop" of camera recording are managed by the ServerApplication. Do not use the local start/stop controls after connecting.

## VideoRemoteApp

[Download this guide (PDF)](files/VideoRemoteApp-Setup-Guide.pdf)

The VideoRemoteApp captures and streams screen recordings from the computer to the ServerApplication. Use it to record what a screen shows, for example the view of a VR or desktop application. It runs on the computer whose screen is recorded: the computer of the ServerApplication or another computer of the network.

### Step 1: General tab

- In the "General Configuration" section, check "Network" and "Streaming", and uncheck "Local Recording".
- Click "Save Configuration".

### Step 2: Network tab

- Enter the server IP address in the "Server IP" field: the IP shown in the ServerApplication "RendezVous Host" field. When both applications run on the same computer, it is also the IP of this computer.
- Set a value in the "CommandPort" field. You may use the default value, but it must be unique across all external applications connected to the ServerApplication.
- In the "IP To Use" drop-down, select the IPv4 address of the current computer. If VideoRemoteApp runs on a different computer from the server, this IP differs from the server IP.
- No other changes are required on this tab.

### Step 3: Captures tab

- Set "Capture Interval (ms)" to your desired frame rate, e.g. 33.3 ms = 30 fps, 16.6 ms = 60 fps.
- Set "Encoding Level" to a value between 75% and 90% (recommended).
- Configure "Cropping Areas" as needed:
  - click "Add" to create a new cropping area;
  - click "Select Zone" and draw the region you want to capture (to capture the full screen, select the entire screen area);
  - in the "Edit Selected Cropping Area" field, rename the area (e.g. "Full Screen");
  - repeat to add further cropping areas as required.

> **⚠ Note:** cropping is optimised for 1920×1080 screens. Inconsistencies in the cropped region may occur at other resolutions.

### Step 4: General tab

- Click "Save Configuration".

### Connecting: General tab

- Confirm that the recording session has been started in the ServerApplication.
- Click "Start Network Only". The VideoRemoteApp connects to the server and appears in the "Connected Devices" section of the ServerApplication. Its active data streams appear in the ServerApplication log once recording starts.
- The ServerApplication now manages all Start and Stop commands for this application.

> **⚠ Note:** "Start" and "Stop" of screen capture recording are managed by the ServerApplication. Do not use the local start/stop controls after connecting.

## WhisperRemoteApp

[Download this guide (PDF)](files/WhisperRemoteApp-Setup-Guide.pdf)

The WhisperRemoteApp captures and streams the audio of the microphones to the ServerApplication. It records the speech of the participants, one audio channel per participant.

### Step 1: Hardware

- Connect the microphones, or the receiver of a wireless microphone system, to the recording computer.
- With a wireless system, power on the receiver only: leave the transmitters off for now.
- Open the WhisperRemoteApp.
- Click "OK" on the Language Origin Selection pop-up.

### Step 2: General tab

- In the "General Configuration" section, check "Network" and "Streaming", and uncheck "Whisper" and "Local Recording".
- Click "Save Configuration".

### Step 3: Network tab

- Enter the server IP address in the "Server IP" field: the IP shown in the ServerApplication "RendezVous Host" field.
- Set a value in the "CommandPort" field. You may use the default value, but it must be unique across all external applications connected to the ServerApplication.
- In the "IP To Use" drop-down, select the IPv4 address of the current computer. If WhisperRemoteApp runs on a different computer from the server, this IP differs from the server IP.
- No other changes are required on this tab.

### Step 4: AudioSource tab

- In the "AudioSource" drop-down, select "Microphones".
- Click "Resfresh list". The microphone, or the wireless receiver, appears as a detected audio source. A wireless receiver appears as one device, for example "Desktop Microphone (&lt;receiver name&gt;)".
- A device with several channels provides one channel per microphone, i.e. one per participant.
- Assign a label to each channel to identify the speakers, for example "Participant1", "Participant2".

### Step 5: General tab

- Click "Save Configuration".

### Connecting: General tab

- With a wireless system, power on the transmitters and confirm that the receiver detects them.
- Verify that each channel holds the voice of its participant before starting the experiment.
- Confirm that the recording session has been started in the ServerApplication.
- Click "Start Network Only". The WhisperRemoteApp connects to the server and appears in the "Connected Devices" section of the ServerApplication. Its connection is also reflected in the ServerApplication logs.
- The ServerApplication now manages all Start and Stop commands for this application.

> **⚠ Note:** "Start" and "Stop" of microphone recording are managed by the ServerApplication. Do not use the local start/stop controls after connecting.
