# How To Build Haptic Coach

HarmonyOS smart watch codelab: a running cadence coach at a fixed 160 SPM that plays a synchronized audio and vibration cue with Audio Kit's `audioHaptic` API. The setup state shows the target, coach mode, preferred output (watch speaker, Bluetooth earbuds, wired, USB or unavailable), spatial audio state and active renderer count; the running state shows a beat counter, cue status and audio/haptic mute state. Start and Stop are bottom-edge `ArcButton`s. If audio plus haptics cannot start, playback retries haptics only. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page `pages/Index` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); `modelVersion` 6.0.1 |
| Kits | Audio Kit (`audioHaptic` manager and player; `audio` routing, stream and spatialization managers), ArkUI (`ArcButton`), Ability Kit, Basic Services Kit |
| Permissions | `ohos.permission.VIBRATE` |
| Bundle | `com.hmosdemos.wearable.how_to_build_haptic_coach` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Setup and running views, `ArcButton` start/stop, display-only beat timer (`CADENCE_SPM` 160), status refresh |
| `entry/src/main/ets/services/RhythmCoachAudioService.ets` | Registers the cue, sets stream usage (music) and fast latency mode, creates and starts the `AudioHapticPlayer`, haptic-only fallback, routing and spatial status, listeners, release |
| `entry/src/main/resources/rawfile/cadence_beat.wav` | Audio cue |
| `entry/src/main/resources/rawfile/cadence_beat.json` | Haptic pattern (transient events, 375 ms apart = 160 SPM) |

## How the cue plays

- The source is registered with `registerSourceFromFd` from the rawfile descriptors; if that fails it falls back to `registerSource(audioPath, hapticPath)`.
- The service listens to `deviceChange`, `preferOutputDeviceChangeForRendererInfo`, `audioRendererChange`, `spatializationEnabledChangeForCurrentDevice` and the player's `endOfStream` and `audioInterrupt`; every `on` has a matching `off` in the cleanup path. Keep it that way when adding listeners.
- The on-screen beat counter is a `setInterval` that runs alongside the cue; it is not driven by playback events.
- `aboutToDisappear` stops the timer, unsubscribes, releases the player and unregisters the source.
- If the WAV and JSON tempo change, update the beat interval in `Index.ets` too.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch; haptics need real hardware. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
