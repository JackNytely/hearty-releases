# Hearty - Heart Rate Monitor

**Hearty** is a beautiful, feature-rich Windows desktop application for monitoring heart rate data from Bluetooth Low Energy (BLE) devices in real-time. Built with .NET MAUI and Blazor, Hearty provides a modern, responsive interface for tracking your heart rate with support for a wide range of devices.

## What is Hearty?

Hearty is a cross-platform heart rate monitoring application that connects to BLE-compatible heart rate devices and displays real-time heart rate data through customizable, animated visualizations. Whether you're using a chest strap, smart watch, or fitness tracker, Hearty provides a unified interface for monitoring your heart rate during workouts, meditation, or daily activities.

## Key Features

### 🔌 Device Support
- **Smart Watches**: Apple Watch, Samsung Galaxy Watch, Fitbit, Amazfit, Xiaomi, Huawei, and more
- **Fitness Trackers**: Garmin devices (Vivosmart, Vivoactive, Forerunner, Fenix, etc.), fitness bands
- **Heart Rate Monitors**: Chest straps from Polar, Wahoo, Scosche, Coospo, and other manufacturers
- **Automatic Device Detection**: Intelligently identifies and prioritizes compatible devices during scanning

### 📊 Real-Time Monitoring
- Live heart rate display with BPM (beats per minute) updates
- Heart rate zone indicators (Resting, Light, Moderate, Vigorous, Maximum)
- Real-time data visualization through animated displays
- Connection status and signal strength monitoring

### 🎨 Customizable Animations
- **Built-in Animations**: Multiple pre-designed heart rate visualizations
  - Pulse Animation: Animated heart with BPM display
  - Rhythm Animation: EKG-style bar visualization
- **Custom Animation Editor**: Create your own HTML/CSS animations with live preview
- **Animation Library**: Manage and organize all your custom animations
- **Animation Preview**: Test animations before setting them as active

### 🎥 OBS Integration
- **Browser Source Support**: Display heart rate animations in OBS Studio
- **Single Static URL**: One URL that dynamically serves the currently active animation
- **Auto-Refresh**: Browser source automatically updates when animations change
- **Copy-to-Clipboard**: Easy URL sharing for OBS setup

### 🌐 WebSocket Broadcasting
- **Real-Time Data Streaming**: Broadcast heart rate data to external applications
- **WebSocket Server**: Built-in local WebSocket server for real-time data access
- **Configurable Port**: Customize the WebSocket server port
- **Connection Status**: Monitor connected clients in real-time

### ⚙️ Advanced Features
- **Auto-Reconnect**: Automatically reconnects to your device if connection is lost
- **Device Persistence**: Remembers your last connected device
- **Settings Persistence**: All preferences saved between sessions
- **Update Notifications**: Automatic checks for new versions
- **Modern UI**: Beautiful, dark-themed interface with smooth animations

## How It Works

### 1. Device Discovery
Hearty scans for nearby BLE devices using the standard Bluetooth Heart Rate Service (UUID: 0x180D). The application intelligently identifies compatible devices by:
- Checking for the Heart Rate Service in device advertisements
- Analyzing device names for known brands and models
- Classifying devices as Smart Watches, Fitness Trackers, or Heart Rate Monitors

### 2. Connection & Data Streaming
Once connected to a device:
- Hearty subscribes to heart rate measurement notifications
- Receives real-time BPM data, contact status, energy expended, and RR-intervals
- Parses data according to the Bluetooth Heart Rate Profile specification
- Updates the UI with current heart rate information

### 3. Animation System
- **Built-in Animations**: Pre-configured animations that respond to BPM changes
- **Custom Animations**: User-created HTML/CSS animations stored locally
- **Active Animation**: Only one animation can be active at a time
- **OBS Integration**: Active animation is served via HTTP for OBS browser sources

### 4. Data Broadcasting
- **WebSocket Server**: Local server broadcasts heart rate data in JSON format
- **HTTP Server**: Serves the OBS browser source page with auto-refresh capability
- **Event-Driven**: Uses WebSocket messages to notify clients of animation changes

### 5. Persistence & Settings
- **Local Storage**: All settings and custom animations stored in `%LocalAppData%\Hearty\`
- **Auto-Save**: Settings automatically saved when changed
- **Device Memory**: Remembers last connected device for quick reconnection

## Technical Details

### Architecture
- **Framework**: .NET MAUI (Multi-platform App UI)
- **UI Technology**: Blazor (Razor Components)
- **Styling**: Tailwind CSS (via CDN)
- **BLE Implementation**: Windows.Devices.Bluetooth APIs
- **Platform**: Windows 10/11 (x64)

### Data Format
Heart rate data includes:
- **BPM**: Beats per minute (8-bit or 16-bit)
- **Contact Status**: Sensor contact detection
- **Energy Expended**: Total energy in kilojoules (if available)
- **RR-Interval**: Time between heartbeats in milliseconds (if available)
- **Timestamp**: Unix timestamp in milliseconds

### WebSocket Message Format
```json
{
  "type": "heartrate",
  "data": {
    "bpm": 72,
    "contactStatus": "Contact",
    "energyExpendedKJ": 0.0,
    "rrInterval": 833.0,
    "timestamp": 1705747200000,
    "zone": "Light"
  }
}
```

## Installation

1. Download the latest release from the [Releases](https://github.com/JackNytely/hearty-releases/releases) page
2. Run the `Hearty.Setup.msi` installer
3. Follow the installation wizard
4. Launch Hearty from the Start Menu or Desktop shortcut

## Usage

1. **Start Scanning**: Click "Scan for Devices" to discover nearby BLE heart rate devices
2. **Connect**: Select your device from the list and click to connect
3. **Monitor**: View real-time heart rate data and animations
4. **Customize**: Create custom animations in the Animations Editor
5. **OBS Setup**: Copy the OBS URL and add it as a browser source in OBS Studio

## System Requirements

- **OS**: Windows 10 (version 19041.0 or later) or Windows 11
- **Architecture**: x64 (64-bit)
- **Bluetooth**: Bluetooth 4.0 or later with BLE support
- **RAM**: 100 MB minimum
- **Storage**: 50 MB for installation

## Privacy & Data

- **No Cloud Storage**: All data stays on your local machine
- **No Telemetry**: Hearty does not collect or transmit any usage data
- **Local Only**: WebSocket and HTTP servers run locally (127.0.0.1)
- **Proprietary Software**: Source code is proprietary and confidential

## Support

For issues, feature requests, or questions:
- Check the [Issues](https://github.com/JackNytely/hearty/issues) page
- Review the documentation in the main repository

## License

**Proprietary License** - Copyright (c) 2026 JackNytely. All rights reserved.

Hearty is proprietary software. You are granted a limited, non-exclusive, non-transferable license to use the Software for personal or commercial purposes, subject to the following restrictions:

- **You may NOT**: Copy, modify, redistribute, reverse engineer, decompile, or create derivative works
- **You may**: Use the Software for personal or commercial purposes in accordance with the license terms

This software is provided "as is" without warranty of any kind. See the full license agreement included with the installer for complete terms and conditions.

---

**Version**: 0.0.2  
**Repository**: [hearty-releases](https://github.com/JackNytely/hearty-releases)  
**Developer**: JackNytely
