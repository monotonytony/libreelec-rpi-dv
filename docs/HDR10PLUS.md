# HDR10+ output on the Raspberry Pi 5

This tree carries HDR10+ (SMPTE ST 2094-40, dynamic HDR) output for Kodi on
LibreELEC 13 / Kodi 22 (Piers) on the Raspberry Pi 5, alongside the Dolby
Vision and VRR work already present in this repository.

HDR10+ is carried by the HDMI vendor-specific InfoFrame (OUI `90-84-8B`),
whose payload changes with every scene. The patches pick the capability up
from the sink's EDID, expose a DRM connector blob property, and let Kodi
re-pack and push the InfoFrame from each picture's dynamic metadata.

## Tested setup

| Part | Model |
|---|---|
| Media player | Raspberry Pi 5, 8 GB |
| HDMI passthrough / light sync | Philips Hue Play HDMI Sync Box 8K |
| Soundbar | Sennheiser Ambeo Max |
| Projector | Samsung The Premiere LSP9T (ultra-short-throw, 4K) |
| Software | LibreELEC 13.0-devel (`devel-20261220210447-121a0ea`), Kodi 22.0-RC2 (Piers), Linux 7.4.0-rc2 |

Audio path: ALSA HDMI `vc4hdmi0` straight to the LSP9T (no PulseAudio),
passthrough for AC3, EAC3, DTS core (DTS-HD core fallback) and TrueHD/Atmos.
Display refresh rate is adjusted to the video on start/stop (23.976 Hz for
23.976 fps content) by the default Kodi setting.

## What the patches do

| Where | Change |
|---|---|
| `projects/RPi/patches/linux/0009-drm-Add-HDR10PLUS_VSIF-HDR10-plus-dynamic-metadata.patch` | DRM: add the `HDR10PLUS_VSIF` (blob) connector property, store the payload in `drm_connector_state.hdr10plus_vsif`, pack the HDR10+ vendor InfoFrame (`drm_hdr10plus_hdmi_infoframe_pack`), and keep the normal HDMI VSIF off while HDR10+ is set |
| `projects/RPi/patches/linux/0010-drm-hdmi-HDR10-plus-vendor-infoframe-on-vc4.patch` | vc4 HDMI: attach the property, write the vendor InfoFrame on every atomic commit that carries a new HDR10+ payload, and restore the normal VSIF when HDR10+ stops |
| `projects/RPi/devices/RPi5/patches/kodi/0056-GBM-Report-HDR10-plus-from-the-EDID-and-the-connector.patch` | Kodi: libdisplay-info reports the HDR10+ block from the EDID; `CWinSystemGbm::GetDisplayHDRCapabilities()` adds HDR10+ when the sink advertises it and the connector has `HDR10PLUS_VSIF`; HDR10+ joins the allowed HDR formats |
| `projects/RPi/devices/RPi5/patches/kodi/0057-VideoPlayer-HDR10-plus-vendor-InfoFrame-of-each-picture.patch` | Kodi: `HDR10PlusVsif.h` builds the 27-byte VSIF from `AVDynamicHDRPlus` (OUI `8b 84 90`); the DRMPRIME decoder fills `picture.hdr10PlusVsif` from the `AV_FRAME_DATA_DYNAMIC_HDR_PLUS` side data; the renderer sets/clears the connector blob as the scene metadata changes |

The Dolby Vision tunnel keeps priority when a stream carries both: the
renderer clears the HDR10+ blob while Dolby Vision is active.

On the tested setup, hybrid Dolby Vision + HDR10+ files also play with the
HDR10+ fallback as expected: no slowdown, no stutter, no artefacts and no
bug observed during playback, seeking or refresh-rate switching.

Build as usual:

```sh
PROJECT=RPi DEVICE=RPi5 ARCH=aarch64 make image
```

Install with the image, or copy its `.tar` to `/storage/.update/` and reboot.

## Evidence

### Kodi — Player information (press O while a video plays)

```
Input            HDR10
                 Dolby TrueHD / Atmos · 7.1
SOURCE METADATA  HDR10+
                 Target display    400 nits
                 MaxSCL R / G / B  531 / 572 / 410 nits
                 Average MaxRGB    57.9 nits
                 Bezier curve      knee 0.042, 0.059 · 9 anchors
Output           3840x2160 / 23.976 Hz
```

![Kodi Player information: HDR10+ source metadata](hdr10plus/player-process-info.png)

### Projector — OSD

`3840x2160 / 24p Input Signal Plus` — **HDR10+** — `UHD`, with the Kodi
Player information panel behind it showing the HDR10+ source metadata.

![Samsung LSP9T OSD showing HDR10+](hdr10plus/lsp9t-hdr10plus.jpg)

### Logs (Kodi, debug logging on)

```
[display-info] hdr10+: version 1, peak 0 nits, full frame peak 0 nits
SetHDR10Plus(...): setting connector HDR10PLUS_VSIF
Display resolution ADJUST : 3840x2160 @ 23.976000 Hz (31) (weight: 0.000)
CAEStreamParser::SyncTrueHD - TrueHD stream detected (8 channels, 48000Hz)
Creating audio stream (codec: truehd, channels: 8, sample rate: 48000, pass-through)
```

### DRM state

```
crtc[102]: crtc-2
    mode: "3840x2160": 24 296703 3840 5116 5204 5500 2160 2168 2178 2250 0x40 0x5
```

`296703000 / (5500 * 2250) = 23.976 Hz`.

The sink's EDID carries the HDR10+ vendor-specific video data block
(OUI `90-84-8B`, app version 1), and the kernel writes the HDR10+ vendor
InfoFrame into the HDMI packet RAM on each atomic commit while the metadata
changes.

## Notes / limitations

- The Player information panel's **Output** column and the
  `VideoPlayer.HdrType` info label still show `HDR10`: the player takes its
  HDR type from the stream's `color_trc` (HDR10) and does not update it from
  the per-frame dynamic metadata. The HDR10+ output itself is active
  (projector OSD, kernel InfoFrame, `SOURCE METADATA → HDR10+` panel above).
- HDR10+ is automatic; there is no menu toggle.

---

Built, tested and documented with the **DeepSeek** assistant.
