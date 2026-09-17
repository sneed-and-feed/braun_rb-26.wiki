# DAW Installation & Host Setup Guide

The BRAUN RB-26 is distributed in multiple industry-standard formats across Windows, macOS, and Linux.

---

## 1. Distribution Packages

Precompiled release bundles are available on the **[GitHub Releases Page](https://github.com/sneed-and-feed/braun_rb-26/releases)**:
- **`BRAUN_RB26-vX.X.X-Windows-x64.zip`**: Complete distribution containing VST3, CLAP, Standalone desktop application (`.exe`), and Web showcase.
- **`BRAUN_RB26-vX.X.X-VST3-Windows-x64.zip`**: Lightweight standalone VST3 bundle for quick DAW drop-in.

---

## 2. Operating System Installation Directories

### Windows (x64)

#### VST3 Plugin
Extract `BRAUN_RB26.vst3` and copy it to the standard Windows 64-bit VST3 directory:
```
C:\Program Files\Common Files\VST3\
```
*PowerShell automated one-liner:*
```powershell
Copy-Item -Recurse "BRAUN_RB26.vst3" "C:\Program Files\Common Files\VST3\"
```

#### CLAP Plugin
Extract `BRAUN_RB26.clap` and copy it to the standard CLAP directory:
```
C:\Program Files\Common Files\CLAP\
```
*PowerShell automated one-liner:*
```powershell
Copy-Item "BRAUN_RB26.clap" "C:\Program Files\Common Files\CLAP\"
```

#### Standalone Application
Run `BRAUN_RB26.exe` directly from any folder. No installation or registry changes required. Supports ASIO, WASAPI, and DirectSound low-latency drivers.

---

### macOS (Apple Silicon & Intel Universal)

When building from source via CMake on macOS, universal binaries (`arm64` and `x86_64`) are generated:

#### Audio Unit (AU / AUv2)
Install to your user or system Components folder for Logic Pro, GarageBand, and AU hosts:
```bash
cp -R "BRAUN_RB26.component" ~/Library/Audio/Plug-Ins/Components/
```
*Verify AU registration:*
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
Launch `BRAUN_RB26.app` directly with native CoreAudio support.

---

### Linux (Ubuntu, Debian, Fedora, Arch)

When compiled on Linux, plugins conform to standard Linux desktop audio directories:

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
Run `./BRAUN_RB26` directly. Automatically interfaces with ALSA, JACK, and PipeWire audio servers.

---

## 3. Host-Specific Configuration & Tips

### Ableton Live
1. Go to **Preferences → Plug-Ins**.
2. Ensure **Use VST3 Plug-In System Folders** is turned **ON**.
3. Click **Rescan Plug-Ins**.
4. Drag `BRAUN RB-26` onto an Audio Track, Return Track (Send/Return bus), or Master Track.
5. **Tip**: When used on a Return bus, set **DRY/WET** to `100% WET` on Deck 06.

### FL Studio
1. Open **Options → Manage Plugins**.
2. In Plugin search paths, ensure `C:\Program Files\Common Files\VST3` and `C:\Program Files\Common Files\CLAP` are listed.
3. Click **Find installed plugins**.
4. In the Mixer, insert `BRAUN RB-26` on any FX insert slot.

### Cockos Reaper
1. Open **Preferences → VST** (or **Plug-ins → CLAP**).
2. Click **Re-scan**.
3. RB-26 supports sample-accurate automation, full parameter envelopes, and multi-channel routing.

### Apple Logic Pro
1. After copying `BRAUN_RB26.component` to `~/Library/Audio/Plug-Ins/Components/`, restart Logic Pro.
2. In an Audio or Instrument track inspector, click an Audio FX slot → **Audio Units → Braun → BRAUN RB-26 (Stereo)**.

### Bitwig Studio
1. Bitwig features native, sandboxed CLAP 1.0+ support.
2. The CLAP build provides per-voice parameter modulation, host transport tempo syncing, and sandboxed crash protection.

---

## 4. Crucial Safeguard: The Standby / Power Switch

> [!IMPORTANT]
> **Why does the plugin initialize in Standby mode (`power = false`) by default?**
>
> Algorithmic reverberators with infinite feedback networks, low-frequency modal matrices, and pitch diffusion can produce sudden audio bursts or standing wave feedback if initialized simultaneously while a DAW project is rapidly restoring 50+ tracks.
>
> In accordance with Dieter Rams' principle of deliberate user intentionality, the RB-26 boots with its audio processing engine in **Standby**.
>
> **To engage the audio engine:**
> - Click the circular orange **POWER** button in the top toolbar.
> - Or press the hotkey **`P`**.
> - In your DAW, the `power` parameter is automatable via APVTS (0.0 = Standby, 1.0 = Active) and maps to MIDI CC 14.
