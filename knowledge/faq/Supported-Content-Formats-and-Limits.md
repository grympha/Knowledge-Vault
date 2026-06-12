---
tags: [faq, content-formats, file-limits, media, upload]
category: faq
---

# Supported Content Formats and File Limits

Reference guide for all supported file types, formats, encoding specifications, and upload limits across LMX Content platforms.

## Supported File Types (All Platforms)

| Type | Formats | Notes |
|------|---------|-------|
| **Image** | `.jpg`, `.jpeg`, `.png`, `.gif` | GIF supported but not recommended for large loops |
| **Video** | `.mp4` (primary), `.mov`, `.avi`, `.webm`, `.wmv`, `.mkv` | Platform support varies — see table below |
| **Audio** | `.mp3`, `.wav` | Background audio; not standalone schedule item |
| **Document** | `.pdf` | Rendered as static slides |
| **HTML** | `.html`, `.zip` | HTML5 only; ZIP must contain `index.html` at root |

## Supported Video Formats by Platform

| Platform | MP4 | MOV | WEBM | WMV | MKV | AVI |
|----------|:---:|:---:|:----:|:---:|:---:|:---:|
| Windows 10/11 | ✅ | ✅ | ✅ | ✅ | — | — |
| Linux (Ubuntu 18.04+) | ✅ | ✅ | ✅ | — | — | — |
| Android 11+ | ✅ | — | — | — | ✅ | — |
| LG webOS | ✅ | — | — | — | — | — |
| BrightSign | ✅ | — | — | — | — | — |

> **Recommendation:** Upload all video content as `.mp4` (H.264) for broadest compatibility across all platforms.

## Supported Image Formats by Platform

| Platform | JPG/JPEG | PNG | GIF |
|----------|:--------:|:---:|:---:|
| Windows 10/11 | ✅ | ✅ | ✅ |
| Linux | ✅ | ✅ | ✅ |
| Android 11+ | ✅ | ✅ | ✅ |
| LG webOS | ✅ | ✅ | ✅ |
| BrightSign | ✅ | ✅ | ✅ |

## Recommended Video Encoding Specifications

| Setting | Recommended Value | Notes |
|---------|-----------------|-------|
| Codec | H.264 (AVC) | Widest platform support |
| Container | MP4 | Required for most non-Windows platforms |
| Resolution | 1920×1080 (Full HD) | Match to player output resolution |
| Frame rate | 25 fps or 30 fps | Higher frame rates increase file size |
| Bitrate | 5–15 Mbps | Higher bitrates increase sync time |
| Audio | AAC stereo, 44.1 kHz | Remove audio if not needed to reduce file size |

> For LED screens: match resolution to player output (not LED panel size) — see [[Programmatic-Resolution-Mismatch]]

## Recommended Image Specifications

| Setting | Recommended Value |
|---------|-----------------|
| Format | JPG or PNG |
| Resolution | Match screen output resolution |
| File size | Under 5 MB |
| Colour profile | sRGB |

## HTML / ZIP Requirements

- Must contain `index.html` at the root of the ZIP archive
- Use relative paths only (no absolute URLs that may be blocked)
- Optimise embedded assets; avoid large embedded videos or heavy JavaScript frameworks
- Test on the target device type before deployment — LG webOS has limited HTML support
- For programmatic HTML creatives, verify format support per platform — see [[Device-Platform-Technical-Requirements]]

## File Size Guidelines

| File Type | Recommended Max | Notes |
|-----------|----------------|-------|
| Video | 500 MB per file | Larger files increase sync time significantly |
| Image | 5 MB per file | Compress before upload |
| ZIP / HTML | 100 MB | After compression; unzipped footprint may be larger |
| PDF | 50 MB | Multi-page PDFs may render slowly on low-end devices |

> There is no hard per-file upload limit enforced by the CMS UI, but large files substantially increase sync time and device storage consumption. For bandwidth-constrained sites, keep videos under 200 MB.

## Storage Types Reminder

| Storage Level | Who Can Access |
|--------------|---------------|
| Tenant Storage | All users in the tenant |
| Network Storage | Users with access to that network |
| Common Storage | All users in the tenant (read) |

For details on storage organisation: [[Storage-Overview]]

## Related Notes

- [[Storage-Overview]]
- [[MW-Content-System-Requirements]]
- [[Device-Platform-Technical-Requirements]]
- [[Programmatic-Resolution-Mismatch]]
- [[Storage-Exhaustion-RCA]]
- [[How-to-Delete-Content-in-Storage]]
