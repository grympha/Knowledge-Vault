---
tags: [troubleshooting, linux, installation, appimage]
category: troubleshooting
source: LMX+Content+Linux+Installation+Guide.doc
---

# Linux Installation Troubleshooting

Common issues and fixes for the LMX Content AppImage on Linux (Ubuntu).

## Common Issues

| Issue | Fix |
|-------|-----|
| **Permission denied** | Run `chmod +x <filename>.AppImage` |
| **App not launching** | Install `libfuse2` — see below |
| **Black screen on launch** | GPU acceleration issue — try SR build (Software Render) |
| **Verification code not showing** | Check firewall/network settings |

## Fix for AppImage Not Opening (Ubuntu 22/24)

The most common issue on Ubuntu 22.04 and 24.04 — install `libfuse2`:

```bash
sudo apt install libfuse2
```

## Additional Notes

- The Linux version may **not be actively maintained**
- **Recommended:** Ubuntu 22.04 LTS for best compatibility
- The `.AppImage` format is portable and easy to test, but may need manual updates

## Related Notes

- [[Linux-Installation-Guide]]
- [[Download-MW-Content-App]]
- [[Recommended-Linux-Devices]]
