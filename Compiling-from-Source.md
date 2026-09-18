# Compiling from Source (Multi-Platform Build Guide)

The BRAUN RB-26 is built using standard **CMake 3.22+** with a real-time safe C++20 DSP core and JUCE 8.0.6.

---

## 1. Prerequisites by Platform

### Windows 10 / 11 (x64 / ARM64)
- **Visual Studio 2022** (Community, Professional, or Enterprise) with the **"Desktop development with C++"** workload.
- **CMake 3.22+** (bundled with Visual Studio or via winget/Chocolatey).
- **Git** for version control.
- *(Automatic)*: The Microsoft WebView2 NuGet package (1.0.2849.39) is automatically downloaded and extracted into the build directory during CMake configuration.

### macOS (Apple Silicon ARM64 & Intel x86_64)
- **Xcode 14+** or Xcode Command Line Tools (`xcode-select --install`).
- **CMake 3.22+** (`brew install cmake`).
- **Git** (`brew install git`).

### Linux (Ubuntu, Debian, Linux Mint, Pop!_OS)
Install the required development headers for ALSA, JACK, WebKitGTK, cURL, and OpenGL:
```bash
sudo apt-get update && sudo apt-get install -y \
    build-essential \
    cmake \
    git \
    libwebkit2gtk-4.1-dev \
    libcurl4-openssl-dev \
    libasound2-dev \
    libjack-jackd2-dev \
    libgl1-mesa-dev \
    libx11-dev \
    libxrandr-dev \
    libxinerama-dev \
    libxcursor-dev
```

*For Fedora / RHEL:*
```bash
sudo dnf install -y \
    gcc-c++ \
    cmake \
    git \
    webkit2gtk4.1-devel \
    libcurl-devel \
    alsa-lib-devel \
    pipewire-jack-audio-connection-kit-devel \
    mesa-libGL-devel \
    libX11-devel \
    libXrandr-devel \
    libXinerama-devel \
    libXcursor-devel
```

*For Arch Linux / Manjaro:*
```bash
sudo pacman -S --needed \
    base-devel \
    cmake \
    git \
    webkit2gtk-4.1 \
    curl \
    alsa-lib \
    jack2 \
    mesa \
    libx11 \
    libxrandr \
    libxinerama \
    libxcursor
```

---

## 2. Configuration Options (CMake Flags)

The build system exposes several high-level switches:

| CMake Option | Default | Description |
|---|---|---|
| `RB26_USE_WEBVIEW` | `ON` | **Embedded Web GUI vs Pure Native JUCE UI**: When `ON`, embeds the GPU-accelerated HTML/CSS/Canvas rackmount interface via WebView2 / WebKitGTK. When `OFF`, builds a pure native JUCE LookAndFeel UI with zero web dependencies. |
| `RB26_BUILD_TESTS` | `ON` | **Test Suite Targets**: Builds automated headless verification test runners (`rb26_headless_dsp_tests`, `rb26_dsp_tests`, `rb26_laf_tests`, `rb26_web_resource_tests`, `rb26_m4_tests`, `rb26_diag_modal`). Pass `OFF` for streamlined plugin packaging. |
| `CMAKE_BUILD_TYPE` | `Release` | Standard CMake build configuration (`Release`, `Debug`, `RelWithDebInfo`). |

---

## 3. Quick Build Commands

### Standard Build (Embedded Web Browser GUI)

```bash
# 1. Clone repository with submodules
git clone https://github.com/sneed-and-feed/braun_rb-26.git
cd braun_rb-26

# 2. Configure CMake
cmake -B build -DCMAKE_BUILD_TYPE=Release

# 3. Compile all targets
cmake --build build --config Release -j
```

### Pure Native JUCE UI (No WebKit / Zero Web Overhead)

If you are running on lightweight Linux distributions or desire an ultra-low-memory native JUCE interface without WebKitGTK or WebView2:
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DRB26_USE_WEBVIEW=OFF
cmake --build build --config Release -j
```
*In native mode, `JUCE_USE_CURL=0` is set globally, and all web rendering pipelines are completely omitted.*

### Building Only Plugins (Disable Test Targets)

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DRB26_BUILD_TESTS=OFF
cmake --build build --config Release -j
```

---

## 4. Running the Verification Test Suites

### Automated C++ DSP Verification (CTest)
Run the real-time safety, non-Euclidean manifold, concurrency, and DSP stability test harnesses:
```bash
ctest --test-dir build -C Release --output-on-failure
```
*Expected test targets:*
- `rb26_headless_dsp_tests`: 389 / 389 passed across Tiers 1–4 (finite impulse, float denormal flush, NaN/inf sanitization, DC offset rejection).
- `rb26_m4_tests`: Concurrency and routing safety, 0 data races, 0 memory allocations on audio threads.
- `rb26_diag_modal`: Modal matrix and freeze decay release calibration test (RMS < 0.01 within 2.0s after unfreeze).

### JavaScript Web Audio & Parameter Test Suite
Validate the Web Audio DSP engine, 27-parameter APVTS bindings, touch disambiguation, and CRT mathematical tables:
```bash
npm test
```
*Expected output:*
```
ℹ tests 56
ℹ suites 11
ℹ pass 56
ℹ fail 0
```

### Headless Browser Test (Edge / Chrome CDP)
```bash
npm run test:browser
```
Tests live DOM elements, 22 rotary knob containers, AudioContext instantiation, AudioWorklet lifecycle, and CRT vector scope rendering under a headless browser.
