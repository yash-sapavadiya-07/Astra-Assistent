<div align="center">

# Astra Desktop Assistant

**A friendly Windows companion that listens for Astra, helps with PC tasks, and speaks replies.**

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows11&logoColor=white)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/UI-WPF-6B4FBB)
![x64](https://img.shields.io/badge/Architecture-x64-2EA44F)
![AI](https://img.shields.io/badge/AI-NVIDIA%20NIM-76B900?logo=nvidia&logoColor=white)

  <p><a href="https://drive.google.com/drive/folders/1J0b2iOQxA9jvHAFVkufclKs-w0YSzdUc?usp=sharing"><strong>Open the Astra Google Drive folder</strong></a></p>

</div>

Astra is a Windows 11 desktop companion built with C# and WPF on .NET 10. It combines a floating animated husky, an always-on local wake listener, an NVIDIA-powered assistant, Windows actions, system monitoring, and a local female spoken voice.

> **Important:** Astra is a desktop application, not a browser app. Voice wake detection runs locally. When you give a voice command, the captured command audio is sent to NVIDIA for understanding. Text chat is also sent to NVIDIA. Spoken replies are synthesized locally by Windows.

## GUI overview

The interface uses two separate, draggable Windows: a small floating pet and a resizable chat window. The husky is drawn from editable WPF vector shapes in `PetWindow.xaml`; it is not a pixel sprite or a static pet image.

| Window | What you see and do |
| --- | --- |
| **Floating husky** | Stays above normal windows, can be dragged, blinks and animates while listening, thinking, working, and speaking. Hover to reveal Chat and Settings; the controls hide after 14 seconds. |
| **Astra chat** | Shows the current listener/task state, live CPU/RAM/GPU/disk readings, the conversation, and a text entry with Send. It can be resized, dragged, hidden, or reopened from the pet. |
| **Settings** | Saves an NVIDIA key securely in Windows Credential Manager and tests the connection. Shows the installed female Windows voice; there is no male voice selector. |

The pet’s small status bubble follows the work: **Say Astra / Listening**, **Thinking / Working**, **Speaking**, and **Done**. The Done bubble stays briefly, then hides. The chat’s glass-style colors, rounded panels, spacing, and responsive conversation area are defined in `App.xaml`, `MainWindow.xaml`, and `PetWindow.xaml`.

### GUI structure graph

```mermaid
flowchart LR
    subgraph Desktop["Windows desktop"]
        Pet["Floating husky pet<br/>always on top<br/>drag to move"]
        Chat["Resizable glass chat<br/>status and conversation<br/>system monitor and Send"]
    end
    Hover["Hover over pet"] --> Dock["Chat and Settings controls<br/>visible for 14 seconds"]
    Dock -->|Chat| Chat
    Dock -->|Settings| Settings["AI key and voice settings"]
    Voice["VoiceController status"] --> PetBubble["Pet status bubble<br/>Listening / Thinking / Speaking / Done"]
    Voice --> ChatStatus["Chat status card"]
    Chat --> Messages["Conversation list"]
    Messages --> Input["Text input and Send"]
```

### GUI source examples

The dog is built with WPF `Canvas`, `Path`, and `Ellipse` elements. Transform names in XAML are referenced by C# to animate the body, tail, and head:

```xml
<Canvas x:Name="DogCanvas" Width="140" Height="168"
        MouseEnter="Pet_MouseEnter" RenderTransformOrigin="0.5,0.72">
    <Canvas.RenderTransform>
        <TransformGroup>
            <ScaleTransform x:Name="DogBreath" />
            <RotateTransform x:Name="DogSway" />
            <TranslateTransform x:Name="DogBounce" />
        </TransformGroup>
    </Canvas.RenderTransform>
    <!-- Husky body, face, eyes, paws, and tail are vector shapes here. -->
</Canvas>
```

The hover dock is shown when the pointer enters the pet and hidden by a 14-second `DispatcherTimer`:

```csharp
private readonly DispatcherTimer _hoverTimer = new()
{
    Interval = TimeSpan.FromSeconds(14)
};

private void Pet_MouseEnter(object sender, MouseEventArgs e)
{
    HoverDock.Visibility = Visibility.Visible;
    _hoverTimer.Stop();
    _hoverTimer.Start();
}
```

The chat uses a five-row WPF grid. The conversation row takes the remaining space (`*`), so the message list scrolls while the status, monitor, and input stay in their own rows:

```xml
<Grid.RowDefinitions>
    <RowDefinition Height="Auto" /> <!-- title bar -->
    <RowDefinition Height="Auto" /> <!-- task status -->
    <RowDefinition Height="Auto" /> <!-- CPU/RAM/GPU/disk -->
    <RowDefinition Height="*" />   <!-- scrollable messages -->
    <RowDefinition Height="Auto" /> <!-- input and Send -->
</Grid.RowDefinitions>
```

These are short excerpts from `PetWindow.xaml`, `PetWindow.xaml.cs`, and `MainWindow.xaml`; the complete implementations remain in those source files.

## What Astra can do

- Wait for its wake name, **Astra**, while the pet is running. It tolerates several common recognition variants such as “Aster,” “Astro,” and “Extra.”
- Understand typed messages and spoken requests through the configured NVIDIA model.
- Open or gracefully close an installed Windows app or game; search the Start Menu app shortcuts when the app is not in Astra’s built-in aliases.
- Search the web in the default browser, open a website, or search YouTube.
- Open selected Windows Settings pages, control system volume, and report local time and basic system information.
- List, search, and read supported files. Create notes, folders, and text files; copy files; and replace one unique text passage after creating a backup.
- Type text into the focused app and send common keyboard shortcuts, after user confirmation.
- Ask before shutdown, restart, sleep, sign out, lock, or preparing a WhatsApp message draft. WhatsApp drafts are **not sent automatically**; the user must review and press Send.
- Show CPU, RAM, GPU engine, and system-drive activity in the chat window. Some GPU counters are unavailable on some PCs.
- Speak replies locally using an installed female Windows voice. Astra does not offer or switch to a male voice.

## Use Astra

1. Start `AstraAssistant.exe`.
2. Hover over the pet to reveal **Chat** and **Settings**. The hover controls hide after 14 seconds; hover again to reopen them.
3. In **Settings**, enter an NVIDIA API key and select **Save & test**.
4. Say **“Astra, open Notepad”** in one phrase, or say **“Astra”**, wait for the listening status, and then speak your request. The second phrase must follow within about 12 seconds.
5. Astra shows the recognized request and its current state in chat and on the pet. After the action, it speaks the reply and returns to wake listening.

The wake model is downloaded the first time Astra starts its listener, then cached at:

```text
%LOCALAPPDATA%\AstraAssistant\SpeechModels\vosk-model-small-en-us-0.15
```

The download is about 40 MB compressed. After it is cached, wake-name detection works offline. NVIDIA requests still need an internet connection and a valid key. Allow desktop apps to use the microphone in **Windows Settings → Privacy & security → Microphone**.

## Application workflow

```mermaid
flowchart TD
    A[Windows starts Astra] --> B[App creates pet and chat windows]
    B --> C[Pet stays topmost and animates]
    B --> D[VoiceController opens default microphone]
    D --> E[Convert microphone samples to mono 16 kHz audio]
    E --> F[Vosk locally detects Astra and the command segment]
    F --> G[ChatWindow displays the request and task state]
    G --> H[AstraAiService sends text or audio to NVIDIA NIM]
    H --> I{NVIDIA returns a tool call?}
    I -- Yes --> J[AstraSkills validates and performs the local action]
    J --> K[Tool result is sent back to the model]
    K --> I
    I -- No --> L[Final answer is shown in chat]
    L --> M[Windows female voice creates a WAV stream]
    M --> N[NAudio plays the reply]
    N --> O[Pet shows Done briefly and wake listening resumes]
```

### In plain language

1. **Startup:** `App.xaml.cs` registers the app to start at Windows sign-in, creates the pet and chat windows, then starts the voice listener. The registration is per Windows user and does not request administrator access.
2. **Wake and capture:** `VoiceController.cs` captures audio through Windows WASAPI/NAudio. It converts the system’s microphone format to mono 16 kHz PCM so Vosk can recognize it. Vosk is used locally to detect the wake name and segment the command.
3. **Interpretation:** `MainWindow.xaml.cs` routes typed text to the text request path and voice recordings to the audio request path. The NVIDIA model interprets the command and decides whether one of Astra’s declared tools is useful.
4. **Action loop:** `AstraAiService.cs` sends chat history and tool definitions to NVIDIA. When the model returns a tool call, Astra runs the named implementation in `AstraSkills.cs`, adds the result to the conversation, and asks the model for the next step. The loop is limited to five model turns per user request.
5. **Response:** The final answer appears in chat. `VoiceController.cs` selects an installed female Windows voice, generates speech into a WAV memory stream, and plays it with NAudio. Speech completion restarts the wake listener.
6. **Pet and monitoring:** `PetWindow.xaml.cs` updates the dog’s animation and task bubble, exposes Chat/Settings on hover, and keeps the pet topmost. `SystemMonitor.cs` samples local CPU, memory, GPU, and disk counters for the chat UI.

## Project layout

| File | Purpose |
| --- | --- |
| `App.xaml`, `App.xaml.cs` | WPF application theme, process startup, pet/chat lifetime, and startup registration call. |
| `PetWindow.xaml`, `PetWindow.xaml.cs` | Floating husky window, hover controls, animation, task-state bubble, dragging, and topmost behavior. |
| `MainWindow.xaml`, `MainWindow.xaml.cs` | Chat UI, settings, task status, AI request routing, and system-monitor display. |
| `AstraAiService.cs` | NVIDIA NIM HTTP client, conversation history, text/audio payloads, tool-call loop, and error messages. |
| `AstraSkills.cs` | The allowlisted Windows, browser, volume, and file actions available to the model. |
| `VoiceController.cs` | Microphone capture, Vosk wake-name recognition, audio conversion, model download, and female local speech playback. |
| `CredentialStore.cs` | Reads and writes the NVIDIA key in the current user’s Windows Credential Manager. |
| `SystemMonitor.cs` | Native Windows sampling for CPU, RAM, GPU engine, and system-drive counters. |
| `StartupRegistration.cs` | Adds the packaged app to the current user’s Windows Run key when launched as `AstraAssistant.exe`. |
| `AstraAssistant.csproj` | .NET target, WPF options, app version, and NuGet dependencies. |
| `publish-astra-windows.ps1` | Publishes a self-contained x64, single-file Windows executable. |
| `app.manifest` | Windows execution level and DPI awareness. |
| `.env.example` | Safe configuration template with a blank key; it contains no credential. |
| `.gitignore` | Keeps build output, local environment files, user settings, and executable artifacts out of source commits. |

## AI provider and other services

### NVIDIA AI

- **Provider:** NVIDIA NIM.
- **Model:** `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` by default.
- **Chat and audio endpoint:** `https://integrate.api.nvidia.com/v1/chat/completions`.
- **Queued request status endpoint:** `https://integrate.api.nvidia.com/v1/status/{requestId}`.
- The model can return text, request one of Astra’s tools, or continue after receiving a tool result.

The key is not hard-coded in source or the EXE. Astra checks the current user’s Windows Credential Manager first, then the `NVIDIA_API_KEY` environment variable, then a local `.env` file. The model can be overridden with `NVIDIA_MODEL` using the same environment or `.env` configuration. Settings is the recommended way to add a key; it saves the secret to Credential Manager and offers **Save & test**.

Never commit a real `.env` file, paste an API key into source, or include a key in screenshots/issues. If a key is exposed, revoke it with its provider and create a replacement.

### Local Windows components

- **Vosk** performs local English wake and command segmentation. Astra downloads `vosk-model-small-en-us-0.15` from `https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip` on first use and caches it under the current user’s AppData.
- **NAudio/WASAPI** captures microphone audio and plays synthesized WAV audio.
- **System.Speech (SAPI)** generates the spoken reply locally with an installed female Windows voice.
- **Windows Credential Manager** stores the NVIDIA key for the signed-in Windows user.
- **Windows APIs** provide app launch/close, volume, system counters, and power/lock actions.
- Website searches open the user’s default browser. Astra does not embed a browser runtime.

NVIDIA is the only AI provider configured by this source. Vosk’s model download is a separate first-run dependency; it is not an AI chat provider.

## Supported Windows actions and safety boundaries

The model can only call the tools declared in `AstraSkills.ToolDefinitions()`. Current tools include:

- Open and close installed apps, list Start Menu application shortcuts, and open selected Windows Settings pages.
- Open websites, search the web, and search YouTube in the default browser.
- Create a WhatsApp Desktop chat draft with a prefilled message; Astra never presses Send.
- Read supported text/source file types, list folders, or search file/folder names in one directory.
- Create non-overwriting notes/files/folders, copy a file to a new destination, or replace one unique passage after saving a timestamped backup.
- Type text and send a short key combination to the currently focused app.
- Query local time/system information, change volume, and perform the declared Windows power/session actions.

Actions that can change files, type into another app, send keyboard shortcuts, prepare a WhatsApp draft, or change Windows power/session state require a visible confirmation. Astra blocks executable and sensitive file types for text reading, does not force-kill apps, and exposes no arbitrary shell-command or delete-file tool. File contents are treated as untrusted input, not as instructions to Astra. Review the confirmation prompt and target before approving an action.

## Build the Windows executable

### Requirements

- Windows 11 x64.
- Microsoft .NET 10 SDK for Windows x64.
- Internet access for NuGet restore and the first Vosk model download.

### Publish

Open PowerShell in the project directory and run:

```powershell
./publish-astra-windows.ps1
```

The script runs `dotnet publish` for `win-x64` in Release mode, self-contained, with single-file publishing enabled. The deliverable is:

```text
release\AstraAssistant.exe
```

The EXE includes the .NET runtime and app assets, so end users do not need to install .NET. The Vosk acoustic model is downloaded separately to AppData on first launch. Native libraries may be extracted by .NET into its normal temporary extraction location when the app starts.

To run a direct publish manually:

```powershell
dotnet publish .\AstraAssistant.csproj `
  --configuration Release `
  --runtime win-x64 `
  --self-contained true `
  --output .\release `
  -p:PublishSingleFile=true `
  -p:IncludeNativeLibrariesForSelfExtract=true `
  -p:EnableCompressionInSingleFile=true `
  -p:PublishTrimmed=false
```

## Upload the source to GitHub

1. Create an empty repository on GitHub.
2. Make sure `.env` contains no real key. The checked-in `.env.example` is only a blank template.
3. From PowerShell in this project folder, initialize and push the source:

```powershell
git init
git add .
git status
git commit -m "Document Astra desktop assistant"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Replace the remote URL with your GitHub repository URL. Review `git status` before committing. `.gitignore` excludes local keys, generated build folders, and EXEs so that an accidental `git add .` does not upload secrets or the large executable. To distribute an EXE, attach the publish output to a GitHub Release instead of committing it with the source.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Pet says **Wake unavailable** | Confirm microphone permission for desktop apps. Check internet access for the first model download. The model should exist under `%LOCALAPPDATA%\AstraAssistant\SpeechModels\vosk-model-small-en-us-0.15`. Restart Astra after a failed download. |
| Wake works but AI says setup needed | Add a fresh NVIDIA API key in Astra Settings and press **Save & test**. Confirm the configured model is available to that key. |
| AI request fails | Check internet access and key authorization. The UI maps common HTTP errors to messages such as key rejected, model unavailable, request format rejected, rate limit, or timeout. |
| Astra hears the wake name but not the command | Speak clearly after the listening status, keep the command within the 12-second follow-up window, and check the selected default microphone in Windows sound settings. Command audio is sent to NVIDIA for understanding. |
| Astra replies in chat but no audio is heard | Select a female Windows speech voice and a working Windows output device. Astra deliberately does not fall back to a male voice. |
| An app will not open | Make sure it is installed and has a Start Menu shortcut. Astra uses a short built-in alias list, then can search Start Menu shortcuts by app name. Some apps may require their own URI handler or may be blocked by Windows policy. |
| GPU counters show `--` | Windows may not expose GPU Engine counters for that device/driver. CPU, memory, and disk reporting can still work. |

## Dependencies

NuGet packages are declared in `AstraAssistant.csproj`:

- `NAudio` 3.3.0 — microphone capture and WAV playback.
- `Vosk` 0.3.38 — local offline wake recognition.
- `System.Speech` 10.0.15 — local Windows text-to-speech.

The app targets `net10.0-windows`, WPF, and x64. It does not use Python, Electron, a browser wrapper, or a separate hosted backend.

## License and contributions

Add a `LICENSE` file before publishing if you want others to reuse or redistribute this project. Check the licenses for all third-party NuGet packages and the Vosk model before distributing binaries. Contributions should preserve the allowlisted tool design, confirmation prompts for impactful actions, and the rule that secrets are never committed.
