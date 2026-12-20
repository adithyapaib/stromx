# StromX — V-Strom Instrument Link

[![Platform](https://img.shields.io/badge/Platform-Android%2013%2B%20%28API%2033%2B%29-brightgreen.svg)](https://developer.android.com)
[![UI](https://img.shields.io/badge/UI-Jetpack%20Compose%20%7C%20Material%203-blue.svg)](https://developer.android.com/jetpack/compose)
[![Protocol](https://img.shields.io/badge/BLE-Bluetooth%20Low%20Energy-orange.svg)](FINDINGS.md)
[![License](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)

An open-source Android companion app for the **Suzuki V-Strom SX** (250 cc adventure tourer).

StromX connects directly over Bluetooth Low Energy (BLE) to the bike's instrument cluster without relying on the official Suzuki Ride Connect app. Built with a calm, iOS-style design system (Geist typeface, grouped cards and lists, light and pitch-black appearance modes), it renders high-contrast, sunlight-readable telemetry at a glance, provides intelligent self-learning fuel and range estimation, tracks rides and scheduled maintenance, and forwards Google Maps turn-by-turn navigation directly to the cluster's dot-matrix screen.

Protocol reverse-engineering notes, frame structures, and packet captures are documented in [FINDINGS.md](FINDINGS.md). Full UI design system (colours, type, components) is detailed in [DESIGN.md](DESIGN.md).

---

## Highlights

- **Direct Cluster Communication**: Communicates directly with the bike's GATT characteristics (`0xFFF0` service: `0xFFF1` write, `0xFFF2` notify) without cloud accounts or the proprietary Suzuki app.
- **Hidden Telemetry Unlocked**: Extracts and surfaces readings the stock app discards, including raw engine temperature reported in real time from byte 25.
- **iOS-style Interface**: A calm, iOS-flavoured interface: Geist type, grouped cards and lists, 56 dp minimum touch targets for gloves, and Auto / Light / Black appearance modes (pitch black for AMOLED).
- **Adaptive Fuel & Range Learning**: Because the cluster provides bar levels (1–6) rather than fuel consumption, StromX anchors to full fill-ups, learns the actual remaining fuel capacity corresponding to each gauge bar on your bike, and computes real-time fuel volume and range estimates with confidence intervals.
- **Turn-by-Turn Navigation Forwarding**: Automatically parses Google Maps navigation notifications and streams distance, direction arrows, and ETAs directly to the bike's dot-matrix display.
- **Always-on Ride Display**: Optional always-on ride display for AMOLED screens: pure black, thin digits, the layout drifts a few dp each minute against burn-in, and double-tap wakes the app.

---

## App Tabs & Features

| Tab | Key Features |
|---|---|
| **Ride** | **Live Telemetry**<br>• Big speed readout with trip A/B and a freshness indicator: numbers dim and warn when frames stop arriving.<br>• Fuel tile: 6-cell fuel gauge plus learned fuel volume and range estimate.<br>• Engine tile: engine temperature with status; the card turns blood red at 150 °C and says "Overheating · pull over".<br>• Top speed (all-time) and total km tiles.<br>• Find fuel (opens your maps app to search for petrol stations) / Log fill-up actions.<br>• Next service nudge when a reminder is due or due soon.<br>• Without the bike: a "Looking for your V-Strom" card with Connect. |
| **Trips** | **Ride Tracking & History**<br>• Start ride, or stop and save / discard the in-progress ride.<br>• Active ride card with elapsed time, distance and top speed.<br>• Monthly totals (km ridden, ride count, hours in the saddle).<br>• Ride list grouped by this week / earlier, with per-ride details (distance, time, average and top speed, fuel used) and delete. |
| **Garage** | **Fuel and Service in one tab** (segmented control).<br>• Fuel: economy (km/L) from full-tank fill-ups, average cost per km, this month cost, fill-up log (litres, cost, full tank vs top-up) with delete.<br>• Service: reminders counted down from odometer/calendar (Engine Oil, Oil Filter, Chain Care, Brake Pads, General Service), overdue/due-soon states, mark done, add reminder, delete. |
| **Settings** | **Configuration & Appearance**<br>• Bike pairing status, fuel tank size, forget bike.<br>• Cluster greeting name.<br>• Appearance (Auto / Light / Black), units (km / °C or mi / °F), keep screen on while riding.<br>• Always-on ride display with preview.<br>• Maps turns to cluster (with notification access grant).<br>• Version. |

Diagnostics is no longer a tab: open it from **Settings > Diagnostics** for the BLE link state, frames and raw logs.

---

## Cluster Telemetry & BLE Protocol

The V-Strom SX cluster transmits a 30-byte telemetry frame on GATT characteristic `0000fff2-0000-1000-8000-00805f9b34fb` every 5 seconds (±30 ms):

```
Byte Offset:   [0]    [1]    [2..4]    [5..10]    [11..16]   [17..22]   [23]   [24]     [25]     [26..27]   [28]       [29]
Payload:      0xA5   '7'     Speed     Odometer    Trip A     Trip B     'N'    Fuel     Engine    0xFF 0xFF  Checksum   0x7F
Format:       Start  Cmd     3 ASCII   6 ASCII     6 ASCII    6 ASCII    Sep    1..6     °C byte   Padding    Sum & FF   End
```

### Telemetry Breakdown

- **Speed (`[2..4]`)**: 3-digit ASCII integer in km/h (`000` to `199`).
- **Odometer (`[5..10]`)**: 6-digit ASCII integer in cumulative kilometres.
- **Trip A / Trip B (`[11..16]`, `[17..22]`)**: 6-digit ASCII integers in tenths of a kilometre (e.g., `008632` = 863.2 km).
- **Fuel Bars (`[24]`)**: ASCII character `'1'` through `'6'` corresponding to the LCD gauge bars.
- **Engine Temperature (`[25]`)**: Unsigned 8-bit integer (°C). Real-world ride data confirms this climbs from ambient (27 °C) to operating temperature (88–90 °C) and cools when stopped.
- **Checksum (`[28]`)**: For V-Strom SX models (`SBM01...` device name prefix), the cluster uses **Plain Sum** checksum mode:
  $$\text{checksum} = \left(\sum_{i=1}^{27} \text{byte}[i]\right) \ \& \ 0\text{xFF}$$
  *(Other Suzuki models use ones' complement `~sum & 0xFF`).*

### Downlink Commands (Phone → Cluster FFF1)

- **Command `'1'` (Navigation Step)**: Streams turn maneuver byte, distance to turn, unit (`M`/`K`), and ETA clock time parsed from Google Maps notifications.
- **Command `'1'` / `'5'` (Display Text)**: Dot-matrix text display updates.
- **Command `'6'` (Identity)**: Transmits rider name to the cluster upon establishing the BLE connection.

---

## Architecture & Project Structure

The project is built using modern Android Jetpack libraries: Kotlin Coroutines, StateFlow, Navigation, Material 3, and Compose.

```
app/src/main/java/com/adithyapaib/stromx/
├── MainActivity.kt               # Entry point, Bluetooth permission requests & lifecycle bindings
├── ble/                          # Bluetooth Low Energy protocol layer
│   ├── BleManager.kt            # Scanning, GATT connection lifecycle, MTU negotiation, CCCD subscription
│   ├── BleViewModel.kt          # BLE state container, error streams, telemetry Flow
│   ├── ClusterWriter.kt        # Serialized GATT writes to characteristic FFF1
│   ├── SuzukiChecksum.kt       # Plain-sum and ones'-complement checksum calculators
│   ├── SuzukiCommandPacket.kt  # Packet encoders for commands '1', '4', '6'
│   ├── SuzukiPacketParser.kt   # Strict 30-byte frame validator & parser
│   └── VStromTelemetry.kt      # Immutable telemetry data model
├── garage/                       # Persistent motorcycle stats & analytics
│   ├── Fuel.kt                  # Fuel fill-up entity & cost calculators
│   ├── FuelEstimator.kt         # Self-calibrating bar learning & remaining range estimator
│   ├── GarageStore.kt           # SharedPreferences JSON persistence for rides & maintenance
│   ├── GarageViewModel.kt       # Coordination between live telemetry, rides, fuel and services
│   ├── Maintenance.kt           # Service interval definitions & countdown logic
│   └── ServiceNotifier.kt      # Android notifications for upcoming/due maintenance
├── nav/                          # Google Maps navigation bridge
│   ├── GoogleMapsNotificationParser.kt # Extracts turns, distances, and ETAs from Maps notifications
│   ├── Maneuver.kt               # Maps instruction strings to Suzuki cluster icon codes
│   ├── MapsNotificationListener.kt     # Android NotificationListenerService implementation
│   ├── NavigationBus.kt          # Reactive broadcast bus decoupling nav events from BLE
│   └── NavigationController.kt   # Periodic transmission loop for turn frames
├── ride/                         # Ride recording & roadbook event recorder
│   ├── Rides.kt                 # Ride session tracker, trip distances, speed stats
│   └── Roadbook.kt              # Ride event recorder (start, connect, warm-up, stop, fuel drop)
├── settings/                     # User preferences
│   └── AppSettings.kt           # Units, appearance, keep screen on, rider name, paired bike
└── ui/                           # Jetpack Compose UI layer
    ├── StromXApp.kt            # Main scaffold, tab bar, always-on display, bottom sheets
    ├── Format.kt                # Number, distance, speed and age formatting helpers
    ├── Dates.kt                 # Date, clock and month formatting for the UI
    ├── components/              # Shared UI parts
    │   ├── Ui.kt                # Cards, grouped lists, segmented controls, switches, touch targets
    │   └── Icons.kt             # Tab and glyph icons
    ├── screens/                 # App screen implementations
    │   ├── RideScreen.kt
    │   ├── TripsScreen.kt
    │   ├── GarageScreen.kt
    │   ├── SettingsScreen.kt
    │   ├── DiagnosticsScreen.kt
    │   ├── AodScreen.kt        # Always-on ride display
    │   └── Sheets.kt          # Fill-up and add-reminder bottom sheets
    └── theme/                   # Design tokens (Color, Theme, Type)
```

---

## Design System

StromX implements a calm, iOS-flavoured design system. The source of truth for the code is `app/src/main/java/com/adithyapaib/stromx/ui/theme/` (colours, type, theme) and `ui/components/` (shared parts); [DESIGN.md](DESIGN.md) summarises the rules.

- **iOS grouped lists and large titles**: cards with 22 dp radius (tiles 18 dp), no shadows; grouped lists inset with hairline dividers and explanatory footers; segmented control for Fuel/Service, Units and Appearance; Material switches tinted electric blue; every tappable row or button is at least 56 dp tall, for gloves.
- **Colour**: five brand colours plus a few derived shades — white `#FFFFFF`, silver light `#EDEEEB`, heather gray `#CCC7BF`, dark night `#31393C`, electric blue `#2391FF`, blue text `#1A62B0`, slate `#5E6669`, blood `#8A0303`. Light mode uses a silver-light background with white cards; Black mode uses true `#000000` for AMOLED.
- **Type**: Geist (variable, bundled, SIL OFL) throughout, sized like iOS text styles; every number that changes while riding uses tabular figures.
- **One signal only**: the engine card turns blood red at 150 °C and says "Overheating · pull over" (with a haptic buzz); colour is never the only signal.
- **Motion**: only state changes move — the engine card fades to red over 400 ms, and the Bluetooth rings pulse while scanning. No splash animation.

---

## Getting Started

### Prerequisites

- **Android Device**: Android 13.0 (API 33) or higher with Bluetooth Low Energy support.
- **Java Development Kit**: JDK 17 or newer (JDK 21 recommended).
- **Android SDK**: Platform API 36 (build-tools 36.0.0).

### Building from Source

Clone the repository and build using Gradle:

```bash
# Clone the repository
git clone https://github.com/adithyapaib/stromx.git
cd stromx

# Make gradlew executable
chmod +x gradlew

# Run unit tests
./gradlew :app:testDebugUnitTest

# Assemble debug APK
./gradlew :app:assembleDebug
```

The resulting APK will be generated at:
`app/build/outputs/apk/debug/app-debug.apk`

### Device Setup & Pairing

1. **Permissions**: On initial launch, grant the Bluetooth permissions (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`).
2. **Cluster Auto-Discovery**:
   - Turn on the bike's ignition.
   - StromX connects on its own when a V-Strom SX is near.
   - Once connected, the app pairs and remembers your bike.
3. **Turn-by-Turn Navigation Setup**:
   - Go to **Settings > Navigation**.
   - Turn on "Send Maps turns to cluster" and grant notification access if asked.
   - Start navigation in Google Maps; turns and ETAs appear on the bike's dot-matrix display.
4. **Always-on Ride Display** (optional): in **Settings > Always-on ride display**, enable it to show a pure-black ride display on AMOLED screens; double-tap to wake.

---

## Unit Testing

StromX includes test suites verifying protocol parsing, checksum calculations, and analytics:

```bash
./gradlew :app:testDebugUnitTest
```

Key test coverage includes:
- `SuzukiPacketParserTest`: Validates frames across real 110-frame capture logs from the V-Strom SX (speed, odometer, trip A/B, engine temp byte 25, checksum validation).
- `SuzukiChecksumTest`: Tests plain-sum and ones'-complement algorithms against edge cases and golden frames.
- `SuzukiCommandPacketTest`: Verifies byte positioning for dot-matrix text and navigation maneuver frames.
- `ClusterWriterTest`: Verifies serialized GATT writes to characteristic FFF1.
- `FuelEstimatorTest`: Tests adaptive learning of fuel gauge bar levels, countdown math, and range prediction bounds.
- `GoogleMapsNotificationParserTest`: Verifies parsing of current and legacy Google Maps Android notification layouts.
- `RidesTest`, `GarageMathTest`, `RoadbookRecorderTest`: Validates ride distance recording, time calculations, maintenance countdown thresholds, and roadbook event rules (start, connect, warm-up, stop, fuel drop).

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

### Third-Party Credits & Assets
- **Geist**: SIL Open Font License (OFL).
