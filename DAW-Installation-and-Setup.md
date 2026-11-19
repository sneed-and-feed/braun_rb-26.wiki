# DAW Installation & Host Setup Guide

The BRAUN RB-26 is distributed in industry-standard audio plugin formats across Windows, macOS, and Linux, supporting 64-bit VST3, CLAP, AU/AUv2/AUv3, and Standalone operation.

---

## 1. Distribution Packages (v1.5.1)

Precompiled release bundles are available on the **[GitHub Releases Page](https://github.com/sneed-and-feed/braun_rb-26/releases/tag/v1.5.1)**:

- **Windows x64**:
  - **[`BRAUN_RB26-v1.5.1-Windows-x64.zip`](https://github.com/sneed-and-feed/braun_rb-26/releases/download/v1.5.1/BRAUN_RB26-v1.5.1-Windows-x64.zip)**: Complete distribution containing VST3 (`BRAUN_RB26.vst3`), CLAP (`BRAUN_RB26.clap`), Standalone executable (`BRAUN_RB26.exe`), and documentation.
  - **[`BRAUN_RB26-v1.5.1-VST3-Windows-x64.zip`](https://github.com/sneed-and-feed/braun_rb-26/releases/download/v1.5.1/BRAUN_RB26-v1.5.1-VST3-Windows-x64.zip)**: Streamlined standalone VST3 bundle for quick drop-in DAW installation.
- **macOS (Universal - Apple Silicon & Intel)**:
  - **[`BRAUN_RB26-v1.5.1-macOS-Universal.zip`](https://github.com/sneed-and-feed/braun_rb-26/releases/download/v1.5.1/BRAUN_RB26-v1.5.1-macOS-Universal.zip)**: Universal binary bundle containing Audio Unit (`BRAUN_RB26.component`), VST3 (`BRAUN_RB26.vst3`), CLAP (`BRAUN_RB26.clap`), and Standalone application (`BRAUN_RB26.app`).
- **Linux**: Native compilation via CMake produces standard VST3, CLAP, and Standalone binaries.

---

## 2. Operating System Installation Directories

### Windows (x64)

#### VST3 Plugin
Extract `BRAUN_RB26.vst3` and copy it to the standard Windows 64-bit VST3 directory:
```
C:\Program Files\Common Files\VST3\
```
*PowerShell automated installation command:*
```powershell
Copy-Item -Recurse "BRAUN_RB26.vst3" "C:\Program Files\Common Files\VST3\"
```

#### CLAP Plugin
Extract `BRAUN_RB26.clap` and copy it to the standard CLAP directory:
```
C:\Program Files\Common Files\CLAP\
```
*PowerShell automated installation command:*
```powershell
Copy-Item "BRAUN_RB26.clap" "C:\Program Files\Common Files\CLAP\"
```

#### Standalone Application
Run `BRAUN_RB26.exe` directly from any folder. No registry modifications or installer required. Supports ASIO, WASAPI, and DirectSound low-latency audio drivers.

---

### macOS (Apple Silicon & Intel Universal)

#### Audio Unit (AU / AUv2 / AUv3)
Install `BRAUN_RB26.component` to your user or system Audio Components folder:
```bash
cp -R "BRAUN_RB26.component" ~/Library/Audio/Plug-Ins/Components/
```
*Verify AU plugin registration in Terminal:*
```bash
auval -v aumu Rb26 Brun
```

#### VST3 Plugin
```bash
cp -R "BRAUN_RB26.vst3" ~/Library/Audio/Plug-Ins/VST3/
```

#### CLAP Plugin
```bash
cp -R "BRAUN_RB26.clap" ~/Library/Audio/Plug-Ins/CLAP/
```

#### Standalone App
Launch `BRAUN_RB26.app` directly with native CoreAudio integration.

---

### Linux (Ubuntu, Debian, Fedora, Arch)

#### VST3 Plugin
```bash
mkdir -p ~/.vst3
cp -r "BRAUN_RB26.vst3" ~/.vst3/
```

#### CLAP Plugin
```bash
mkdir -p ~/.clap
cp "BRAUN_RB26.clap" ~/.clap/
```

#### Standalone Executable
Run `./BRAUN_RB26` directly. It automatically interfaces with ALSA, JACK, and PipeWire audio servers.

---

## 3. Host-Specific Configuration & DAW Guidance

### Ableton Live
1. Open **Preferences → Plug-Ins**.
2. Turn **Use VST3 Plug-In System Folders** to **ON**.
3. Click **Rescan Plug-Ins**.
4. Drag `BRAUN RB-26` onto an Audio Track, Return Bus (Send/Return aux), or Master Track.
5. **Aux Bus Setup**: When used on a Return bus, set **DRY/WET** to `100% WET` on Deck 06.
6. **Automation**: In Ableton Live, all 29 APVTS parameters (including `pitch_boost`, `manifold_type`, and `pitch_warp`) appear directly in the automation lane chooser.

### FL Studio
1. Open **Options → Manage Plugins**.
2. In Plugin search paths, confirm `C:\Program Files\Common Files\VST3` and `C:\Program Files\Common Files\CLAP` are present.
3. Click **Find installed plugins**.
4. In the FL Studio Mixer, insert `BRAUN RB-26` on any FX insert slot.
5. **Parameter Automation**: Right-click any knob in Native UI mode to access FL Studio's native **Create automation clip** and **Link to controller** context menu.

### Cockos Reaper
1. Open **Preferences → Plug-ins → VST** (or **CLAP**).
2. Click **Re-scan**.
3. Insert `BRAUN RB-26` on any track. Reaper supports sample-accurate automation, full parameter envelopes, and multi-channel routing.

### Apple Logic Pro
1. After placing `BRAUN_RB26.component` in `~/Library/Audio/Plug-Ins/Components/`, restart Logic Pro.
2. In an Audio or Instrument track inspector, select an Audio FX slot → **Audio Units → Braun → BRAUN RB-26 (Stereo)**.

### Bitwig Studio
1. Bitwig features native, sandboxed CLAP 1.0+ support.
2. The CLAP build provides per-voice parameter modulation, host transport tempo syncing, and sandboxed crash protection.

---

## 4. Architectural Host Features (v1.4.1 – v1.5.1)

### Power Switch & Standby Bypass
> [!IMPORTANT]
> **Power & Standby Modes (`power` parameter):**
>
> Native DAW/Standalone builds (`VST3`, `CLAP`, `AU`, `Standalone`) initialize **Active** (`power = true`) for immediate audio signal processing, while the zero-install Web Audio showcase initializes in **Standby** (`power = false`) to comply with browser autoplay policies.
>
> Engaging **Standby** cleanly flushes internal delay lines and enters transparent unity-gain dry bypass (ignoring stray MIDI Note-On triggers while honoring Note-Off/CC64), and triggering any onboard exciter button automatically wakes the processor.
>
> **To toggle the audio engine:**
> - Click the circular orange **POWER** switch in the top toolbar.
> - Or press the keyboard shortcut **`P`**.
> - In your DAW, the `power` parameter is fully automatable via APVTS (0.0 = Standby, 1.0 = Active).

### DAW Host Parameter Context Menus (`showNativeMenu`)
Starting in v1.4.2, right-clicking any rotary knob or label in Native UI mode triggers the DAW host's native context menu (`juce::AudioProcessorEditor::getHostContext()->getContextMenuForParameter()->showNativeMenu()`). This gives direct access to:
- Creating host automation lanes
- MIDI Learn & controller assignment
- Parameter modulation envelopes
- Host-level parameter reset and numeric entry

In Standalone mode, right-clicking falls back cleanly to the Dieter Rams popup menu.

### Non-Destructive UI Mode Switching
The top toolbar features a **UI: Web / Native** toggle button:
- **Web UI**: Full GPU-accelerated HTML5/Canvas rackmount interface with 22 rotary knobs, 2D vector pad, and CRT vector scope.
- **Native UI**: Ultra-low-overhead pure JUCE LookAndFeel interface with zero WebKit/WebView2 overhead.
- In v1.4.3+, UI switching is non-destructive: the underlying WebView2 component is retained in the background without tearing down the browser engine or corrupting Win32 host windows.
