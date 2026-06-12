---
tags: [customer-training, adb, android-tv, wifi, termux]
category: customer-training
source: ADB+Over+Wi-Fi+for+Unrooted+Android+TV+(Termux+Method).doc
---

# ADB Over Wi-Fi — Unrooted Android TV (Termux Method)

Connects to an unrooted Android TV over Wi-Fi using Termux on the TV, then a Windows PC for ADB commands.

## Prerequisites

- Android TV and PC on the **same Wi-Fi network**
- Access to the TV remote
- **Termux** installed on the TV
- **Platform Tools** installed on your PC
- TV firmware with ADB service pre-enabled by manufacturer

---

## Step 1 — Check ADB Status in Termux (on TV)

Open Termux on the TV and run:

```bash
# Check root access
su
# If you see # → root access. If "su: not found" → no root.

# Check if ADB is listening on port 5555
netstat -tnlp | grep 5555
# :::5555 → IPv6 only; 0.0.0.0:5555 → IPv4

# Get TV IP address
ip addr show wlan0
# Look for: inet 192.168.x.x/24
```

---

## Step 2 — Connect from PC

Open Command Prompt → navigate to platform-tools folder:

```cmd
cd "C:\Users\<YourName>\Downloads\platform-tools-latest-windows\platform-tools"

# Test reachability
ping 192.168.0.216

# Connect via ADB
adb connect 192.168.0.216:5555
```

**Expected outputs:**
- `connected to 192.168.0.216:5555` → success
- `already connected` → already connected
- `connection refused` → reboot TV and recheck ADB status in Termux

### Check Authorization
```cmd
adb devices
```
- `device` → authorized and ready
- `unauthorized` → approve the prompt on TV (check "Always allow")

---

## Step 3 — Test ADB Control

```bash
adb shell          # Open remote shell (prompt: shell@<device>:/ $)
adb shell pm list packages
adb shell screencap -p /sdcard/screen.png
adb pull /sdcard/screen.png
```

---

## Optional: Mirror TV Screen (Scrcpy)

Download [scrcpy](https://github.com/Genymobile/scrcpy), then run:
```bash
scrcpy
```

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| `unauthorized` | Debugging prompt not approved | Revoke authorizations, reconnect |
| `connection refused` | ADB daemon not active | Reboot TV and retry Termux check |
| `offline` | Temporary state | Disconnect/reconnect |
| IP changes | DHCP assigned new address | Set static IP in TV network settings |

## Related Notes

- [[ADB-Connect-to-Android-Devices]]
- [[Android-APK-Troubleshooting]]
- [[AnyDesk-Remote-Access]]
