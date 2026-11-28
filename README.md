# GyroLock Video – Live Photo stabilizer port (experimental)

This revision keeps the V28.6 video app as its base and ports the **single GeoMagnetic Rotation Vector quaternion-differential sensor path** from GyroLock Live Photo v3.0.43 into the video capture/stabilization path.

Changes in this test revision:
- Uses only `TYPE_GEOMAGNETIC_ROTATION_VECTOR` as the selected stabilization sensor (no physical gyro / other sensor fusion in this path).
- Converts relative quaternion motion into angular rates, with shortest-arc normalization, spike clamping, dead-band, and filtered preview motion.
- Ports the Live Photo stationary-clip classifier and stronger bias/dead-band suppression so sensor noise on a stationary phone is less likely to produce correction motion.
- Adds a mild single-frame SDR tone curve in the Vulkan fragment shader: highlight compression, shadow/midtone lift, and restrained highlight saturation. This is **not true multi-exposure HDR** and cannot recover clipped sensor data.
- Keeps the original V28.6 recording, audio-remux, and Vulkan/MediaCodec output path.

## Not implemented/verified yet
- Seamless 0.5x/1x physical-lens switching during recording / simultaneous dual-camera encoder routing.
- True multi-exposure HDR, local tone mapping across multiple frames, or iPhone-matched camera color science.
- Device validation on Samsung A16 / Helio G99. The source was modified here but Gradle/Android SDK build execution was not available in this environment; run the GitHub Actions workflow and test the resulting APK before relying on it.

## Build
Push the project to a GitHub repository and run the included `.github/workflows/build.yml` workflow (or let it run on push). It installs the Android SDK, NDK, CMake, `glslang-tools`, and Gradle and uploads a debug APK artifact if the build succeeds.


## V29.2 experimental: DR curve + 0.5x zoom control

- Added a 0.5x control to the zoom row. CameraX `setZoomRatio()` is clamped to the zoom range advertised by the active camera. If the device does not expose a sub-1.0 ratio in this CameraX binding, the button reports the supported range rather than forcing a false optical-wide claim.
- Updated the Vulkan fragment shader with a fixed, restrained SDR tone curve: gentle shadow lift, normalized highlight roll-off, and slight highlight saturation restraint. This is not multi-exposure HDR and cannot restore clipped sensor data.
- The active camera remains bound through the existing CameraX pipeline; physical dual-camera concurrent switching during a recording is not implemented in this revision.
- This revision is experimental and has not been built/tested on-device in this environment.
