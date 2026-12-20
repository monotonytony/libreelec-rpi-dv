# LibreELEC for the Raspberry Pi 5 with Dolby Vision

This is LibreELEC.tv master (LibreELEC 13) on Linux 7.4 with standard
(TV-led) Dolby Vision output, variable refresh rate (FreeSync) and
stereoscopic 3D playback on the Raspberry Pi 5. Kodi plays Profile 5,
7 (FEL and MEL, single-track) and 8 streams as Dolby Vision: a Vulkan engine
on the Pi's GPU reconstructs each picture from the hardware decoder's
frames and the RPU, and sends it with its metadata in the HDMI tunnel
frame. The TV does the display mapping.

What this tree adds to LibreELEC.tv:

| Change | Where |
|---|---|
| Vulkan for the RPi5 (Mesa's v3dv, the loader, `vulkaninfo`) | `projects/RPi/devices/RPi5/options` (`VULKAN="vulkan-loader"`) |
| Linux 7.4 (Raspberry Pi's `rpi-7.4.y`, 7.4.0-rc2) | `packages/linux/package.mk` |
| The kernel's `Dolby Vision` HDMI connector property, attached by `vc4` | `projects/RPi/patches/linux/0001–0005` |
| An ASoC fix: with GCC 16, no sound card bound and `vc4` crashed at boot | `projects/RPi/patches/linux/0006` |
| FreeSync on `vc4`: the sink's range, `vrr_capable`, modes at the video rates that differ only in their vertical front porch from each size's fastest mode, switched without a modeset, and the FreeSync SPD infoframe | `projects/RPi/patches/linux/0007–0008` |
| `pi-dv-engine`: the engine, `libpi_engine.so.3` | `packages/multimedia/pi-dv-engine/` |
| An FFmpeg fix: the V4L2 request HEVC decoder no longer hangs on close after running out of CMA | `packages/multimedia/ffmpeg/patches/rpi/0002-…` |
| Kodi's build switch (`DOLBY_VISION_SUPPORT`, `-DENABLE_PIDV`) | `packages/mediacenter/kodi/package.mk` |
| Kodi: Dolby Vision from the EDID, a fenced video plane, the connector state, the engine's renderer, the profile 7 enhancement layer decoder, a Dolby Vision group in the video settings, and subtitles composited into the Dolby Vision signal | `projects/RPi/devices/RPi5/patches/kodi/0001–0007` |
| FFmpeg: H.264 MVC decoding (both views of Blu-ray 3D and 3D camcorder streams), Dom Cobley's series backported to 9.0 | `packages/multimedia/ffmpeg/patches/rpi/0003-…` |
| Kodi: stereoscopic 3D, Dom Cobley's series: HDMI frame-packed, side-by-side and top-and-bottom modes with an eye per video plane, H.264 MVC and MV-HEVC, Blu-ray 3D, 3D subtitles at the disc's depth | `projects/RPi/devices/RPi5/patches/kodi/0008–0046` |
| Kodi: VRR_ENABLED on a `vrr_capable` connector, refresh rate switches to the modes the display changes to without resynchronising, a "Variable refresh rate" setting, and those modes in place of the display's modes of the same size and rate | `projects/RPi/devices/RPi5/patches/kodi/0047–0050` |
| Kodi: the Dolby Vision options as settings in Player / Videos, which every video starts with | `projects/RPi/devices/RPi5/patches/kodi/0051` |
| Kodi: the GUI (OSD, menus) composited into the Dolby Vision signal, as the subtitles are, in the areas it covers | `projects/RPi/devices/RPi5/patches/kodi/0052` |
| Kodi: Player information in Input, Processing and Output columns: the stream, its Dolby Vision configuration and RPU metadata, what the engine does with it and its GPU time, and the signal sent | `projects/RPi/devices/RPi5/patches/kodi/0054` |
| Kodi: Dolby Vision settings that add CM v4.0 metadata to a video with only CM v2.9 metadata (Off, Without L2 trims only, Always, Auto, Auto 2) and remove its L2 trims, as the x86 build's do | `projects/RPi/devices/RPi5/patches/kodi/0055` |
| LibreELEC's update menu offers this repository's releases, from `releases.json` on `main`, instead of LibreELEC's | `projects/RPi/devices/RPi5/patches/LibreELEC-settings/0001` |
| `pi-overclock`: CPU and GPU overclocking with presets, a trial boot whose settings are kept only if its stability test passes, and a guard that turns an overclock off after boots that don't finish | `packages/sysutils/pi-overclock/`, `projects/RPi/devices/RPi5/config/overclock.txt` |
| LibreELEC's settings: an Overclocking category (live clocks, temperature, fan and throttling, the presets, Apply and test, Revert to stock) | `projects/RPi/devices/RPi5/patches/LibreELEC-settings/0002` |
| Linux: the DRM `HDR10PLUS_VSIF` connector blob property and the vc4 HDMI HDR10+ vendor InfoFrame (packed from each picture's dynamic metadata) | `projects/RPi/patches/linux/0009–0010` |
| Kodi: HDR10+ reported from the EDID and the connector; the HDR10+ vendor InfoFrame of each picture | `projects/RPi/devices/RPi5/patches/kodi/0056–0057` |

**HDR10+:** the tree also sends HDR10+ (dynamic HDR, vendor InfoFrame OUI
`90-84-8B`): Kodi reads the HDR10+ block from the sink's EDID, the kernel
exposes `HDR10PLUS_VSIF` on the connector, and the renderer packs the
stream's HDR10+ SEI into the HDMI vendor InfoFrame for every picture. Tested
on a Raspberry Pi 5 (8 GB) through a Philips Hue Play HDMI Sync Box 8K to a
Samsung The Premiere LSP9T projector with a Sennheiser Ambeo Max soundbar:
the projector shows HDR10+, Kodi's Player information reports the HDR10+
source metadata, and Dolby TrueHD/Atmos 7.1 passes through. Details, screenshots
and logs: [docs/HDR10PLUS.md](docs/HDR10PLUS.md). Built, tested and documented
with the DeepSeek assistant.

**Build:** as LibreELEC, `PROJECT=RPi DEVICE=RPi5 ARCH=aarch64 make image`.
The engine's source is downloaded from this repository's release
`engine-<version>` (`pi-dv-engine-<version>.tar.xz`).

**Use:** flash the image, or copy its `.tar` to `/storage/.update/` and
reboot. The display mode must be the video's size: turn on "Adjust display
refresh rate" with a 4K desktop for 4K streams. Dolby Vision must be among
the player's "Allowed HDR dynamic metadata formats". The "Dolby Vision"
group in Player / Videos holds the options every video starts with: the
enhancement layer and the infoframe; at the Advanced settings level "Add
CM v4.0 metadata" (for a video with only CM v2.9 metadata: Off, Without L2
trims only, Always, or the Auto rules, which go by the "TV peak luminance"
entered there); and at the Expert level "Remove L2 trims" and the
enhancement layer upscale, chroma MMR and filters. During playback the
video settings' "Dolby Vision" group switches the output and changes the
options for that video; "Set as default for all media" there stores them
in Player / Videos.

**Updates:** LibreELEC / Updates offers this repository's builds in two
channels: DV-13.0 (the releases) and DVbeta-13.0 (the pre-releases: Linux
7.4 with VRR). A build checks the channel it belongs to for a newer one,
and installs it at the next reboot while "Automatic updates" is on auto;
set it to manual to choose a channel and a build. Builds before 0.4.1 and
0.5.0-beta.5 ask LibreELEC's update server instead: to update one from
the menu, set "Automatic updates" to manual, turn on "Show custom
channels" and enter `raw.githubusercontent.com/dangerouslaser/libreelec-rpi-dv/main`
as a custom channel.

Subtitles and the GUI over the video (the OSD, menus) are composited into
the Dolby Vision signal, in their own colours.

**VRR:** with a FreeSync display (its EDID has AMD's FreeSync block; turn
FreeSync or VRR on in the TV's settings for that input), the kernel adds,
for each display size, modes at 23.976 to 60 Hz within the display's range
that only differ in their vertical front porch from the fastest mode of
that size the Pi can send within the range (1080p120 and 2160p60 on an LG
B4). With "Adjust display refresh rate" on, Kodi switches to them at the
video's frame rate or twice it (24p plays at 47.96 Hz), and the display
follows without blanking. Turning Dolby Vision on or off still changes the
mode, so a Dolby Vision stream starts with one blank, at its final rate.
HDR10 at 4K goes out as 12-bit YUV 4:2:2. While VRR is on, Kodi leaves out
a display mode that a VRR mode of the same size and rate stands in for (a
59.94 Hz mode at another clock, say), so the desktop and playback always
use the VRR modes. "Variable refresh rate"
(System / Display, shown with such a display) turns VRR off in Kodi, and
`vc4.vrr=0` on the kernel command line (`cmdline.txt`) in the kernel. HDMI
2.1 VRR without FreeSync isn't supported.

**Overclocking:** LibreELEC / Overclocking shows the CPU and GPU clocks,
temperature, fan and throttling, and offers the Mild, Moderate and High
presets (custom values in expert mode). "Apply and test" restarts once
with the new settings and runs a five-minute stability test; they are
kept only if it passes, and a trial that fails from instability can be
retried with a little more voltage. "Revert to stock" undoes them. An
overclock needs active cooling: a preset that reaches the temperature
limit under the test is not kept. The same is `pi-overclock` on the
command line.

**3D:** set "Playback mode of stereoscopic 3D video" (Player / Videos) to
"Preferred mode", leave "Stereoscopic 3D mode" (System / Display) disabled
with its preferred mode "Same as movie", and turn on "Adjust display
refresh rate". The 3D modes are 1080p, which Kodi only switches to from a
1920x1080 desktop; 4K Dolby Vision streams then need the 4K modes in the
whitelist. A 3D display gets the frame-packed 1080p24 mode where it offers
one; full side-by-side and top-and-bottom sources are converted to it.
H.264 MVC is decoded in software.

**Limitations:** a large panel over the video (Player information) takes
the engine over 24p's budget for 4K FEL (about 45 to 48 ms a picture of
41.7) while it is shown; dual-track profile 7 isn't read; the sharper
enhancement layer upscales (bicubic, Lanczos3, Annex B) aren't real time
for 4K FEL on the Pi 5; H.264 MVC crashes Kodi: a progressive stream in an
MKV as its decoding starts (it played in 0.4.0), a field-coded one (3D
camcorder recordings) when it is deinterlaced. Tested on an LG B4, which
has no 3D modes: 3D was checked as side-by-side output there. The kernel
is a 7.4 release candidate.

---

# LibreELEC

LibreELEC is a 'Just enough OS' Linux distribution for the award-winning [Kodi](https://kodi.tv) software on popular mediacentre hardware. Further information on the project can be found on the [LibreELEC website](https://libreelec.tv).

**Documentation**

- [CONTRIBUTING.md](CONTRIBUTING.md) — how to report issues and submit pull requests
- [STANDARDS.md](STANDARDS.md) — coding standards for build scripts and package files
- [packages/README.md](packages/README.md) — detailed guide to `package.mk` structure and variables

**Issues & Support**

Please ask questions in the [LibreELEC forum: Help & Support](https://forum.libreelec.tv/forum-3.html) or ask a member of project staff in the #libreelec IRC channel on Libera.Chat. Please report bugs via [GitHub Issues](https://github.com/LibreELEC/LibreELEC.tv/issues).

**Donations**

Contributions towards current project funding goals can be made via [OpenCollective](https://opencollective.com/libreelec/donate).

**License**

LibreELEC original code is released under [GPLv2](https://www.gnu.org/licenses/gpl-2.0.html).

**Copyright**

As LibreELEC includes code from many upstream projects it has many copyright owners; notably [OpenELEC](https://openelec.tv) which we forked from after disagreeing with project direction and management, and [OpenBricks/GeeXboX](https://github.com/OpenBricks/openbricks/blob/master/AUTHORS) the uncredited source of the original 2009 build system. LibreELEC makes no claim of copyright on any upstream code. However all original LibreELEC authored code is copyright LibreELEC.tv. Patches to upstream code have the same license as the upstream project unless specified otherwise. For a complete copyright list please checkout the source code to examine license headers. Unless expressly stated otherwise all code submitted to the LibreELEC project (in any form) is licensed under [GPLv2](https://www.gnu.org/licenses/gpl-2.0.html) and copyright is donated to the project. This approach gives the project freedom to maintain the code without the overhead of preserving contact with every submitter, e.g. GPLv3. You are free to retain copyright by adding your copyright header to each submitted code page. If you submit code that is not your own work it is your responsibility to place a header stating the copyright.
