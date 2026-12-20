# How To Show Heart Rate With Body Sensor

HarmonyOS smart watch codelab that reads the heart rate sensor with Sensor Service Kit. One page requests `ohos.permission.READ_HEALTH_DATA`, logs the sensor list, subscribes to `sensor.SensorId.HEART_RATE` and shows the value as "Heart Rate: N bpm" over a red and white `Particle` background with a heart icon. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page (`pages/Index`) |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no target set) |
| Kits | Sensor Service Kit (`sensor.on`/`off`, `getSensorList`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit, Performance Analysis Kit, ArkUI (`Particle`) |
| Permissions | `ohos.permission.READ_HEALTH_DATA` (user grant, `inuse`) |
| Bundle name | `com.hmosdemos.wearable.how_to_heart_rate_with_body_sensor` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Permission request, sensor subscription in `aboutToAppear`, unsubscribe in `aboutToDisappear`, particle UI |
| `entry/src/main/ets/utils/PermissionsUtil.ets` | `requestPermissionsFromUser` wrapper (fire and forget, logs the result) |
| `entry/src/main/module.json5` | Device type and the `READ_HEALTH_DATA` declaration |
| `entry/src/main/resources/base/media/heartrate.png` | Heart icon |

## How the sensor code behaves

- `sensor.on` is called right after `requestPermissions` without waiting for the user's answer, so on first launch the subscription can fail before the grant.
- A `setTimeout` calls `sensor.off(HEART_RATE)` 500 ms after subscribing, so the value updates only briefly and then freezes. Remove that timer for continuous readings.
- The `interval` option is in nanoseconds (`200000000` = 200 ms).
- Always unsubscribe in `aboutToDisappear` when changing the subscription.
- Heart rate needs a physical watch worn on the wrist; the emulator and Previewer give no readings.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch and allow the health data permission. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Declare only the permissions the code uses, with a `reason` string resource.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
