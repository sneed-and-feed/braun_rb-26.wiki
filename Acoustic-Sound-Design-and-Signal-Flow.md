# Acoustic Sound Design & Signal-Flow Architecture

The BRAUN RB-26 synthesizes acoustic space across seven dedicated functional decks, mapping 24 automatable parameters to an authentic Dieter Rams 19" 2U rack enclosure.

---

## 1. Master Signal-Flow Diagram

```mermaid
graph TD
    subgraph D1["Deck 01: Input & Pre-Delay"]
        IN["Stereo Audio In"] --> TRIM["Input Trim (-18dB to +18dB)"]
        TRIM --> PREDELAY["Pre-Delay (0 to 500ms)"]
    end

    subgraph D2["Deck 02: Low-End Decoupled Matrix"]
        PREDELAY --> LR4["LR4 Crossover (60Hz to 400Hz)"]
        LR4 -- "Low Band (< f_c)" --> MODAL["4-Line Modal Matrix"]
        MODAL --> PUNCH["Transient Punch Ducking (-24dB)"]
        PUNCH --> SUBMONO["Sub-Bass Mono Side Filter (20Hz to 250Hz)"]
    end

    subgraph D3["Deck 03 & 04: Reverb Tank & Pitch Diffusion"]
        LR4 -- "High Band (> f_c)" --> EARLY["Early Reflections (12 Prime Taps)"]
        LR4 -- "High Band (> f_c)" --> FDN["8-Line FDN Tank & Manifold Geometry"]
        FDN --> PITCH["Bidirectional Pitch Shifter"]
        PITCH -- "Shimmer (+7/+12/+24st)" --> DECOUPLED_FB["Decoupled Pitch Return"]
        PITCH -- "Dimmer (-2/-7/-12st)" --> DECOUPLED_FB
        DECOUPLED_FB --> FDN
    end

    subgraph D5["Deck 05: Tail Modulation"]
        LFO["Golden-Ratio 8-Phase LFOs"] --> FDN
        VPAD["Deck 05 2D Vector Modulation Pad"] --> LFO
    end

    subgraph D7["Deck 07: Onboard Acoustic Exciter"]
        EXCITER["Felt Piano / Dirac Impulse / Mallet / Chimes"] --> PREDELAY
    end

    subgraph D6["Deck 06: Master Bus & Telemetry"]
        EARLY --> MIX["Early / Late Crossfade"]
        FDN --> MIX
        SUBMONO --> SUM["Master Wet Summing Bus"]
        MIX --> SUM
        SUM --> WIDTH["Stereo Width (M/S Decorrelation)"]
        WIDTH --> DRYWET["Dry / Wet Trigonometric Blend"]
        DRYWET --> TRIM_OUT["Output Trim (-24dB to +12dB)"]
        TRIM_OUT --> LIMITER["Hermite Limiter"]
        LIMITER --> CRT["4-Mode CRT Scope (WAVE/EDC/LISSAJOUS/FFT)"]
        LIMITER --> OUT["Stereo Master Output"]
    end
```

---

## 2. The Seven Signal-Flow Decks

### Deck 01: Input & Pre-Delay
- **INPUT TRIM** (`-18.0 dB` to `+18.0 dB`): Sets injection gain into the reverberator.
- **PRE-DELAY** (`0 ms` to `500 ms`): Real-time circular buffer delaying the onset of early reflections and the reverberation tank, preserving close vocal/instrument presence.

### Deck 02: Low-End Decoupled Matrix
- **CROSSOVER FREQ** (`60 Hz` to `400 Hz`): 4th-order Linkwitz-Riley magnitude-complementary filter splitting low frequency energy from the main diffusion network.
- **BASS PRESENCE** (`0.0` to `2.0`): Dialing in warmth and resonance of the low-frequency acoustic modal lines.
- **TRANSIENT PUNCH** (`0.0` to `1.0`): Engages an automatic envelope ducking follower. When high-energy transients (e.g., 808s or acoustic kick drums) enter, the low-end reverb gain ducks by up to `-24 dB` within 1 ms and gently recovers over 80 ms, completely eliminating muddy sub-bass clumping.
- **SUB MONO** (`20 Hz` to `250 Hz`): Elliptical highpass filter on the stereo side channel, collapsing all sub-bass reverberation strictly into mono below the cutoff for vinyl/club compatibility.

### Deck 03: Reverb Core
- **ROOM SIZE** (`1.0 m` to `50.0 m`): Stretches the prime delay line lengths across the 8-channel FDN.
- **RT60 DECAY** (`0.2 s` to `60.0 s`): Sets the time required for diffuse reverberation to dissipate by 60 dB.
- **HF DAMPING** (`500 Hz` to `20000 Hz`): One-pole absorption lowpass filters simulating acoustic wall absorption.
- **DIFFUSION** (`0.0` to `1.0`): Interpolates between independent delay lines and dense orthogonal Householder scattering.
- **FREEZE HOLD** (`OFF` / `ON`): Clamps loop feedback to exactly 1.0 and isolates the input, holding the current reverberant space indefinitely without clipping or volume runaway.

### Deck 04: Pitch Diffusion & Geometry
- **MANIFOLD SELECT**:
  1. *Poincaré Hyperbolic Cavity* ($\kappa < 0$): Airy function zeros and negative curvature dispersion.
  2. *Whispering Gallery Caustic*: Circular edge reflection focusing.
  3. *Anharmonic Spruce Soundboard*: Biharmonic plate modeling.
  4. *Stockhausen Klangdom Sphere*: 3D spatial vector diffusion.
- **SHIMMER** (`0.0` to `1.0`): Amount of pitch-shifted feedback recirculated into the tank (+7st fifth, +12st octave, +24st double octave).
- **DIMMER** (`0.0` to `1.0`): Amount of sub-harmonic pitch-shifted feedback recirculated into the tank (-2st, -7st, -12st sub-octave).
- **SHEPARD RATE** (`-2.0 Hz` to `+2.0 Hz`): Continuous ascending/descending Shepard-Risset pitch spiral rate.

### Deck 05: Tail Modulation
- **MOD RATE** (`0.05 Hz` to `5.0 Hz`): Modulation frequency of the golden-ratio 8-phase LFO array.
- **MOD DEPTH** (`0.0 ms` to `5.0 ms`): Fractional delay excursion depth, adding organic chorus and natural acoustic air flutter to the reverb tail.
- **2D VECTOR MODULATION PAD**:
  - Horizontal ($X$): Modulates Rate.
  - Vertical ($Y$): Modulates Depth.
  - Features circular boundary clamping ($r \le 1.0$), spring-back return, and tactile cursor physics.

### Deck 06: Master Bus & Telemetry
- **EARLY / LATE** (`0%` to `100%`): Equal-power crossfade between 12 prime early reflection taps and the diffuse FDN tank.
- **STEREO WIDTH** (`0%` [Mono] to `200%` [Hyper-Stereo]): Mid/Side decorrelation matrix.
- **DRY / WET** (`0%` to `100%`): Trigonometric equal-power master mix blend.
- **OUTPUT TRIM** (`-24.0 dB` to `+12.0 dB`): Master makeup gain.
- **CRT VECTOR SCOPE**:
  - **WAVE**: Edge-triggered time-domain oscilloscope with P1 green phosphor persistence.
  - **EDC**: Schroeder backwards-integrated Energy Decay Curve waterfall display.
  - **LISSAJOUS**: Stereo phase correlation beam (M/S vector goniometer).
  - **SPECTRUM**: 64-band logarithmic FFT spectrum analyzer normalized to $[-95\text{ dBFS}, -10\text{ dBFS}]$.

### Deck 07: Onboard Acoustic Exciter
- **FELT PIANO**: Harold Budd physical model: una corda felt hammer impact, 540 Hz spruce soundboard resonance, sympathetic string detuning ($\pm 0.15\text{ Hz}$), and mechanical felt damping on key release.
- **DIRAC IMPULSE**: Single-sample unit impulse for checking room impulse responses (IR).
- **ACOUSTIC MALLET**: Broadband hammer thud with 8 ms exponential decay.
- **BROADBAND BURST**: 2nd-order Butterworth filtered pink noise burst.
- **11-KEY CHIME STRIP**: Single-row playable chime keys mapped to QWERTY keyboard (`A` through `'`).
- **12 MODAL CHORD VOICINGS**: Keys `1` through `=` trigger rich modal clusters (Pavilion Sus, Plateaux Maj9, Deep Drone Fifth, etc.).
- **POISSON AMBIENT CLOCK**: Stochastic stimulus generator with adjustable EPM (events per minute).
