# Acoustic Sound Design & Signal-Flow Architecture

The BRAUN RB-26 synthesizes acoustic space across seven dedicated functional decks, mapping **29 automatable APVTS parameters** and **23 rotary knob containers** to an authentic Dieter Rams 19" 2U rack enclosure.

---

## 1. Master Signal-Flow Diagram

```mermaid
graph TD
    subgraph D1["Deck 01: Input, Pre-Delay & Diffusion"]
        IN["Stereo Audio In"] --> TRIM["Input Trim (-18dB to +18dB)"]
        TRIM --> PREDELAY["Pre-Delay Circular Buffer (0 to 500ms)"]
        PREDELAY --> DIFF1["Schroeder Allpass Input Diffusers"]
    end

    subgraph D2["Deck 02: Low-End Decoupled Matrix"]
        DIFF1 --> LR4["LR4 Crossover (60Hz to 400Hz)"]
        LR4 -- "Low Band (< f_c)" --> MODAL["4-Line Modal Cavity Matrix"]
        MODAL --> PUNCH["Transient Punch Ducking (-24dB Dynamic)"]
        PUNCH --> SUBMONO["Sub-Bass Elliptical Mono Filter (20Hz to 250Hz)"]
    end

    subgraph D34["Deck 03 & 04: FDN Reverb Tank & Pitch Diffusion"]
        LR4 -- "High Band (> f_c)" --> EARLY["Early Reflections (12 Prime Taps)"]
        LR4 -- "High Band (> f_c)" --> FDN["8-Line FDN Tank & Manifold Geometry"]
        FDN --> PITCH["Bidirectional Dual-Tap Pitch Shifter"]
        PITCH -- "Shimmer (+7 / +12 / +24 st)" --> PFEEDBACK["Decoupled Pitch Delay & Feedback"]
        PITCH -- "Dimmer (-2 / -7 / -12 st)" --> PFEEDBACK
        PFEEDBACK --> PBOOST["Pitch Booster Drive (0.0 to +18.0 dB)"]
        PBOOST --> HERMITE["2x Oversampled C¹ Hermite Soft Saturator"]
        PFEEDBACK --> FDN
        HERMITE --> LATE_SUM["Late Reverberation Summing Bus"]
        FDN --> LATE_SUM
    end

    subgraph D5["Deck 05: Tail Modulation"]
        LFO["Golden-Ratio 8-Phase Prime LFOs"] --> FDN
        VPAD["Deck 05 2D Vector Mod Pad (Latch Mode)"] --> LFO
    end

    subgraph D7["Deck 07: Onboard Acoustic Exciter"]
        EXCITER["Harold Budd Piano / Dirac / Mallet / Chimes / Noise"] --> PREDELAY
    end

    subgraph D6["Deck 06: Master Bus & Telemetry"]
        EARLY --> MIX["Early / Late Trigonometric Crossfade"]
        LATE_SUM --> MIX
        SUBMONO --> SUM["Master Wet Summing Bus (-3dB Headroom)"]
        MIX --> SUM
        SUM --> WIDTH["Stereo Width (M/S Decorrelation Matrix)"]
        WIDTH --> DRYWET["Dry / Wet Equal-Power Crossfade"]
        DRYWET --> TRIM_OUT["Master Output Trim (-24dB to +12dB)"]
        TRIM_OUT --> LIMITER["Hermite Master Limiter"]
        LIMITER --> CRT["4-Mode CRT Scope (Wave / EDC / Lissajous / Spectrum)"]
        LIMITER --> OUT["Stereo Master Output"]
    end
```

---

## 2. Detailed Deck Architecture & Controls

### Deck 01: Pre-Delay & Input Acoustics
- **INPUT TRIM** (`-18.0 dB` to `+18.0 dB`, default `0.0 dB`): Precision input attenuation and headroom calibration.
- **PRE-DELAY** (`0.0 ms` to `500.0 ms`, default `24.0 ms`): Real-time circular buffer delaying the onset of early reflections and the reverberation tank, preserving close vocal, drum, or instrument presence.
- **DIFFUSION DENSITY** (`0.0%` to `100.0%`, default `75.0%`): Cascaded Schroeder allpass diffusers smearing initial transients before injection into the main FDN tank, eliminating flutter echoes.

### Deck 02: Low-End Decoupled Matrix
- **LOW CROSSOVER FREQ** (`60.0 Hz` to `400.0 Hz`, default `180.0 Hz`): 4th-order Linkwitz-Riley magnitude-complementary crossover filter splitting low-frequency energy from the upper reverberant tank.
- **BASS RT60 MULTIPLIER** (`0.2x` to `4.0x`, default `1.0x`): Multiplies the reverberant decay time in the low-frequency modal cavity, allowing tight, punchy dry bass or massive subterranean blooming.
- **PUNCH DUCKING** (`0.0%` to `100.0%`, default `65.0%`): Engages an automatic envelope ducking follower. When high-energy low transients enter (e.g. 808 sub or kick drum), low-end reverb ducks by up to `-24 dB` within 1 ms and gently recovers over 80 ms, eliminating mud and phase cancellation.
- **SUB MONO FREQ** (`20.0 Hz` to `250.0 Hz`, default `120.0 Hz`): Elliptical highpass filter on the stereo side channel, collapsing all sub-bass reverberation strictly into mono below the cutoff for vinyl cutting and club sound system phase safety.

### Deck 03: High Tank Dynamics & Freeze Hold
- **ROOM SIZE** (`0.1` to `4.0`, default `1.0`): Scales delay lengths across the 8-channel Householder feedback delay network.
- **DECAY TIME (RT60)** (`0.2 s` to `30.0 s`, default `6.5 s`): Logarithmically calibrated time required for diffuse reverberation to dissipate by 60 dB.
- **HIGH DAMPING FREQ** (`1000 Hz` to `20000 Hz`, default `1800 Hz`): High-frequency air absorption lowpass damping filters inside the feedback loop.
- **FREEZE HOLD** (`OFF` / `ON`, default `OFF`):
  - Clamps feedback loop gain to unity and isolates the input, holding the reverberant sound indefinitely.
  - **v1.4.4 Live Input Excitation**: During freeze hold, the FDN input is gently attenuated to `0.08f` (-22 dB) rather than hard muted, allowing audition exciter chimes and live chords to swell into the frozen space.
  - **v1.4.4 Release Calibration & Pitch Quenching**: Preset decay released to 4.5s and feedback registers are dynamically quenched on the unfreeze edge, preventing old recirculating audio from re-pumping into the active tank.

### Deck 04: Pitch Diffusion & Geometry

Deck 04 houses the dual-tap bidirectional pitch-shifting engine and the **Pitch Booster** saturation drive:

```mermaid
graph LR
    TANK["FDN Tank Late Signal"] --> PS["Bidirectional Pitch Shifter"]
    PS --> PBUF["Decoupled Delay Buffer (20-500ms)"]
    PBUF --> PFB["Pitch Feedback Attenuator (0-95%)"]
    PFB --> TANK
    PBUF --> BOOST["Pitch Booster Gain (0 to +18 dB)"]
    BOOST --> WSHP["2x Oversampled C¹ Hermite Saturator"]
    WSHP --> LATEMIX["Late Mix Summing Bus"]
```

#### Pitch Booster Rotary Knob (`pitch_boost` / `pitchBoost`, `knob-pitch-boost`)
- **Location**: Deck 04 bottom knob row, positioned alongside `knob-shim-dim-blend` and `knob-pitch-regen`.
- **Value Range**: `0.0 dB` to `+18.0 dB` (default: `0.0 dB`, step `0.1 dB`, continuous rotary knob).
- **DSP Implementation**:
  Located directly on the pitch return bus before summing into the late reverberation mix (`lateMixGain`). It applies a linear gain boost followed by an oversampled (2x) $C^1$ cubic Hermite soft saturator waveshaper.
  
  For knee $k = 0.72$ and ceiling $M = 1.05$:

```math
u = \frac{\lvert x \rvert - k}{M - k}
```

```math
f(x) = \begin{cases} x & \text{if } \lvert x \rvert \le k \\ \mathrm{sgn}(x)\left[k + (M - k)\cdot u\left(1 + u(1 - u)\right)\right] & \text{if } k < \lvert x \rvert < M \\ \mathrm{sgn}(x)\cdot M & \text{if } \lvert x \rvert \ge M \end{cases}
```

- **Acoustic Characteristics**:
  At `0.0 dB`, the pitch return bus passes with bit-transparent linearity. Increasing the Pitch Booster pushes shimmer upper octaves or dimmer sub-octaves into warm, analog-modeled tape and tube overdrive. Odd and even harmonic formants bloom in the reverb tail while the $C^1$-continuous boundary knee guarantees zero harsh digital clipping, zero intermodulation distortion, and zero discontinuous derivative artifacts.

#### Shimmer & Dimmer Controls
- **SHIMMER SEND** (`0.0%` to `100.0%`, default `40.0%`): Upward pitch-shifted feedback injection into the tank.
- **DIMMER SEND** (`0.0%` to `100.0%`, default `35.0%`): Downward sub-harmonic pitch-shifted feedback injection into the tank.
- **SHIMMER INTERVAL** (`+7 st`, `+12 st`, `+24 st`, default `+12 st` [Octave]): Selector for upward pitch transposition.
- **DIMMER INTERVAL** (`-2 st`, `-7 st`, `-12 st`, default `-12 st` [Sub-Octave]): Selector for downward pitch transposition.
- **PITCH BLEND** (`-1.0` to `+1.0`, default `0.0`): Macro balance between Dimmer (-1.0) and Shimmer (+1.0).
- **PITCH FEEDBACK** (`0.0%` to `95.0%`, default `45.0%`): Recirculation gain around the decoupled pitch delay loop.
- **PITCH DELAY** (`20.0 ms` to `500.0 ms`, default `150.0 ms`): Independent temporal offset separating pitch-shifted reflections from the dry signal.

### Deck 05: Tail Modulation & Vector Pad
- **TAIL MOD RATE** (`0.05 Hz` to `5.0 Hz`, default `0.65 Hz`): Modulation frequency of the golden-ratio 8-phase LFO array.
- **TAIL MOD DEPTH** (`0.0 ms` to `5.0 ms`, default `2.25 ms`): Excursion depth for delay line length modulation, creating lush tape-style chorusing.
- **TAIL BLOOM ATTACK** (`20.0 ms` to `300.0 ms`, default `85.0 ms`): Attack envelope delaying onset of tail modulation to preserve transient clarity.
- **2D VECTOR MODULATION TOUCHPAD**:
  - Horizontal ($X$): Modulates Tail Mod Rate ($0.05\text{ Hz} \to 5.0\text{ Hz}$).
  - Vertical ($Y$): Modulates Tail Mod Depth ($0.0\text{ ms} \to 5.0\text{ ms}$).
  - **Latch Mode**: Enabled by default since v1.4.0, allowing coordinates to hold on finger release. Pressing the Latch toggle enables spring-back physics to center.

### Deck 06: Master Bus & Telemetry
- **EARLY / LATE MIX** (`0.0%` to `100.0%`, default `50.0%`): Equal-power trigonometric crossfade between 12 prime early reflection taps and the diffuse FDN tank.
- **STEREO WIDTH** (`0.0%` to `200.0%`, default `100.0%`): Mid/Side decorrelation matrix from mono sum ($0\%$) to hyper-wide side expansion ($200\%$).
- **DRY / WET MIX** (`0.0%` to `100.0%`, default `40.0%`): Equal-power master mix blend.
- **OUTPUT TRIM** (`-24.0 dB` to `+12.0 dB`, default `0.0 dB`): Master makeup gain.
- **MASTER LIMITER** (`OFF` / `ON`, default `ON`): Hermite soft-knee ceiling limiter at $-0.1\text{ dBFS}$.
- **CRT VECTOR MONITOR**:
  - **WAVE**: Oscilloscope with phosphor decay.
  - **EDC**: Schroeder backwards-integrated Energy Decay Curve waterfall display.
  - **LISSAJOUS**: Stereo phase correlation beam (M/S vector goniometer).
  - **SPECTRUM**: 64-band logarithmic FFT spectrum analyzer.

### Deck 07: Onboard Acoustic Exciter
- **FELT PIANO**: Harold Budd physical model: una corda felt hammer impact, 540 Hz spruce soundboard resonance, sympathetic string detuning ($\pm 0.15\text{ Hz}$), and mechanical felt damping on key release.
- **DIRAC IMPULSE**: Single-sample unit impulse for checking room impulse responses.
- **ACOUSTIC MALLET**: Broadband hammer thud with 8 ms exponential decay.
- **BROADBAND BURST**: 2nd-order Butterworth filtered pink noise burst.
- **11-KEY CHIME STRIP**: Single-row playable chime keys mapped to QWERTY keyboard (`A` through `'`).
- **12 MODAL CHORD VOICINGS**: Keys `1` through `=` trigger rich modal clusters.
- **POISSON AMBIENT CLOCK**: Stochastic stimulus generator with adjustable events per minute.

---

## 3. The 23 Physical Rotary Knob Containers

The RB-26 hardware panel organizes its 23 rotary knobs across six active decks:

| Deck # | Deck Title | Knobs Count | Knob Container Element IDs |
|---|---|---|---|
| **01** | Pre-Delay & Acoustics | 3 | `knob-predelay`, `knob-diffusion`, `knob-input-trim` |
| **02** | Low Tank & Modal Cavity | 4 | `knob-low-crossover`, `knob-damping-low`, `knob-low-punch`, `knob-mono-bass` |
| **03** | High Tank Dynamics & Freeze | 3 | `knob-rt60-decay`, `knob-room-size`, `knob-damping-high` |
| **04** | Pitch Diffusion & Booster | 6 | `knob-shimmer-send`, `knob-dimmer-send`, `knob-shim-dim-blend`, `knob-pitch-regen`, `knob-pitch-delay`, `knob-pitch-boost` |
| **05** | Tail Modulation | 3 | `knob-tail-mod-rate`, `knob-tail-mod-depth`, `knob-tail-bloom` |
| **06** | Master Bus & Output | 4 | `knob-stereo-width`, `knob-early-late-mix`, `knob-dry-wet-mix`, `knob-output-trim` |
| **Total** | **All Active Decks** | **23** | **23 Rotary Knobs** *(plus switches, buttons, and vector pad)* |

---

## 4. Comprehensive 29-Parameter APVTS Table

The table below lists all **29 automatable APVTS parameters** defined in `source/plugin/Parameters.h` under `getParameterMetadataTable()`:

| # | Deck | APVTS ID | Web ID | Parameter Name | Min | Max | Default | Unit | Description |
|---|---|---|---|---|---|---|---|---|---|
| **1** | Deck 01 | `input_trim_db` | `inputTrimDb` | Input Trim | -18.0 | +18.0 | 0.0 | dB | Input attenuation and headroom calibration |
| **2** | Deck 01 | `pre_delay_ms` | `preDelayMs` | Pre-Delay | 0.0 | 500.0 | 24.0 | ms | Acoustic pre-delay buffer before reflections |
| **3** | Deck 01 | `diffusion_density` | `diffusionDensity` | Diffusion Density | 0.0 | 1.0 | 0.75 | % | Initial allpass input diffusion density |
| **4** | Deck 02 | `low_crossover_hz` | `lowCrossoverHz` | Low Crossover Freq | 60.0 | 400.0 | 180.0 | Hz | Linkwitz-Riley 4th-order modal crossover |
| **5** | Deck 02 | `bass_rt60_mult` | `bassRt60Mult` | Bass RT60 Multiplier | 0.2 | 4.0 | 1.0 | x | Modal cavity low-frequency decay scaling |
| **6** | Deck 02 | `punch_ducking` | `punchDucking` | Punch Ducking | 0.0 | 1.0 | 0.65 | % | Kick/transient low-end reverb ducking |
| **7** | Deck 02 | `sub_mono_hz` | `subMonoHz` | Sub Mono Freq | 20.0 | 250.0 | 120.0 | Hz | Elliptical side-channel mono collapse cutoff |
| **8** | Deck 03 | `room_size` | `roomSize` | Room Size | 0.1 | 4.0 | 1.0 | - | Geometric delay length scaling factor |
| **9** | Deck 03 | `decay_rt60_sec` | `decayRt60Sec` | Decay Time (RT60) | 0.2 | 30.0 | 6.5 | s | Mid-band reverberation decay time (T60) |
| **10** | Deck 03 | `high_damping_hz` | `highDampingHz` | High Damping Freq | 1000.0 | 20000.0 | 1800.0 | Hz | High-frequency acoustic air absorption cutoff |
| **11** | Deck 03 | `manifold_type` | `manifoldType` | Acoustic Manifold | 0 | 3 | 0 | Choice | 4-way non-Euclidean manifold topology |
| **12** | Deck 03 | `freeze_hold` | `freezeHold` | Freeze Hold | 0.0 | 1.0 | 0.0 | Bool | Infinite reverberation hold switch |
| **13** | Deck 04 | `shimmer_send` | `shimmerSend` | Shimmer Send | 0.0 | 1.0 | 0.40 | % | Upward pitch-shifted reflection injection |
| **14** | Deck 04 | `dimmer_send` | `dimmerSend` | Dimmer Send | 0.0 | 1.0 | 0.35 | % | Downward sub-harmonic reflection injection |
| **15** | Deck 04 | `shimmer_interval` | `shimmerInterval` | Shimmer Pitch Interval | 0 | 2 | 1 (+12st) | Choice | Shimmer interval (+7st, +12st, +24st) |
| **16** | Deck 04 | `dimmer_interval` | `dimmerInterval` | Dimmer Pitch Interval | 0 | 2 | 2 (-12st) | Choice | Dimmer interval (-2st, -7st, -12st) |
| **17** | Deck 04 | `pitch_blend` | `pitchBlend` | Pitch Blend (Dim/Shim) | -1.0 | +1.0 | 0.0 | - | Balance macro between Dimmer and Shimmer |
| **18** | Deck 04 | `pitch_feedback` | `pitchFeedback` | Pitch Feedback | 0.0 | 0.95 | 0.45 | % | Recirculation gain for pitch feedback loop |
| **19** | Deck 04 | `pitch_delay_ms` | `pitchDelayMs` | Pitch Delay | 20.0 | 500.0 | 150.0 | ms | Decoupled pitch delay buffer offset |
| **20** | Deck 04 | `pitch_boost` | `pitchBoost` | Pitch Booster | 0.0 | 18.0 | 0.0 | dB | Pitch return overdrive with Hermite saturation |
| **21** | Deck 04 | `pitch_warp` | `pitchWarp` | Pitch Warp Mode | 0.0 | 1.0 | 0.0 | Bool | Supercritical unbounded feedback & tape flutter |
| **22** | Deck 05 | `tail_mod_rate_hz` | `tailModRateHz` | Tail Mod Rate | 0.05 | 5.0 | 0.65 | Hz | Golden-ratio LFO tail modulation rate |
| **23** | Deck 05 | `tail_mod_depth_ms` | `tailModDepthMs` | Tail Mod Depth | 0.0 | 5.0 | 2.25 | ms | Delay excursion depth for tail chorus |
| **24** | Deck 05 | `tail_bloom_ms` | `tailBloomMs` | Tail Bloom Attack | 20.0 | 300.0 | 85.0 | ms | Attack delay preserving transient clarity |
| **25** | Deck 06 | `early_late_mix` | `earlyLateMix` | Early / Late Mix | 0.0 | 1.0 | 0.50 | % | Balance between early reflections and tank |
| **26** | Deck 06 | `stereo_width` | `stereoWidth` | Stereo Width | 0.0 | 2.0 | 1.0 | % | Mid/Side spatial decorrelation width |
| **27** | Deck 06 | `dry_wet_mix` | `dryWetMix` | Dry / Wet Mix | 0.0 | 1.0 | 0.40 | % | Equal-power master mix blend |
| **28** | Deck 06 | `output_trim_db` | `outputTrimDb` | Output Trim | -24.0 | +12.0 | 0.0 | dB | Master output makeup gain |
| **29** | Deck 06 | `limiter_enable` | `limiterEnable` | Master Limiter | 0.0 | 1.0 | 1.0 | Bool | Hermite soft limiter on master output |
