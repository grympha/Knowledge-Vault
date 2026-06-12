---
tags: [customer-training, adb, android, debugging, remote-access]
category: customer-training
source: ADB+Connect+PC+to+Android+devices.doc
---

# ADB — Connect PC to Android Devices

Android Debug Bridge (ADB) allows remote connection to Android devices for debugging, file transfer, and issuing commands.

## Option 1 — From a PC

### Step 1: Enable Developer Options & USB Debugging on Android

1. Go to **Settings → About phone**
2. Tap **Build number** 7 times to enable Developer Mode
3. Go to **Settings → Developer options**
4. Enable **USB Debugging**

### Step 2: Install ADB on Your Computer

**Windows:**
- Download platform-tools from Google's official site
- Extract and open in terminal (cmd or PowerShell)

**Mac/Linux:**
```bash
sudo apt install adb          # Ubuntu/Debian
brew install android-platform-tools  # macOS
```

### Step 3: Connect via USB

```bash
adb devices
```
Allow USB debugging when prompted on the phone.

### Step 4: Connect via Wi-Fi

**Using USB first (recommended):**
```bash
adb tcpip 5555
# Find phone IP in Settings > About Phone > Status
adb connect <DEVICE_IP>:5555
adb devices
```

**Direct Wireless (Android 11+):**
1. Enable **Wireless Debugging** in Developer Options
2. Tap **Pair device with QR code** or **Pair using code**
3. On PC: `adb pair <DEVICE_IP>:<PORT>`

### Common ADB Commands

| Command | Purpose |
|---------|---------|
| `adb devices` | List connected devices |
| `adb install app.apk` | Install APK |
| `adb uninstall com.example.app` | Uninstall app |
| `adb reboot` | Reboot device |
| `adb shell` | Open remote shell |

---

## Option 2 — Using Termux on Android

Install ADB directly on the Android device via Termux.

```bash
pkg update && pkg upgrade
pkg install android-tools
```

### Connect Wirelessly from Termux (Android 11+)

1. Enable **Wireless Debugging** in Developer Options
2. Pair: `adb pair <DEVICE_IP>:<PORT>`
3. Connect: `adb connect <DEVICE_IP>:5555`

---

## Scrcpy — Mirror & Control Android Screen on PC

[Scrcpy](https://github.com/Genymobile/scrcpy) mirrors and controls an Android device from a PC.

**Install:**
```bash
# Windows: download from GitHub Releases
sudo apt install scrcpy -y    # Linux
brew install scrcpy            # macOS
```

**Connect via USB:**
```bash
scrcpy
```

**Wireless (after ADB Wi-Fi setup):**
```bash
adb connect <DEVICE_IP>:5555
scrcpy
```

## Related Notes

- [[ADB-Over-WiFi-Unrooted-Android-TV]]
- [[AnyDesk-Remote-Access]]
- [[Android-APK-Troubleshooting]]
- [[Devices-Offline-but-Playing-Content]]
