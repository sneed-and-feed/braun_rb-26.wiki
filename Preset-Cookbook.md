# Preset Cookbook & Studio Recipes

The BRAUN RB-26 ships with 15 factory presets engineered to demonstrate the acoustic and musical range of its spatial manifolds, low-end matrix, bidirectional pitch shifters, Warp mode, and the **Deck 04 Pitch Booster** saturation stage.

---

## 1. The 15 Curated Factory Presets

The 15 factory presets are identical across native C++ plugin targets (VST3, CLAP, AU, Standalone) and the client-side Web Audio engine:

| # | Preset Name | Category | RT60 | Pitch Architecture | Primary Application |
|---|---|---|---|---|---|
| **1** | **CALIBRATED DEFAULT** | Studio General | `6.5 s` | Moderate Shimmer (`+12st`), Mild Dimmer | Universal balanced studio baseline; pristine vocals, lead synths, and acoustic guitars. |
| **2** | **AMBIENT_GUITAR_CLOUD** | Ambient / Guitar | `9.5 s` | Shimmer (`+12st`), Dimmer (`-12st`) | Expansive ambient guitar bloom with wide stereo spread (`140%`) and smooth high damping. |
| **3** | **AS42_SHIMMER_COMPANION** | Vintage Shimmer | `8.5 s` | +12st Shimmer, Tail Mod (`0.65 Hz`) | Warm vintage tape-modulated plate tuned specifically as companion for the BRAUN AS-42. |
| **4** | **SOFT_FELT_ACOUSTIC_HALL** | Acoustic / Piano | `4.8 s` | Subtle Shimmer, Gentle Regen | Warm, intimate wooden hall tuned for felt piano and chamber strings with organic damping. |
| **5** | **GERMAN_PLATE_140** | Vintage Plate | `3.8 s` | Shimmer (`+12st`), High Diffusion (`92%`) | High-density EMT-style steel plate emulation with fast onset diffusion and shimmering top-end dispersion. |
| **6** | **CATHEDRAL_DIFFUSION** | Hall / Cathedral | `18.0 s` | Pristine Shimmer, Long Bloom (`140 ms`) | Massive acoustic cathedral with floating high-frequency bloom and wide stereo panorama (`160%`). |
| **7** | **ETHEREAL_SYNTH_PAD** | Synthesizer | `10.5 s` | Balanced Shimmer (`55%`) & Dimmer (`40%`) | Lush tail engineered for polyphonic pads and brass, preventing mid-range clutter. |
| **8** | **BLOOM_SHIMMER_VOID** | Ambient / Shimmer | `14.0 s` | Cascading Shimmer (`60%`), Long Bloom (`160 ms`) | Boundless ambient void where octave reflections bloom gently behind melodic phrases. |
| **9** | **INFINITE_ETHEREAL_FREEZE** | Freeze / Sustained | `4.5 s` | Freeze Hold Enabled, Recalibrated Release | Lossless infinite sustaining texture; releases cleanly over 4.5s upon unfreeze without runaway feedback. |
| **10** | **SUB_BASS_PRESERVER** | Studio Bass Mix | `4.5 s` | Punch Ducking (`85%`), Sub Mono (`150 Hz`) | Decoupled low-end preservation isolating kick/sub fundamentals while adding three-dimensional space. |
| **11** | **WARP_CELESTIAL_OVERDRIVE** | Unbounded / Warp | `12.0 s` | Warp Mode, `+12st` Shimmer, `+6 dB` Boost | Supercritical octave shimmer pushed past unity feedback through Hermite soft saturation. |
| **12** | **HAUNTED_TAPE_BEATING** | Unbounded / Warp | `8.0 s` | Warp Mode, `+7st / -7st` Fifths | Deep analog tape flutter with microtonal pitch beating and dark recursive feedback loops. |
| **13** | **SUB_TRITONE_ABYSS** | Unbounded / Warp | `15.0 s` | Warp Mode, `+7st / -12st` Abyss | Sub-octave gravitational pull sinking into saturated low-end resonance with wide dispersion. |
| **14** | **METALLIC_COMB_DISINTEGRATION** | Unbounded / Warp | `6.0 s` | Warp Mode, `28 ms` Pitch Delay | Ultra-dense short delay flutter disintegrating into saturated metallic ringing and sidebands. |
| **15** | **INFINITE_WARP_SINGULARITY** | Unbounded / Warp | `25.0 s` | Warp Mode, `95%` Regen, `+10 dB` Boost | Self-oscillating Klangdom shimmer sphere contained by $C^1$ Hermite boundary saturation. |

---

## 2. Dialing in the Pitch Booster Knob

The **PITCH BOOSTER** rotary knob (`pitch_boost`, located on Deck 04) drives the decoupled pitch return bus into an oversampled (2x) $C^1$ cubic Hermite soft saturator waveshaper. Rather than relying on external overdrive plugins, the RB-26 generates analog warmth directly inside the reverberation tail.

```mermaid
graph LR
    SUB_PITCH["Pitch Shifter Output"] --> BOOST_KNOB["Pitch Booster Knob (0.0 to +18.0 dB)"]
    BOOST_KNOB --> HERMITE_SAT["C¹ Cubic Hermite Waveshaper"]
    HERMITE_SAT --> WARM_TAIL["Warm Saturated Reverb Tail"]
```

### Technique 1: Saturated Shimmer Halo (+6.0 dB to +12.0 dB)
- **Goal**: In modern ambient and cinematic scoring, clean pitch-shifted shimmer often sounds too glassy or digitally sharp.
- **Settings**:
  - `shimmer_send`: `50%` to `65%` (`+12 st` Octave).
  - `pitch_feedback`: `40%` to `50%`.
  - `pitch_boost`: Turn from `0.0 dB` up to `+8.5 dB`.
- **Acoustic Result**: As the pitch reflections exceed the Hermite saturation knee ($k = 0.72$), the peaks are smoothly compressed into analog tape-style odd harmonics. The shimmer wraps around the dry source as a velvety golden halo rather than piercing upper frequencies.

### Technique 2: Gritty Abyssal Sub-Harmonic Drone (+9.0 dB to +16.0 dB)
- **Goal**: Transform clean synthesizers or electric guitars into subterranean, doom-laden tectonic soundscapes.
- **Settings**:
  - `shimmer_send`: `0%` (off).
  - `dimmer_send`: `60%` (`-12 st` Sub-Octave).
  - `pitch_blend`: `-1.0` (100% Dimmer).
  - `pitch_feedback`: `55%`.
  - `pitch_boost`: Advance to `+12.0 dB` or `+15.0 dB`.
  - `sub_mono_hz`: `140 Hz` (keeps sub-bass strictly in mono).
- **Acoustic Result**: The sub-octave reflections overdrive into a warm, roaring harmonic growl reminiscent of vintage analog consoles pushed into the red, while the master limiter protects your DAW master bus.

### Technique 3: Lo-Fi Vintage Tape Drift (+3.0 dB to +6.0 dB)
- **Goal**: Emulate 1970s tape delay loops where recirculating echoes gradually saturate and degrade over time.
- **Settings**:
  - `pitch_feedback`: `60%`.
  - `pitch_delay_ms`: `220 ms`.
  - `pitch_boost`: Set to `+4.5 dB`.
  - `tail_mod_rate_hz`: `0.85 Hz`.
  - `tail_mod_depth_ms`: `3.5 ms`.
- **Acoustic Result**: Each repetition incurs subtle cubic saturation while the golden-ratio LFO modulates the tape travel, producing natural analog tape wow and flutter.

---

## 3. Studio Recipes: Pairing RB-26 with BRAUN AS-42

When running the **BRAUN AS-42 Ambient Synthesizer** into the **BRAUN RB-26 Reverberator**, try these production recipes:

### Recipe 1: Harold Budd Intimate Felt Pavilion
- **AS-42**: Select preset `HAROLD BUDD · PAVILION`. Play single-note melodies with keys `A` through `'` on the chime strip. Set `TAPE MIX` to 25%.
- **RB-26**: Select preset `4: SOFT_FELT_ACOUSTIC_HALL`. Set `DRY/WET` to 38%. Set `pitch_boost` to `+3.0 dB` for acoustic wood warmth.
- **Result**: Soft wooden hammer thuds with singing sympathetic resonance, melting into a warm reverberant cloud that blooms behind each keystroke.

### Recipe 2: Eno Music for Airports Generative Cloud
- **AS-42**: Select preset `ENO · MUSIC FOR AIRPORTS`. Turn on `DRONE 1` (`SUB BASS`) and `DRONE 2` (`BEATING UNISON`). Set `GEN SPEED` to 10 o'clock.
- **RB-26**: Select preset `8: BLOOM_SHIMMER_VOID`. Set `pitch_boost` to `+6.0 dB`.
- **Result**: Self-evolving ambient soundscape generating infinite non-repeating acoustic permutations. The RB-26's Transient Punch Ducking keeps the twin sub-bass drones perfectly clean, while the saturated pitch booster adds celestial harmonic presence.

### Recipe 3: Blade Runner Vangelis CS-80 Swell
- **AS-42**: Select preset `VANGELIS · CS-80 BRASS`. Press `STRUM` to `FAST`. Hold chord keys `3`, `5`, and `7`.
- **RB-26**: Select preset `6: CATHEDRAL_DIFFUSION`. Advance `pitch_boost` to `+9.0 dB` and set `stereo_width` to `160%`.
- **Result**: Massive, soaring polyphonic brass chord with sweeping +12st shimmer blooms driven into warm analog saturation, filling the stereo panorama without digital harshness.

### Recipe 4: Dynamic Freeze Saturated Soloist
- **RB-26**: Engage `FREEZE HOLD` (`ON`) on preset `9: INFINITE_ETHEREAL_FREEZE`.
- **Stimulus**: Strike an AS-42 chord or press QWERTY chime keys `1`, `4`, `7`.
- **Feature Interaction**: Thanks to v1.4.4 live input excitation (-22 dB input injection during freeze), you can play live lead lines directly through the frozen texture. Advancing `pitch_boost` to `+7.5 dB` adds harmonic warmth to the sustaining backdrop. When finished, toggle `FREEZE HOLD` off to hear the space cleanly release over 4.5 seconds.
