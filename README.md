# CYD-OBD2

OBD-II gauges and trouble-code reader for a **2006 Hummer H3** and a **2011 Chevy Silverado**, running on a 2.8" "Cheap Yellow Display" (ESP32-2432S028, ILI9341) and talking to a **Bluetooth Classic ELM327** adapter. The same CYD and dongle move between trucks.

| Truck | Bus | Notes |
|---|---|---|
| 2006 Hummer H3 | SAE J1850 VPW (slow, 10.4 kbit/s) | Inline 5: bank 1 only |
| 2011 Silverado | CAN 11-bit 500k | V8: bank 1 + 2 trims, transmission temp (experimental) |

**Auto-detect:** after connecting, the CYD reads the VIN (Mode 09). `5GT…` is the Hummer, and a GM truck VIN (`1GC`/`1GT`/`2GC`/`3GC`…) on CAN is the Silverado. If the VIN can't be read, J1850 VPW means the H3 and CAN 11-bit means the Silverado. Anything else gets a generic profile. The ELM327 auto-detects the protocol, so other vehicles work too.

> Only the original ESP32 has Bluetooth Classic. ESP32-S3 / C3 boards (e.g. the Freenove 4") cannot connect to a Classic ELM327. They would need a BLE or WiFi adapter.

## Screens

Photos from the 2006 Hummer H3 (engine idling, one stored misfire code):

| | |
|---|---|
| ![Gauges: RPM, MPH, coolant, intake air, battery, load, throttle, fuel trims](docs/img/gauges.jpg) | ![Codes: check engine light on, P0305 cylinder 5 misfire with a freeze frame](docs/img/codes.jpg) |
| **GAUGES** while idling | **CODES**: a stored P0305 on the H3 (FF = freeze frame saved) |
| ![Clear codes confirmation](docs/img/clear-confirm.jpg) | ![Codes cleared, check engine light off](docs/img/cleared.jpg) |
| **CLEAR** asks first | After clearing: light off, history keeps the code |


| Tab | What it shows |
|---|---|
| **GAUGES** | Big RPM (with bar) and MPH, then coolant °F, intake air °F, battery volts, engine load %, throttle %, fuel trims (short/long term, bank 1). Values turn amber or red when out of range. The screen is always at full brightness. |
| **MORE** | Bank 2 fuel trims (V8 only; "n/a" on the H3), transmission temp °F (GM CAN trucks: Mode 22 PID 1940 from the TCM at 7E2, **experimental**), timing advance, MAF g/s, manifold pressure kPa, fuel level %. These are only polled while this page is open. |
| **CODES** | Codes are read automatically each time the CYD connects, and again with **READ**. Shows the check-engine-light status, stored codes (red) and pending codes (amber). The tab label turns red or amber when codes are present. **Tap a code** for its full SAE description, its history and its freeze frame. **HISTORY** lists every code saved for this vehicle. **CLEAR** asks for confirmation first; clear with the engine off and the key on. |
| **LINK** | Detected vehicle and VIN, adapter name and address, connection status, detected protocol, ELM version, readings per second, battery volts. Buttons: Reconnect, New adapter, Touch calibration. |

**What the vehicle supports:** after connecting, the CYD asks the engine computer which live values it reports (Mode 01 PIDs 00/20/40). Anything it doesn't report shows **n/a** instead of a bogus number and isn't polled.

**Diesels:** detected from the compression-ignition flag in PID 01, the Ford VIN engine code (7.3L / 6.0L / 6.4L Power Stroke), or no fuel trims and no O2 sensors. On a diesel the fuel-trim tile becomes **Boost (psi)** (manifold pressure minus barometric), and the RPM bar tops out at 4000. Untested on a real diesel yet.

### Trouble code details and history

- **Descriptions:** 2,068 SAE generic powertrain codes (P0, P2, P3) are built in, so no internet is needed. They come from [fabiovila/OBDIICodes](https://github.com/fabiovila/OBDIICodes) (MIT License, Copyright (c) 2023 Fabio) via `tools/make_dtc_db.py`, plus short names for common codes and a few network (U) codes. Manufacturer-specific codes (P1xxx, most B/C/U) only get a category.
- **History survives power-off.** It is stored in the ESP32's NVS, one entry per vehicle and code (up to 40; the oldest is dropped when full). Each entry keeps the first and last drive it was seen on, how many drives, and when codes were cleared. Clearing codes on the CYD does not delete the history: the codes stay, marked **Cleared**. A saved code the vehicle stops reporting for any other reason (cleared by another scan tool, battery disconnected, or dropped by the engine computer after clean drives) is marked **Gone**, with the drive it was noticed on. If it comes back it is Stored or Pending again. **ERASE** on the history screen does, after a confirmation.
- **Drives, not dates:** there is no clock, so a "drive" is one power-up during which the vehicle answered. The counter is kept per vehicle (by VIN, or by profile when the VIN isn't reported).
- **Freeze frame:** when stored codes are present, the CYD reads the snapshot the engine computer saved when the code set (Mode 02: RPM, MPH, coolant, intake air, load, fuel trims) and keeps it with that code. "FF" in the list marks codes that have one.

The dot at the top right is green when data is arriving, amber when the adapter is connected but the vehicle isn't answering (key off), and red when Bluetooth is down.

## Home mode (WiFi)

Bring the CYD into the house to read its saved code history on your phone or computer, or to update it.

- **When it starts:** the CYD always tries the vehicle's adapter first. If it can't reach it 3 times in a row (about a minute), or you tap **WIFI** on the connect or adapter screen, it switches to home mode. Bluetooth is shut down and WiFi starts.
- **WiFi setup:** [TouchWifiProvisioner](https://github.com/Grey-Lancaster/TouchWifiProvisioner) (1.6.8). The CYD joins a saved network, or shows the on-screen picker and keyboard the first time. It remembers up to 5 networks. The **WIFI** button on the home screen opens the picker again.
- **Web page:** `http://cyd-obd2.local` (or the IP shown on screen). It lists the saved code history for every vehicle, with full descriptions, status, drives and freeze frames. `/api/history` returns the same data as JSON.
- **Drive dates:** the CYD has no clock, so each vehicle's card has a **Date a drive** form: pick the drive number from the dropdown and its date from the calendar. Dates then show next to the drive numbers (first/last seen, cleared/gone) and in the JSON (`firstDate`, `lastDate`, `endedDate`). An empty date removes it.
- **Firmware updates over WiFi:** `http://cyd-obd2.local/update` (ElegantOTA). Upload `CYD-OBD-<build>-firmware.bin` from the release (the app only, not a `*-factory.bin`). Settings and history are kept.
- **Back to the vehicle:** tap **VEHICLE**, or just power the CYD up in the vehicle. If no WiFi network is found for 3 minutes and nobody touches the screen, it restarts and tries the vehicle again.
- **Display settings** (on the web page): **Invert colours** (for a panel that shows a negative picture) and **Rotate 180°** (USB on the left; touch follows, no recalibration needed). They take effect at once and are remembered.

Flash layout (`partitions.csv`): two 1.94 MB app slots, so `/update` can install a new version while the current one runs.

## First start

1. **Touch calibration:** tap the 5 crosshairs. Hold a finger on the screen during startup to redo it later.
2. **Adapter scan:** with the ELM327 plugged in and the key ON, the CYD scans for 10 s. If exactly one device looks like an OBD adapter it is used automatically. Otherwise, tap yours in the list. The choice is remembered.
3. It pairs using PIN `1234`, or `0000` on the next try. Disconnect the adapter from your phone first: it accepts one connection at a time.
4. The first protocol search can take up to 30 s.

On the H3, J1850 VPW is slow (10.4 kbit/s), so expect roughly 5–10 readings per second shared between all values. The Silverado's CAN bus is much faster; the ELM327 clone is then the limit. RPM and speed are polled every other request. PIDs the vehicle doesn't support are skipped and retried once a minute.

## Install

**Web installer:** <https://grey-lancaster.github.io/CYD-OBD2/>. Use Chrome or Edge, pick your board from the dropdown and click Install. You don't pick a vehicle: it is detected at runtime.

| Build | Board |
|---|---|
| `cyd` | 2.8" ILI9341, normal colours (standard CYD, try first) |
| `cyd2usb` | 2.8" ST7789 ("2 USB" boards) |
| `cyd2b` | 2.8" ILI9341, inverted colours |
| `cyd35` | 3.5" ST7796 480×320. The 2.8" layout is drawn centred, and touch goes through TFT_eSPI because it shares the display's SPI bus. |

Releases (`v*` tags) are built by GitHub Actions and carry `CYD-OBD-<build>-factory.bin` images (flash at offset 0) and `CYD-OBD-<build>-firmware.bin` app images for WiFi updates.

## Build / flash

PlatformIO (`platform = espressif32@6.10.0`, Arduino-ESP32 2.0.17, `partitions.csv`: two OTA app slots):

```
pio run -e cyd -t upload
```

Prebuilt `cyd` binaries are in `bin/`. On Windows, `.\flash.ps1` finds the CH340 port and flashes them with esptool.

Libraries: `bodmer/TFT_eSPI@2.5.43`, `powerbroker2/ELMDuino@3.4.1`, TouchWifiProvisioner 1.6.8 with `lvgl/lvgl@8.4.0` (`src/lv_conf.h` is trimmed to what the picker uses), ElegantOTA. Trouble codes are parsed by this project rather than by ELMduino, because ELMduino's parser assumes the CAN reply layout and misreads J1850 replies.

## Power

Plug the CYD into a USB socket or 12V USB adapter in the vehicle. Don't wire it to the OBD port's 12V pin without a proper automotive buck converter.
