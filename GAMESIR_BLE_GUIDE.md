# GameSir G8+ Non-Root / Zero-Shizuku BLE GATT Rumble & Hardware Config Guide

This branch (`feat/gamesir-ble-only`) implements **100% Shizuku-free, non-root** Bluetooth rumble and hardware configuration for the **GameSir G8+** on Android devices whose kernels lack Linux force-feedback support (`CONFIG_INPUT_FF_MEMLESS` / `CONFIG_SONY_FF`), such as the **Samsung Galaxy Tab S6 Lite (`SM-P613`, Android 14)**.

> **Verified hardware & firmware:**
> - **Host device:** Samsung Galaxy Tab S6 Lite (`SM-P613`, Android 14 / SDK 34)
> - **Controller:** GameSir G8+ — Bluetooth firmware **v2.12**
> - **Dependencies added:** **None** (uses only standard Android BLE GATT APIs + `BLUETOOTH_CONNECT` runtime permission on Android 12+; preserves `minSdk 21`).

---

## 1. Why Native Android Rumble Fails on Affected Devices

When an Android vendor builds its kernel without `CONFIG_INPUT_FF_MEMLESS` (and `CONFIG_SONY_FF`), Android's `InputDevice.getVibrator().hasVibrator()` always returns `false` for external Bluetooth/USB gamepads. Standard apps have no OS input-pipeline path to drive rumble motors.

## 2. How Dual-BT Companion Routing Works (Zero Shizuku Even in PS4 Mode)

The GameSir G8+ supports two independent Bluetooth links simultaneously:
1. **PS4 / Switch Classic BT HID (`Wireless Controller` / `Pro Controller`):** Appears to Android as the sole gamepad `InputDevice`, providing **analog triggers + gyroscope**.
2. **GameSir BLE GATT companion (`GameSir-G8+`):** Remains reachable over BLE GATT (`TRANSPORT_LE`) without appearing as a second gamepad `InputDevice`.

When a user pairs **both** `GameSir-G8+` (BLE) and `Wireless Controller` (PS4 mode) in Android Bluetooth settings:
- `GameSirBleRumble.hasPairedGameSirBleDevice(context)` detects the bonded/connected `GameSir-G8+` BLE device.
- `ControllerHandler` routes rumble requests for the PS4/Switch `InputDevice` directly over BLE GATT — giving **analog triggers + gyro + rumble over Bluetooth** with **zero root, zero Shizuku, and zero PC/Windows driver changes**.

### Measured Bluetooth Input Latency (SM-P613, Android 14, Firmware v2.12)
Measured via unbuffered `MotionEvent` timestamps (`requestUnbufferedDispatch`) and Android's Bluetooth stack (`onConnectionUpdated` / `dumpsys bluetooth_manager`):

| Mode | Transport | Measured Polling Rate | Avg / Min Interval | Notes |
|---|---|---|---|---|
| **PS4 Mode (Blue LED — Recommended)** | Classic BT BR/EDR HID + BLE Companion | **~150–155 Hz** | **7–8 ms** (min **4 ms**) | **~5.5× lower input latency** than Android mode; full analog triggers + gyro + zero-Shizuku BLE rumble. |
| **Android Mode (Yellow LED)** | BLE HOGP (`0x3537:0x1108`) | **~27 Hz** | **~37 ms** | Default Android LE interval starts at 45–48.75 ms. Even when `CONNECTION_PRIORITY_HIGH` (`15 ms`) or privileged `requestLeConnectionUpdate(6,6,0)` (`7.5 ms`) is accepted by Android, G8+ firmware `v2.12` sends an L2CAP parameter update overriding the link back to **18.75 ms (`interval=15`)**, emitting 1 HID report every 2 events (`37.5 ms`). |

> **Implementation best practices included in `GameSirBleRumble.java`:**
> - **Do not enable CCCD notifications on `00008655`** if unused (avoids extra BLE packets competing with HID traffic).
> - **Dispatch rumble asynchronously** on a dedicated `HandlerThread` with deduplication and ~30 Hz coalescing (immediate zero-stop) so rapid game rumble updates never saturate the BLE L2CAP TX window or block input/network threads.
> - **Keep BLE Companion balanced (`lowLatencyInput=false`) in PS4/Switch mode** so Classic BT HID retains full radio priority, and only request `CONNECTION_PRIORITY_HIGH` when `GameSir-G8+` is the active BLE HOGP gamepad.

### Cross-Device & Transport Matrix (Kernel `4.14` vs. Kernel `6.6` — Live Streaming Benchmarks)
Verified end-to-end on Windows 11 host (`XInput` / raw `DualSense` HID via Vibepollo + Starwire) across **Bluetooth**, **2.4GHz USB Dongle**, and **Direct Wired USB-C**:

| Device & Kernel | Mode & VID:PID | End-to-End Stick/Trigger Rate | Gyro Rate | Triggers (`0–255`) | RGB LED | Rumble Path |
|---|---|---:|---:|:---:|:---:|:---|
| **Galaxy S25 (`6.6.127`)** | **BT — PS4** (`054c:05c4`, no BLE) | **127.8 Hz** (`med 5.46 ms`) | `54.7 Hz` | ✅ | ✅ Native | ✅ **Native kernel** (`CONFIG_PLAYSTATION_FF=y`) |
| **Galaxy S25 (`6.6.127`)** | **Dongle — PS4** (`054c:09cc`) | **109.6 Hz** (`med 9.02 ms`) | **`120.2 Hz`** | ✅ | ❌ | ✅ **Native kernel** (`CONFIG_SONY_FF=y`) |
| **Galaxy S25 (`6.6.127`)** | **Dongle — Xbox** (`3537:103e`) | **110.9 Hz** (`med 8.29 ms`) | ❌ | ✅ | ❌ | ❌ (`CONFIG_JOYSTICK_XPAD_FF` not set) |
| **Tab S6 Lite (`4.14.190`)** | **Wired — PS4** (`054c:09cc`) + BLE | **122.1 Hz** (`med 5.03 ms`) | `67.1 Hz` | ✅ | ❌ | ✅ **BLE Companion** *(if BT paired/awake)* |
| **Tab S6 Lite (`4.14.190`)** | **BT — PS4** (`054c:05c4`) + BLE | **99.3 Hz** (`med 8.70 ms`) | `61.4 Hz` | ✅ | ✅ Native | ✅ **BLE Companion** (zero Shizuku) |
| **Tab S6 Lite (`4.14.190`)** | **BT — Switch Pro** (`057e:2009`) + BLE | **80.8 Hz** (`med 11.30 ms`) | ❌ | ❌ Digital | ❌ | ✅ **BLE Companion** (zero Shizuku) |
| **Tab S6 Lite (`4.14.190`)** | **Dongle — PS4** (`054c:09cc`) | *(raw `216 Hz`)* | ✅ | ✅ | ❌ | ❌ *(no kernel FF, no BLE in dongle mode)* |
| **Tab S6 Lite (`4.14.190`)** | **Dongle/Wired — Xbox** (`3537:103e`/`1014`) | — | — | — | — | Needs `0x3537` in `Xbox360Controller.SUPPORTED_VENDORS` *(already present in `ClassicOldSong/moonlight-android`)* |

**Key findings from comparing `4.14` vs. `6.6`:**
- Even on modern **Android / Linux `6.6` kernels** (`SM-S931B`), Samsung ships **`CONFIG_SONY_FF=y` + `CONFIG_PLAYSTATION_FF=y`** (making BT & Dongle PS4 rumble 100% native — `ControllerHandler` automatically skips BLE/Shizuku when `hasVibrator()` is true), **but still leaves `# CONFIG_NINTENDO_FF is not set` and `# CONFIG_JOYSTICK_XPAD_FF is not set`**, so Switch Pro still relies on BLE companion rumble on modern Samsung devices too.
- On Android streaming, UI-thread `MotionEvent` batching caps stick/trigger updates around **~100–128 Hz** across all fast modes (even when the 2.4GHz dongle polls at 240–861 Hz natively on Linux), whereas `SensorManager` gyro bypasses UI VSync (allowing **120.2 Hz** gyro on S25 Dongle PS4).
- **2.4GHz Dongle mode turns off the G8+ BLE radio**, so BLE companion rumble is unavailable in Dongle mode (`status=133`); on older kernels without `CONFIG_SONY_FF`, **BT PS4 (Blue LED) + BLE Companion** remains the best all-round wireless mode.

---

## 3. BLE GATT Protocol Reference (GameSir G8+, Firmware v2.12)

### GATT Service & Characteristics
| Role | UUID | Properties |
|---|---|---|
| Service | `00008650-0000-1000-8000-00805f9b34fb` | — |
| Command Write + Status Notify (`CCCD 0x2902`) | `0000865f-0000-1000-8000-00805f9b34fb` | `0x16` (`READ \| WRITE_NO_RESPONSE \| NOTIFY`) |
| Handle Data (do not subscribe for GCM replies) | `00008655-0000-1000-8000-00805f9b34fb` | `0x1a` (`READ \| WRITE \| NOTIFY`) |

### Immediate Rumble Packet (`0x04`, 9 bytes, no checksum)
```text
[ 0x04, lgStr, lgDur, rgStr, rgDur, ltStr, ltDur, rtStr, rtDur ]
```
- `lgStr` / `rgStr`: `0..255` left/right grip motor strength.
- `lgDur` / `rgDur`: `1` while rumbling, `0` to stop.
- Keepalive: re-send every **180 ms** while non-zero; send `[0x04, 0, 0, 0, 0, 0, 0, 0, 0]` to stop cleanly.

### Non-Linear ERM Rumble Curve (`mapRumbleIntensity`)
Low raw rumble amplitudes from PC games often stall ERM motors due to static friction. Non-zero 16-bit Moonlight motor values (`1..65535`) are mapped via:
```java
double norm = raw / 65535.0;
int out = (int) Math.round(42.0 + Math.pow(norm, 0.65) * (255.0 - 42.0));
```
`0` stays `0`; subtle effects start reliably around `42/255` while preserving full dynamic range up to `255`.

### Hardware Config Commands (Checksummed)
Every configuration command ends with an **8-bit checksum** equal to the sum of bytes `0..N-2` (`(byte) sum`).

| Feature | Command Bytes | Notes |
|---|---|---|
| **Vibration Intensity Ceiling** (`0x25 0x01 0x0D`) | `[37, 1, 13, 1, lg, lt, 0, 0, rg, rt, 0, 0, sum]` | Values are **`0..100`%** (`level * 25` for `0/4..4/4`), **not** `0..4`. Stored in controller flash across modes — leave at **`4/4` (100%)** for full game dynamic range. |
| **Joystick & Trigger Deadzones** (`0x07`) | `[7, type, 6, 1, val, sum]` | `type`: `1`=LJS inner, `2`=RJS inner, `3`=LJS outer, `4`=RJS outer, `5`=LT front, `6`=RT front, `7`=LT back, `8`=RT back. `val`: `0..100`. |
| **Trigger Hair-Trigger / Quick Mode** (`0x21`) | `[33, 1, lt, rt, sum]` | `1` = Quick Mode ON, `2` = OFF. |
| **Button Layout** (`0x1E`) | `[30, mode, sum]` | `16` = Xbox (`A/B/X/Y`), `4` = Switch (`B/A/Y/X`). |
| **Back Buttons `L4` / `R4` Mapping** (`0x1F`) | `[31, 1, keyId, to1, to2, sum]` | `keyId`: `1`=L4, `2`=R4. Unmapped: `to1=0, to2=0xFF`. Single key: `to1=code, to2=0`. 2-key combo: `to1=code1, to2=code2` (max 2 simultaneous keys). |
| **Battery & Basic Info Query** (`0x01 0x01`) | `[0x01, 0x01]` on `0000865f` | Subscribe CCCD `0x2902` on **`0000865f`** (delay ~600 ms after PHY read so Android's GATT queue doesn't drop it). Controller replies on `0000865f` with a 20-byte `0xC9` status frame (`byte[19]`) or 19-byte MAC-prefixed frame (`byte[18]`): `0..100` = discharging %, `101..200` = charging (`val - 100`%), `201` = full (100%), `255` = charging (% unknown). Verified live on `SM-P613` (`v2.12`). |

---

## 4. Minimal Integration Guide (for Other Moonlight / Android Forks)

To port **BLE rumble only** (without even needing the UI tester), you only need 1 standalone class and ~25 lines of hooks:

1. **Copy `GameSirBleRumble.java`** (`app/src/main/java/com/limelight/binding/input/GameSirBleRumble.java`) — zero external dependencies.
2. **Declare Bluetooth permissions** in `AndroidManifest.xml`:
   ```xml
   <uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
   <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
   ```
3. **Request `BLUETOOTH_CONNECT` at runtime** on Android 12+ (`Build.VERSION.SDK_INT >= Build.VERSION_CODES.S`) in your entry Activity (`PcView.java`).
4. **Hook into `ControllerHandler.java`:**
   - When `context.vibratorManager == null && context.vibrator == null`, check:
     ```java
     if (GameSirBleRumble.isGameSirController(dev)
             || (GameSirBleRumble.isCompanionHidModeController(dev)
                     && GameSirBleRumble.hasPairedGameSirBleDevice(activityContext))) {
         context.useGameSirBleRumble = true;
         gameSirBleRumble.connect(activityContext);
     }
     ```
   - Advertise `MoonBridge.LI_CCAP_RUMBLE` when `useGameSirBleRumble` is `true`.
   - In `handleRumble(...)`, forward `lowFreqMotor` / `highFreqMotor` to `gameSirBleRumble.rumble(...)`.
   - Call `gameSirBleRumble.close()` in `stop()`.
5. **(Optional) Add `ControllerTestActivity.java`** + preference entry in `preferences.xml` / `StreamSettings.java` for the built-in **Controller & GameSir G8+ Control Center** (live BLE status & reconnect, amplitude & LT/RT trigger rumble tester, hardware vibration/deadzone/hair-trigger/layout/L4-R4 controls, and animated live gamepad visual tester).

---

## 5. Related Branches

- **`feat/gamesir-ble-only` (this branch):** Pure Android BLE GATT implementation, zero Shizuku dependencies.
- **`feat/gamesir-ble-and-shizuku-hid-rumble` (PR `ClassicOldSong/moonlight-android#629`):** Same BLE-first engine plus an optional Shizuku `BluetoothHidHost` fallback (with master switch) for standard DS4 / Nintendo Switch Pro controllers and DS4 RGB LED.
