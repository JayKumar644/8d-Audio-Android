**# Live 8D Audio**

**System-wide 360° Spatializer & Reverb** for Android (`com.jk.live8d`).

> Put on headphones and tap **Start Live 8D Audio** for real-time spatial audio processing across system audio.

---

## Features

- **Spatial Rotation (3D – 12D)**
  - **Spatial Modes:** Switch between `3D`, `5D`, `8D` (360° Orbit), `10D`, and `12D` presets or fine-tune with the slider.
  - **Rotation Speed:** Adjust speed freely or pick quick presets (`Slow`, `Chill`, `Fast`).
  - **Pan Width:** Control stereo/spatial panning width.
  - **Rotation Direction:** Toggle rotation direction (e.g., `Clockwise`).
  - **3D Head Depth (ITD & Shadow):** Toggle and adjust Interaural Time Difference (ITD) & shadow depth.
- **Reverb & Convolution (IRS)**
  - **Reverb Mix:** Adjust wet/dry reverb blend.
  - **Hall / Room Type:** Choose room acoustic presets (`Small Room`, `Studio`, `Med Hall`).
  - **Convolution (IRS):** Select impulse response profiles (`Surround`, `Vivid`, `Widefield`).
- **Live Spatial Visualizer:** Real-time polar/radar view indicating front (`FRONT`), left (`L`), right (`R`), and active spatial state.

---

## One-Time ADB Setup

Grant the required permissions once via ADB (using a PC, LADB, or Shizuku shell). Once granted, permissions persist across reboots (Shizuku is not required afterward):

```bash
adb shell appops set com.jk.live8d PROJECT_MEDIA allow
adb shell pm grant com.jk.live8d android.permission.DUMP
