# Dolby Vision Profile Toolkit for Windows 11

Dolby Vision Profile Toolkit is an unofficial Windows 11 x64 beta for Dolby Vision playback in Microsoft Media Player, Movies & TV, and Microsoft Photos. It integrates with the Windows Media Foundation playback pipeline. It is not a standalone player or a video converter, and it does not re-encode your video files.

[Download the Windows beta](https://github.com/MillaAV/DolbyVision-Profile-Toolkit/releases/latest) · [Technical guide](docs/guide.md) · [Report a playback issue](https://github.com/MillaAV/DolbyVision-Profile-Toolkit/issues) · [По-русски](docs/README.ru.md)

## Profiles and player compatibility

| Dolby Vision profile | Beta status |
| --- | --- |
| Profile 5 (P5), Profile 7 MEL, Profile 8 (P8) | Playback integration included |
| Profile 7 FEL (Full Enhancement Layer) | Experimental GPU-assisted enhancement layer reconstruction |
| Profile 9 (P9) | In scope; end-to-end playback not fully validated |

Microsoft Media Player, Movies & TV, and Microsoft Photos have integration. MPC-HC, PotPlayer, and Energy Media Player are still in development.

## Install and test playback

1. Download the beta archive from [GitHub Releases](https://github.com/MillaAV/DolbyVision-Profile-Toolkit/releases/latest) and extract it.
2. Run `INSTALL.cmd` and approve the Windows administrator prompt. Depending on your PC, HEVC Video Extensions and compatible Dolby Vision components may be needed.
3. Play a Dolby Vision video in a supported app and run `CHECK-DOLBY-VISION.cmd` to see the profile and processing reported by the toolkit.

Use `DISABLE.cmd` to turn off automatic integration or `UNINSTALL.cmd` to remove it. See the [technical guide](docs/guide.md) for the HDR10 comparison mode, startup behavior, and diagnostic logs.

## Does this enable native Dolby Vision on Windows?

The toolkit uses Windows' Media Foundation pipeline and available Dolby Vision components, rather than converting your files to HDR10. It does not add Dolby Vision capability to a display. Actual Dolby Vision output depends on your display, GPU, drivers, codecs, and player. A detected profile or active hook in the logs is not proof of Dolby Vision output or reference-accurate FEL playback.

Independent public beta, not affiliated with or certified by Dolby Laboratories or Microsoft.
