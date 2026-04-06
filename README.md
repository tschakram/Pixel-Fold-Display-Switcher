# Pixel-Fold-Display-Switcher
A known bug in the Sensor HAL causes the hinge angle sensor to deliver **zero events** to the Android framework after booting into the OS. The `FoldableDeviceStateProvider` continuously throws `IllegalStateException: Have not received sensor event`, and the outer display never activates.
**Affected builds:** 2025091900, 2026040300, 2026040301 (and likely others)

**Symptoms:**
- Outer display stays black after boot (inner display works normally)
- Folding/unfolding the device has no effect
- Outer display shows Google/GrapheneOS logos during boot → hardware is fine
- Display switching works correctly in recovery mode → software bug confirmed

**Tracked in:**
- [GrapheneOS Issue #6194](https://github.com/GrapheneOS/os-issue-tracker/issues/6194) (closed as upstream)
- [GrapheneOS Issue #7565](https://github.com/GrapheneOS/os-issue-tracker/issues/7565) (closed as duplicate)

## The Workaround

The display hardware and the device state framework are fully functional — only the automatic sensor-driven state detection is broken. Manually setting the device state via `adb shell cmd device_state state 0` instantly activates the outer display.

This repo provides Termux scripts and home screen widgets to switch between inner and outer display with a single tap.

## Requirements

- **Pixel Fold** (felix) running GrapheneOS
- **Termux** — install from [F-Droid](https://f-droid.org/packages/com.termux/) (NOT from Play Store)
- **Termux:Widget** — install from [F-Droid](https://f-droid.org/packages/com.termux.widget/)
- **Wireless Debugging** enabled in Developer Options
- A Wi-Fi connection (required only for initial ADB pairing after each reboot)

## Installation

### 1. Install ADB in Termux

```bash
pkg update && pkg install android-tools
```

### 2. Initial ADB Pairing (one-time setup)

Enable **Wireless Debugging** in Developer Options, then tap **"Pair device with pairing code"**.

In Termux:

```bash
adb pair localhost:PORT PAIRING-CODE
```

Replace `PORT` and `PAIRING-CODE` with the values shown on screen.

### 3. Install the scripts

```bash
mkdir -p ~/.shortcuts

cat > ~/.shortcuts/ADB-Connect.sh << 'EOF'
#!/bin/bash
echo "Oeffne Wireless Debugging und gib den Port ein:"
read -p "Port: " PORT
adb kill-server
adb connect localhost:$PORT
sleep 1
if adb devices 2>/dev/null | grep -q "device$"; then
    echo "ADB verbunden!"
else
    echo "Fehlgeschlagen. WLAN und Wireless Debugging aktiv?"
fi
EOF

cat > ~/.shortcuts/Display-Aussen.sh << 'EOF'
#!/bin/bash
if ! adb devices 2>/dev/null | grep -q "device$"; then
    echo "ADB nicht verbunden! Erst ADB-Connect ausfuehren."
    exit 1
fi
adb shell cmd device_state state 0
echo "Display: AUSSEN"
EOF

cat > ~/.shortcuts/Display-Innen.sh << 'EOF'
#!/bin/bash
if ! adb devices 2>/dev/null | grep -q "device$"; then
    echo "ADB nicht verbunden! Erst ADB-Connect ausfuehren."
    exit 1
fi
adb shell cmd device_state state reset
echo "Display: INNEN"
EOF

chmod +x ~/.shortcuts/*.sh
```

### 4. Add widgets to home screen

1. Long-press on the home screen → **Widgets**
2. Find **Termux:Widget** and drag it to the home screen
3. Three scripts will appear: **ADB-Connect**, **Display-Aussen**, **Display-Innen**

## Usage

### After every reboot:

1. Turn on **Wi-Fi**
2. Enable **Wireless Debugging** (Developer Options)
3. Tap the **ADB-Connect** widget → enter the port shown in Wireless Debugging settings
4. Turn off Wi-Fi (optional — ADB connection persists until next reboot)

### Switching displays:

- Tap **Display-Aussen** → activates the outer display
- Tap **Display-Innen** → resets to default (inner display)

## How it works

The scripts use `adb shell cmd device_state` to manually override the fold state:

| Command | Effect |
|---|---|
| `cmd device_state state 0` | Forces state `CLOSED` → outer display activates |
| `cmd device_state state reset` | Resets to automatic detection (inner display, since sensor is broken) |

The Pixel Fold supports these device states:

| State | Name | Description |
|---|---|---|
| 0 | CLOSED | Outer display active |
| 1 | HALF_OPENED | Partially folded |
| 2 | OPENED | Inner display active |
| 3 | REAR_DISPLAY_STATE | Rear display mode |
| 4 | CONCURRENT_INNER_DEFAULT | Both displays |
| 5 | REAR_DISPLAY_OUTER_DEFAULT | Outer display with camera viewfinder |

## Diagnostic Evidence

The bug is confirmed as a software issue in the Sensor HAL:

- **Recovery mode:** Display switching works perfectly → hardware is functional
- **`cmd device_state state 0`:** Instantly activates outer display → display pipeline is intact
- **Logcat:** `FoldableDeviceStateProvider` reports `Hinge Angle (wake-up) : null` continuously
- **dumpsys sensorservice:** Sensor registered with 3 connections, all `result=OK`, but zero events delivered
- **OTA re-install:** Does not fix the issue → not a corrupted update
- **Cold boot / warm reboot:** Does not fix the issue → persistent HAL bug

## Limitations

- Requires Wi-Fi + Wireless Debugging for ADB connection after each reboot
- No automatic display switching when folding/unfolding — must switch manually via widgets
- ADB connection does not survive a device reboot
- Port changes on every Wireless Debugging restart, must be entered manually (no root = no way to read it programmatically)

## Contributing

If you find a way to auto-detect the Wireless Debugging port without root, or a method to keep ADB alive without Wi-Fi, please open a PR.

## License

MIT
