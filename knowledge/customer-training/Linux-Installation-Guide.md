---
tags: [customer-training, installation, linux, ubuntu, cms]
category: customer-training
source: LMX+Content+Linux+Installation+Guide.doc
---

# LMX Content Linux Installation Guide

> **Note:** The Linux version may not be actively maintained. Best compatibility: **Ubuntu 22.04 LTS**

## Steps

### 1. Download / Copy File

Place the AppImage file into desired directory:
- `~/Downloads/`
- `/home/user/LMX/`

### 2. Open Terminal

Navigate to file location:
```bash
cd ~/Downloads
```

### 3. Grant Execute Permission

```bash
chmod +x mac-media-player-1.0.35_SR.AppImage
```

### 4. Launch the Application

```bash
./mac-media-player-1.0.35_SR.AppImage
```

### 5. Pair Device with CMS

1. Copy the verification code from the app
2. Create device in CMS
3. Pair device using the code

### 6. Optional — Create Desktop Shortcut

```bash
nano ~/.local/share/applications/lmxcontent.desktop
```

Example content:
```ini
[Desktop Entry]
Name=LMX Content
Exec=/home/user/Downloads/mac-media-player-1.0.35_SR.AppImage
Icon=utilities-terminal
Type=Application
Categories=Utility;
```

### 7. Optional — Auto Launch on Startup

Go to **Startup Applications** and add:
```
/path/mac-media-player-1.0.35_SR.AppImage
```

## Common Linux Issues

| Issue | Fix |
|-------|-----|
| Permission denied | Run `chmod +x` |
| App not launching | Install `libfuse2` |
| Black screen | GPU acceleration issue |
| Verification not showing | Check firewall/network |

### Fix for AppImage Not Opening (Ubuntu 22/24)

```bash
sudo apt install libfuse2
```

## Quick Reference Commands

```bash
chmod +x mac-media-player-1.0.35_SR.AppImage
./mac-media-player-1.0.35_SR.AppImage
```

## Related Notes

- [[Download-MW-Content-App]]
- [[Installation-Guide-Android-Windows]]
- [[Linux-Installation-Troubleshooting]]
- [[Recommended-Linux-Devices]]
