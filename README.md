# AFRd2 - AV1 LayerFast test build

Private experiment for the Tanix W2 Ultra (Amlogic S905W2, Android 11, ARMv7 userspace, Magisk 24.3).

The build is based on public AFRd2 upstream commit `edcd8ab48be83dc4d22ac248d08f2bf314095206`, then applies the Resolution Match and experimental SurfaceFlinger AV1 fast-path patches from `patches/AFRd2-AV1-Patches.tar.gz`, followed by patches 03-08, including the decoder-reset retention, 24/25 Hz feedback guard, live-layer stop guard, cadence expectation reset, and ATV11 mode resolver diagnostics.

## What the test changes

- For 4K AV1 on the ATV11 vendor-mode path, the initial FPS decision may use SurfaceFlinger present-time intervals instead of the unreliable AV1 decoder `frame dur` value.
- It requires at least 100 usable intervals, zero outliers, a classifiable cadence, and no detected cadence transition between the two halves of the sample.
- If the layer sample is missing or ambiguous, the original envelope measurement remains in charge.
- Post-switch verification and correction remain enabled.
- Resolution Match remains enabled.
- Decoder width/height select the smallest supported progressive HDMI geometry; the 720p decoder-dimension path has an explicit regression test.
- After the refresh rate is pinned, layer sampling checks cadence transitions without redundantly classifying a layer already synchronized to the display.
- A decoder frame-counter reset does not discard a previously confirmed layer-rate pin when the decoder signature remains the same.
- When a 23-27 fps estimate merely follows the current 24/25 Hz display and has no independent confirmation from a player hint or decoder declaration, AFRd2 holds the current mode instead of oscillating between 24 and 25 Hz.
- If `vdec_status` briefly loses its active decoder block while SurfaceFlinger is still presenting fresh video frames, the stop transition is ignored; a stale last-present timestamp does not keep the mode held.
- The cadence check no longer compares a video layer against the display period when the content period is unknown. A fast declared-rate decision immediately sets the expected content interval, and genuine new-video transitions clear the previous video's interval.
- On the Android 10/11 vendor-mode path, mode-resolution diagnostics print the active geometry, current mode, player minimum-rate floor, blacklist state, and matching mode candidates so a 30 fps selection that unexpectedly resolves to 60 Hz can be traced.

The fast path polls every 800 ms. The expected first decision around 3.4 seconds for 29.97 fps is an estimate, not a measured guarantee.

## Build

GitHub Actions builds the ARMv7 Magisk package with Android NDK r26d. Run the **Build Magisk 24.3 module** workflow manually.

The workflow checks out the pinned upstream revision, applies the patch bundle and patches 03-08, runs host checks, builds the ARMv7 daemon and SystemControl DEX helper, packages a Magisk 24.3-compatible ZIP, and uploads it as a workflow artifact.

## Device installation

Download the artifact named `AFRd2-AV1-LayerFast-Test-Magisk-24.3`. In Magisk 24.3 choose **Modules -> Install from storage**, select the ZIP and reboot. The module ID remains `afrd2`, so it upgrades the existing AFRd2 module. Keep the rollback ZIP available.

## Acceptance test

Play a 4K VP9 29.97 fps video in SmartTube and inspect `/data/local/afrd.log`:

- verify the fast declared-rate selection and envelope decision both resolve to `2160p30hz`;
- check the new `ATV11 подбор` and `кандидат` diagnostic lines if they differ;
- confirm the actual display rate is 29.97 Hz;
- verify the cadence check does not diagnose 33 ms frames against a stale 17 ms expectation;
- play a 25 fps VP9 video and confirm the selected mode remains correct;
- stop playback and confirm the original desktop mode is restored.

Host tests do not replace testing on the Tanix W2 Ultra.
