# BRAUN RB-26 · Master Studio Reverberator

[![Verification: 100% PASS](https://img.shields.io/badge/Verification-100%25%20PASS%20(395%2F395)-24FF6A?style=for-the-badge&logo=checkmarx)](https://github.com/sneed-and-feed/braun_rb-26/blob/main/VERIFICATION_CHECKLIST.md)
[![Version: 1.5.1](https://img.shields.io/badge/Version-1.5.1-EE592B?style=for-the-badge)](https://github.com/sneed-and-feed/braun_rb-26/releases/tag/v1.5.1)
[![Windows VST3 & CLAP](https://img.shields.io/badge/Windows-VST3%20%7C%20CLAP%20%7C%20Standalone-blue?style=for-the-badge&logo=windows)](https://github.com/sneed-and-feed/braun_rb-26/releases/download/v1.5.1/BRAUN_RB26-v1.5.1-Windows-x64.zip)
[![macOS AU & VST3](https://img.shields.io/badge/macOS-AU%20%7C%20VST3%20%7C%20CLAP%20%7C%20Standalone-white?style=for-the-badge&logo=apple)](https://github.com/sneed-and-feed/braun_rb-26/releases/download/v1.5.1/BRAUN_RB26-v1.5.1-macOS-Universal.zip)
[![Web Audio API](https://img.shields.io/badge/Web%20Audio-100%25%20Client--Side-4A4A4A?style=for-the-badge)](https://sneed-and-feed.github.io/)

> *"Weniger, aber besser" — Less, but better.*  
> — Dieter Rams

Welcome to the official **BRAUN RB-26** technical documentation and knowledge base.

The RB-26 is a research-grade algorithmic reverberator and spatial acoustic synthesizer designed strictly according to the functionalist principles of Dieter Rams and 1960s Braun industrial design. It ships as native **VST3**, **CLAP**, **AU/AUv3**, and **Standalone** plugin formats for **Windows**, **macOS** (Universal Apple Silicon & Intel), and **Linux**, compiled from a single real-time safe C++20 DSP core, alongside a zero-install **Web Audio API** showcase running client-side in any modern browser.

The RB-26 interface provides **29 automatable APVTS parameters** mapped across **23 rotary knob containers**, tactile rocker switches, interactive vector modulation, and a 4-mode CRT vector scope across 7 functional decks.

---

## Quick Navigation

| Document | Description |
|---|---|
| **[DAW Installation & Setup](DAW-Installation-and-Setup)** | Step-by-step setup for Windows, macOS, Linux, and major DAWs (Ableton, FL Studio, Reaper, Logic Pro, Bitwig). |
| **[Compiling from Source](Compiling-from-Source)** | Multi-platform CMake build guide, dependencies, Linux WebKitGTK packages, and test suite controls. |
| **[Acoustic Sound Design & Signal Flow](Acoustic-Sound-Design-and-Signal-Flow)** | Complete signal flow, 29 APVTS parameters, Deck 04 Pitch Booster drive, 4 non-Euclidean manifolds, and CRT vector scope. |
| **[Preset Cookbook & Studio Recipes](Preset-Cookbook)** | Deep dive into the 15 curated factory presets, Harold Budd felt piano acoustics, Pitch Booster overdrive recipes, and AS-42 pairings. |

---

## Architectural Pillars

```mermaid
graph TD
    IN["Audio Input (Stereo)"] --> D1["Deck 01: Pre-Delay, Diffusion & Trim"]
    D1 --> D2["Deck 02: Decoupled Low-End Matrix"]
    D2 -- "Low (< f_c)" --> M1["4-Line Modal Matrix & Punch Ducking"]
    D2 -- "High (> f_c)" --> D3["Deck 03: 8-Line FDN Reverb Tank & Freeze"]
    D3 --> D4["Deck 04: Pitch Shifter (+12st / -12st)"]
    D4 --> PBOOST["Deck 04: Pitch Booster Drive & Hermite Saturation"]
    PBOOST --> LATE_SUM["Late Reverberation Summing Bus"]
    D3 --> LATE_SUM
    LATE_SUM --> D6["Deck 06: Master Bus, Width & CRT Scope"]
    M1 --> D6
    D5["Deck 05: 2D Vector Mod Pad (Latch Mode)"] --> D3
    D7["Deck 07: Onboard Acoustic Exciter & Harold Budd Piano"] --> D1
    D6 --> OUT["Master Reverb Output"]
```

### 1. 8-Line Feedback Delay Network (FDN)
The core reverberation tank uses 8 mutually-prime delay lines (1087 to 4507 samples at 48 kHz) governed by an orthogonal **Householder scattering matrix**:

```math
H = I - \frac{2}{N}\mathbf{1}\mathbf{1}^T
```

This ensures maximum energy diffusion across all channels with zero phase clustering, coupled to frequency-dependent absorption filters and calibrated infinite freeze hold.

### 2. Four Non-Euclidean Spatial Manifolds
Beyond traditional rooms, halls, and plates, the RB-26 models four specialized mathematical geometries:
- **Poincaré Hyperbolic Cavity**: Negative spatial curvature ($\kappa < 0$) with exponential reflection dissipation.
- **Whispering Gallery Caustic**: Circular acoustic focusing with edge caustics wrapping around the stereo horizon.
- **Anharmonic Spruce Soundboard**: 4th-order biharmonic plate ($\nabla^4$) resonance formants.
- **Stockhausen Klangdom Sphere**: 3D spherical coordinate delay diffusion with golden-ratio LFO modulation.

### 3. Bidirectional Pitch Diffusion with Pitch Booster Overdrive
Dual-tap delay pitch shifters with cubic Hermite interpolation allow simultaneous:
- **Shimmer** (+7st, +12st, +24st): Ascending celestial bloom.
- **Dimmer** (-2st, -7st, -12st): Sub-harmonic dark diffusion into deep foundational bass.
- **Pitch Booster Drive Stage** (`0.0 dB` to `+18.0 dB`): Placed on the pitch return bus before summing into the late mix (`lateMixGain`). It applies a dedicated linear gain boost followed by an oversampled (2x) $C^1$ cubic Hermite soft saturator waveshaper. This allows pushing shimmer and dimmer reflections into warm, harmonically saturated analog overdrive without digital clipping or harshness.
- **Shepard-Risset Spirals**: Continuous auditory illusions of endlessly ascending or descending acoustic reflections.

### 4. Decoupled 4th-Order Linkwitz-Riley Low-End Matrix
Unlike conventional reverbs where low frequencies cause muddy phase cancellation, the RB-26 splits incoming audio with a magnitude-complementary Linkwitz-Riley crossover ($f_c \in [60, 400]\text{ Hz}$):
- Lows are routed to an orthogonal modal matrix with Hadamard summing, transient punch ducking (attenuating low-end reverb during kick transients), and sub-bass elliptical mono collapsing below 120 Hz.
- Highs feed the dense diffusion network cleanly.

### 5. Onboard Acoustic Exciter & Harold Budd Physical Modeling
Deck 07 provides an onboard stimulus engine featuring a physically-modeled Harold Budd felt piano, single-sample Dirac measurement impulses, acoustic mallet impacts, filtered noise bursts, and an 11-key playable chime strip with 12 modal chord voicings.

---

## Recent Releases & Architectural Changelog (up to v1.5.1)

The RB-26 codebase is continuously hardened against real-world production environments and DAW host edge cases:

- **v1.5.1 (Windows Standalone Dual-Clock ASRC, VB-Cable Passthrough Stability & Sleep/Wake Recovery)**:
  - **Lock-Free 4-Point Hermite ASRC Duplex Bridge**: Isolates separate-clock Windows capture (e.g. VB-Cable virtual cable) and hardware render endpoints onto independent threads bridged by an overdamped PI-locked elastic ring buffer, eliminating long-uptime clock-drift packet drops and `zeromem` clicks even in Standby passthrough.
  - **S3/S0 Modern Standby Sleep/Wake & Invalidated Endpoint Recovery**: Cleanly closes WASAPI/DirectSound streams on suspend and restores preserved multi-device setups across `D3 -> D0` codec wake transitions, while guarding against `AUDCLNT_E_DEVICE_INVALIDATED` callback storms, Windows EcoQoS background power throttling, and minimized WebView2 IPC backlogs.

- **v1.5.0 (192 kHz Buffer Architecture, Shepard Shimmer Fix & Lifecycle Synchronization)**:
  - **Shepard-Risset Barber-Pole Shimmer Fix**: Restored signed delay-slope phase velocity `(1.0f - rm) / mWindowSamples` across L/R voices so upward `BarberShimmer` voices ($r_m > 1$) genuinely shift upward with $C^1$ continuity across unison, and calibrated internal `ShepardPitchSpiral` depth to linear `1.0f` inside `PitchShifter`.
  - **192 kHz Non-Truncation & Idle Gate Protection**: Expanded pre-delay and pitch-delay ring buffers to $262{,}144$ samples ($2^{18}$), dual-tap/spiral pitch windows to $131{,}072$ samples ($2^{17}$), and Dimmer circulation delay to $65{,}536$ samples ($2^{16}$); extended the idle silence gate to cover sample-rate-scaled late Early Reflections and stereo-offset pitch delays.
  - **Thread-Safe Lifecycle & IPC Synchronization**: Made `setPower()` idempotent to preserve live reverb tails, eliminated cross-thread `reset()` data races via audio-thread-deferred FIFO flushes, isolated Standby from ghost MIDI Note-On triggers while preserving auto-wake exciter impulses, suppressed WebView `setPower` IPC echo loops, and unified Web Audio 4-manifold FDN primes and `tail_mod_depth_ms` (`[0, 5.0] ms`) scaling.

- **v1.4.4 (Freeze Decay Release Calibration & UI Toggle Synchronization)**:
  - **Acoustic Release Calibration**: Recalibrated preset `INFINITE_ETHEREAL_FREEZE` to `decayRt60Sec = 4.5s` and `pitchFeedback = 0.25` so toggling freeze off audibly and cleanly releases within 2 to 4.5 seconds instead of lingering indefinitely.
  - **Freeze Tank Input Excitation**: Raised FDN input smoother during freeze hold to `0.08f` (-22 dB), enabling live chords, chimes, and exciter impulses to swell into the frozen reverb tank.
  - **Pitch Loop Quenching on Unfreeze**: Cleared residual delayed pitch feedback buffers (`mPitchDelayBuffer` and `mLastPitchFb`) upon disengaging freeze, quenching old recirculating audio from re-pumping into the tank.
  - **UI Synchronization**: Enforced strict `dataset.state` binding and immediate dual-identifier IPC dispatch (`freezeHold` and `freeze_hold`) to keep APVTS parameters and GUI elements synchronized.

- **v1.4.3 (Win32 Window Stability & Non-Destructive WebComponent Lifecycle)**:
  - **Win32 Window Integrity**: Eliminated invasive `EnumChildWindows` and `SetWindowLongPtr` style mutations (`WS_CLIPCHILDREN`), resolving window compositing breakage in FL Studio and Ableton Live.
  - **Non-Destructive Web Browser Lifecycle**: Preserved `webComponent` as an attached child during UI transitions, avoiding tearing down JUCE 8 WebView2 peer connections.
  - **Idempotent Mode Switching & Debouncing**: Hardened IPC handlers and added pointer debouncing to prevent UI mode race conditions.

- **v1.4.2 (Runtime Native UI Occlusion Fix & Host Context Menus)**:
  - **Native UI Bounds Management**: Collapsed `webComponent` bounds to `(0, 0, 0, 0)` when entering Native mode to eliminate Direct2D/WebView2 canvas occlusion.
  - **Host Context Menu (`showNativeMenu`)**: Right-clicking any parameter knob in Native UI mode triggers the DAW host's native parameter context menu for automation lane creation, MIDI learn, and modulation envelope routing.

- **v1.4.1 (Power Standby Default & DAW Context Menu Parity)**:
  - **Standby Power Default**: Plugin initializes in Standby mode (`power = false`, toggleable via top-bar orange button or hotkey `P`), protecting studio monitors and listening setups on project restoration.
  - **DAW Host Automation Parity**: Integrated `getHostContext()->getContextMenuForParameter()` for seamless DAW host integration.

- **v1.4.0 (Pitch Booster Rotary Knob, Vector Pad Latch Default & Diffusion Calibration)**:
  - **Pitch Booster Knob**: Introduced the 22nd rotary knob container (`pitch_boost`, 0 to +18 dB) on Deck 04 with oversampled (2x) $C^1$ cubic Hermite soft saturation.
  - **Vector Modulation Pad Latch Mode**: Enabled Latch mode by default on the Deck 05 touchpad for hands-free expressive modulation.
  - **Diffusion Calibration**: Calibrated input diffusers and implemented Web Audio Schroeder allpass diffusers for perfect parity between C++ and web engines.

---

## Sibling Relationship to BRAUN AS-42

The RB-26 was designed as the direct hardware and aesthetic companion to the **[BRAUN AS-42 Ambient Synthesizer](https://github.com/sneed-and-feed/braun_as-42)** ([Live Demo](https://sneed-and-feed.github.io/)). Both instruments share identical Dieter Rams typography, panel surface tokens, CRT phosphor calibration, and functionalist ergonomics.
