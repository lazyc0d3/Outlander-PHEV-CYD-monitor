<img width="779" height="560" alt="Outlander PHEV obd CYD" src="https://github.com/user-attachments/assets/7ac9af3d-4511-49a6-8965-f6e2d6eba9b8" />


# CYD-OBD2 — Mitsubishi Outlander PHEV Edition (V5)

A metric, PHEV-focused adaptation of [Grey-Lancaster/CYD-OBD2](https://github.com/Grey-Lancaster/CYD-OBD2), developed for the **2020 Mitsubishi Outlander PHEV** using the **2.8-inch ESP32-2432S028 Cheap Yellow Display (ILI9341, inverted colours, `cyd2b`)** and a Bluetooth Classic ELM327-compatible adapter.

The original project was designed for the 2006 Hummer H3 and 2011 Chevrolet Silverado. This adaptation retains its diagnostic and connectivity architecture while prioritising information useful to plug-in hybrid drivers: traction battery charge, instantaneous petrol consumption and average trip petrol consumption.

## What's new in the Outlander PHEV edition

| Original gauge | V5 gauge |
|---|---|
| Speed (MPH) | Speed (km/h) |
| Coolant / intake temperature (°F) | Coolant / intake temperature (°C) |
| Engine load (%) | Average trip fuel consumption (L/100 km) |
| Throttle (%) | Instantaneous fuel consumption (L/100 km or L/h) |
| Short / long fuel trims | High-voltage battery SOC (%) |
| 12V battery voltage | Retained, directly above traction battery SOC |

The three lower tiles were rearranged to group both battery readings vertically. Labels were shortened for the 320 × 240 screen. Metric conversion changes the numerical values, not just the labels. Coolant warning thresholds retain their original physical meaning: cold below 60°C, amber from approximately 104.4°C, red from 110°C. Transmission temperature and displayed diagnostic freeze frames are also metric; stored freeze frames and the history JSON API retain their original imperial representation for compatibility. Previously rounded freeze-frame speeds may be approximate.

### Dashboard layout

| Left | Centre | Right |
|---|---|---|
| Coolant (C) | Intake (C) | 12V (V) |
| Avg L/100km | Instant fuel | SOC (%) |

Large RPM and km/h readings and the RPM bar remain above the tiles. The original GAUGES, MORE, CODES and LINK tabs are retained.

### Mitsubishi traction battery SOC

The firmware uses a read-only Mitsubishi BMU diagnostic request on CAN 11-bit, 500 kbit/s:

- Set request header: `ATSH761`.
- Request battery data: `2101`.
- Check for a positive `61 01` response and decode the first payload byte as `SOC = A × 0.5 − 5`.
- Restore the standard OBD-II header with `ATSH7DF`.

A response captured from the 2020 Outlander was `61 01 9E 9C 0F 8E`. The provisional formula yields 74.0%, consistent with the owner's observation of approximately three-quarter charge. This is not a full calibration or proof that the value matches the vehicle's usable-charge display. Further validation at different charge levels is needed. Invalid or unavailable data is not replaced with a fabricated percentage.

### Instantaneous petrol consumption

The firmware tries standard fuel-rate PID `015E` when advertised. The test vehicle did not advertise it, but returned valid MAF data via `0110`, so the fallback estimates petrol consumption using:

```text
Fuel rate (L/h) = MAF (g/s) × 3600 / (14.7 × 745)
Consumption (L/100 km) = 100 × fuel rate (L/h) / speed (km/h)
```

The estimate assumes a stoichiometric air/fuel ratio of 14.7 and petrol density of 745 g/L. Estimated readings carry an `Est` label. At low speed the display switches to L/h; fresh, valid zero-RPM data allows zero fuel rate in electric mode. MAF estimates can differ from actual fuel use during enrichment, fuel cut and other operating conditions.

### Average trip petrol consumption (V5)

The firmware integrates fresh fuel-rate and speed samples using elapsed time and trapezoidal integration, then calculates `100 × accumulated litres / accumulated kilometres`. This includes petrol consumed at idle and distance travelled electrically. It is not a simple average of instantaneous readings.

- Displays `--` until 100 metres of valid distance have been accumulated.
- Pauses outside GAUGES, during invalid data or gaps longer than four seconds; missing intervals are not extrapolated.
- Stored in RAM only; resets when the CYD restarts.
- Measures petrol consumption, not total energy efficiency (electricity is not included).

### Why HV power was removed

An earlier experimental version attempted to calculate regenerative / high-voltage battery power. The captured BMU response contained insufficient data to validate voltage and current decoding. V4 removed that gauge and its associated logic rather than display unreliable values. V5 fills the space with average trip consumption, without additional OBD requests.

## Compatibility and validation

| Item | Status |
|---|---|
| 2020 Mitsubishi Outlander PHEV | Standard gauges and BMU/MAF responses observed in vehicle tests of earlier revisions |
| UniCarScan (reported ELM327 v2.1) | Standard OBD-II communication observed |
| V-LINK (reported ELM327 v2.2) | Standard OBD-II communication and successful BMU/MAF diagnostic responses observed |
| `cyd2b` inverted ILI9341 | Target hardware; earlier revisions ran on the display |
| V5 | Source revision; compilation and in-vehicle validation not confirmed |

This is an experimental adaptation, not an official Mitsubishi product. The BMU polling is not gated by a Mitsubishi VIN check in V5; use this edition on the intended vehicle only. The original vehicle detection remains in place and may identify the Outlander as generic `Vehicle`. Other models, model years and display variants have not been validated with these changes. The standard diagnostic code reader is not a comprehensive Mitsubishi hybrid-system scanner.

## Credits and attribution

- **Grey-Lancaster** — original [CYD-OBD2 project](https://github.com/Grey-Lancaster/CYD-OBD2), dashboard, Bluetooth OBD-II communication, diagnostics, history, WiFi and OTA architecture; also [TouchWifiProvisioner](https://github.com/Grey-Lancaster/TouchWifiProvisioner).
- **Outlander PHEV adaptation** — developed through owner-led requirements and real-vehicle diagnostic testing, with ChatGPT-assisted firmware modifications and documentation.
- **Bodmer** — [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI).
- **PowerBroker2** — [ELMDuino](https://github.com/PowerBroker2/ELMduino).
- **Fabio** — [OBDIICodes](https://github.com/fabiovila/OBDIICodes), MIT License, Copyright (c) 2023 Fabio.
- **LVGL contributors** — [LVGL](https://github.com/lvgl/lvgl).
- **Ayush Sharma** — [ElegantOTA](https://github.com/ayushsharma82/ElegantOTA).

Thanks to the Outlander PHEV diagnostic community for sharing knowledge of Mitsubishi-specific battery data. Exact external PID-source attribution should be confirmed before publication.

This adaptation does not claim authorship of the upstream project. No upstream LICENSE file was present in the supplied original archive; confirm redistribution permissions with the original author before publishing the modified source. Preserve all applicable third-party notices.

## Original project features retained

| Tab | Function |
|---|---|
| GAUGES | Metric live readings and PHEV gauges described above |
| MORE | Inherited bank 2 trims, experimental GM transmission temperature, timing, MAF, manifold pressure and fuel level; unsupported values may show n/a |
| CODES | Stored and pending codes, history, freeze frames, read and clear controls |
| LINK | Vehicle/VIN, adapter, protocol, connection, readings per second, reconnect and touch calibration |

The original Hummer H3 photographs in `docs/img/` show upstream firmware, not the current PHEV dashboard.

### Trouble code details and history

- **Descriptions:** 2,068 SAE generic powertrain codes (P0, P2, P3) are built in, so no internet is needed. They come from [fabiovila/OBDIICodes](https://github.com/fabiovila/OBDIICodes) (MIT License, Copyright (c) 2023 Fabio) via `tools/make_dtc_db.py`, plus short names for common codes and a few network (U) codes. Manufacturer-specific codes (P1xxx, most B/C/U) only get a category.
- **History survives power-off.** It is stored in the ESP32's NVS, one entry per vehicle and code (up to 40; the oldest is dropped when full). Each entry keeps the first and last drive it was seen on, how many drives, and when codes were cleared. Clearing codes on the CYD does not delete the history: the codes stay, marked **Cleared**. A saved code the vehicle stops reporting for any other reason (cleared by another scan tool, battery disconnected, or dropped by the engine computer after clean drives) is marked **Gone**, with the drive it was noticed on. If it comes back it is Stored or Pending again. **ERASE** on the history screen does, after a confirmation.
- **Drives, not dates:** there is no clock, so a "drive" is one power-up during which the vehicle answered. The counter is kept per vehicle (by VIN, or by profile when the VIN isn't reported).
- **Freeze frame:** when stored codes are present, the CYD reads the snapshot the engine computer saved when the code set (Mode 02: RPM, speed, coolant, intake air, load, fuel trims) and keeps it with that code. "FF" in the list marks codes that have one.

The dot at the top right is green when data is arriving, amber when the adapter is connected but the vehicle isn't answering (key off), and red when Bluetooth is down.

## Home mode (WiFi)

Bring the CYD into the house to read its saved code history on your phone or computer, or to update it.

- **When it starts:** the CYD always tries the vehicle's adapter first. If it can't reach it 3 times in a row (about a minute), or you tap **WIFI** on the connect or adapter screen, it switches to home mode. Bluetooth is shut down and WiFi starts.
- **WiFi setup:** [TouchWifiProvisioner](https://github.com/Grey-Lancaster/TouchWifiProvisioner) (pinned dependency; see platformio.ini). The CYD joins a saved network, or shows the on-screen picker and keyboard the first time. It remembers up to 5 networks. The **WIFI** button on the home screen opens the picker again.
- **Web page:** `http://cyd-obd2.local` (or the IP shown on screen). It lists the saved code history for every vehicle, with full descriptions, status, drives and freeze frames. `/api/history` returns the same data as JSON.
- **Drive dates:** the CYD has no clock, so each vehicle's card has a **Date a drive** form: pick the drive number from the dropdown and its date from the calendar. Dates then show next to the drive numbers (first/last seen, cleared/gone) and in the JSON (`firstDate`, `lastDate`, `endedDate`). An empty date removes it.
- **Firmware updates over WiFi:** `http://cyd-obd2.local/update` (ElegantOTA). Upload the modified build’s `.pio/build/cyd2b/firmware.bin` (the app only, not a factory image). Settings and history are kept.
- **Back to the vehicle:** tap **VEHICLE**, or just power the CYD up in the vehicle. If no WiFi network is found for 3 minutes and nobody touches the screen, it restarts and tries the vehicle again.
- **Display settings** (on the web page): **Invert colours** (for a panel that shows a negative picture) and **Rotate 180°** (USB on the left; touch follows, no recalibration needed). They take effect at once and are remembered.

Flash layout (`partitions.csv`): two 1.94 MB app slots, so `/update` can install a new version while the current one runs.

## First start

1. **Touch calibration:** tap the 5 crosshairs. Hold a finger on the screen during startup to redo it later.
2. **Adapter scan:** with the ELM327 plugged in and the key ON, the CYD scans for 10 s. If exactly one device looks like an OBD adapter it is used automatically. Otherwise, tap yours in the list. The choice is remembered.
3. It pairs using PIN `1234`, or `0000` on the next try. Disconnect the adapter from your phone first: it accepts one connection at a time.
4. The first protocol search can take up to 30 s.

The Outlander uses CAN 11-bit, 500 kbit/s. Polling speed depends on the adapter and vehicle responses. Unsupported standard PIDs are skipped; PHEV requests are handled separately.

## Build and install

Install Visual Studio Code and the PlatformIO IDE extension. Extract the V5 project and open the directory directly containing `platformio.ini`. Connect the CYD using a USB data cable, then use the PlatformIO Core CLI or Project Tasks → cyd2b → General → Upload.

```sh
pio run -e cyd2b -t upload
```

For compilation without uploading:

```sh
pio run -e cyd2b
```

The OTA application image is `.pio/build/cyd2b/firmware.bin`. Close the serial monitor before flashing. For diagnostic output, run `pio device monitor -b 115200` and reset the CYD. The serial log includes PHEV requests, responses and provisional SOC.

The [original web installer](https://grey-lancaster.github.io/CYD-OBD2/) installs upstream firmware, **not this PHEV edition**. Original prebuilt binaries are not included in the modified source archive.

| Build | Board |
|---|---|
| `cyd2b` | 2.8-inch ILI9341, inverted colours (default, target hardware) |
| `cyd` | 2.8-inch ILI9341, normal colours |
| `cyd2usb` | 2.8-inch ST7789 |
| `cyd35` | 3.5-inch ST7796 480 × 320 |

Only the original ESP32 supports Bluetooth Classic; ESP32-S3/C3 boards are not compatible with this connection implementation. Other display targets are inherited from upstream and have not been tested for this edition.

PlatformIO uses `espressif32@6.10.0`, Arduino-ESP32 2.0.17, TFT_eSPI 2.5.43, ELMDuino 3.4.1, TouchWifiProvisioner (1.7.2 per configuration comment, pinned commit), LVGL 8.4.0 and ElegantOTA (pinned commit). See `platformio.ini` for exact dependencies.

## Modification history

| Revision | Changes |
|---|---|
| Metric edition | km/h and Celsius conversions, metric freeze-frame presentation, converted temperature thresholds, default `cyd2b` |
| Initial PHEV edition | Experimental SOC, HV power and fuel-rate gauges; aligned battery tiles |
| Diagnostic edition (V2) | Raw BMU logging, MAF fallback, shorter labels |
| V3 | Provisional SOC decoding based on captured BMU response; further battery-response investigation |
| V4 | Removed HV power and extra raw capture; retained SOC and instant fuel |
| V5 | Added estimated average trip petrol consumption in the lower-left tile |

## Power and safe use

Use a vehicle USB socket or suitable 12V USB adapter. Do not connect the CYD directly to the OBD port's 12V supply without a proper automotive buck converter. Test while parked; have a passenger observe readings during driving tests. The display is supplementary information, not a replacement for the vehicle's instruments or warnings.
