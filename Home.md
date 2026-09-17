# BRAUN RB-26 · Master Studio Reverberator

> *"Weniger, aber besser" — Less, but better.*  
> — Dieter Rams

Welcome to the official **BRAUN RB-26** technical documentation and knowledge base.

The RB-26 is a research-grade algorithmic reverberator and spatial acoustic synthesizer designed strictly according to the functionalist principles of Dieter Rams and 1960s Braun industrial design. It ships as native **VST3**, **CLAP**, **AU/AUv3**, and **Standalone** plugin formats for **Windows**, **macOS** (Universal Apple Silicon & Intel), and **Linux**, compiled from a single real-time safe C++20 DSP core, alongside a zero-install **Web Audio API** showcase that runs client-side in any modern browser.

---

## Quick Navigation

| Document | Description |
|---|---|
| **[DAW Installation & Setup](DAW-Installation-and-Setup)** | Step-by-step setup for Windows, macOS, Linux, and major DAWs (Ableton, FL Studio, Reaper, Logic Pro, Bitwig). |
| **[Compiling from Source](Compiling-from-Source)** | Multi-platform CMake build guide, dependencies, Linux WebKitGTK packages, and test suite controls. |
| **[Acoustic Sound Design & Signal Flow](Acoustic-Sound-Design-and-Signal-Flow)** | Complete signal flow, 7-deck parameter architecture, 4 non-Euclidean manifolds, and CRT vector scope. |
| **[Preset Cookbook & Studio Recipes](Preset-Cookbook)** | Deep dive into the 10 curated factory presets, Harold Budd felt piano acoustics, and Eno twin drone soundscapes. |

---

## Architectural Pillars

```mermaid
graph TD
    IN["Audio Input (Stereo)"] --> D1["Deck 01: Pre-Delay & Trim"]
    D1 --> D2["Deck 02: Decoupled Low-End Matrix"]
    D2 -- "Low (< f_c)" --> M1["4-Line Modal Matrix & Punch Ducking"]
    D2 -- "High (> f_c)" --> D3["Deck 03 & 04: 8-Line FDN Tank & Pitch Diffusion"]
    M1 --> D6["Deck 06: Master Bus & CRT Scope"]
    D3 --> D6
    D5["Deck 05: 2D Vector Mod Pad"] --> D3
    D7["Deck 07: Onboard Acoustic Exciter"] --> D1
    D6 --> OUT["Master Reverb Output"]
```

### 1. 8-Line Feedback Delay Network (FDN)
The core reverberation tank uses 8 mutually-prime delay lines (1087 to 4507 samples at 48 kHz) governed by an orthogonal **Householder scattering matrix**:
$$H = I - \frac{2}{N}\mathbf{1}\mathbf{1}^T$$
This ensures maximum energy diffusion across all channels with zero phase clustering, coupled to frequency-dependent absorption filters and infinite freeze hold.

### 2. Four Non-Euclidean Spatial Manifolds
Beyond traditional rooms, halls, and plates, the RB-26 models four specialized mathematical geometries:
- **Poincaré Hyperbolic Cavity**: Negative spatial curvature $(\kappa < 0)$ with exponential reflection dissipation.
- **Whispering Gallery Caustic**: Circular acoustic focusing with edge caustics wrapping around the stereo horizon.
- **Anharmonic Spruce Soundboard**: 4th-order biharmonic plate $(\nabla^4)$ resonance formants.
- **Stockhausen Klangdom Sphere**: 3D spherical coordinate delay diffusion with golden-ratio LFO modulation.

### 3. Bidirectional Pitch Diffusion ("Shimmer" & "Dimmer")
Dual-tap delay pitch shifters with cubic Hermite interpolation allow simultaneous:
- **Shimmer** (+7st, +12st, +24st): Ascending celestial bloom.
- **Dimmer** (-2st, -7st, -12st): Sub-harmonic dark diffusion into deep foundational bass.
- **Shepard-Risset Spirals**: Continuous auditory illusions of endlessly ascending or descending acoustic reflections.

### 4. Decoupled 4th-Order Linkwitz-Riley Low-End Matrix
Unlike conventional reverbs where low frequencies cause muddy phase cancellation, the RB-26 splits incoming audio with a magnitude-complementary Linkwitz-Riley crossover ($f_c \in [60, 400]\text{ Hz}$):
- Lows are routed to an orthogonal modal matrix with Hadamard summing, transient punch ducking (attenuating low-end reverb during kick transients), and sub-bass elliptical mono collapsing below 120 Hz.
- Highs feed the dense diffusion network cleanly.

### 5. Onboard Acoustic Exciter & Harold Budd Physical Modeling
Deck 07 provides an onboard stimulus engine featuring a physically-modeled Harold Budd felt piano, single-sample Dirac measurement impulses, acoustic mallet impacts, and an 11-key playable chime strip with 12 modal chord voicings.

---

## Sibling Relationship to BRAUN AS-42

The RB-26 was designed as the direct hardware and aesthetic companion to the **[BRAUN AS-42 Ambient Synthesizer](https://github.com/sneed-and-feed/braun_as-42)** ([Live Demo](https://sneed-and-feed.github.io/)). Both instruments share identical Dieter Rams typography, panel surface tokens, CRT phosphor calibration, and functionalist ergonomics.
