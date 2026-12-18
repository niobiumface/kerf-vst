# KERF K-808

Free soft clipper for Windows – the second unit of the n-f.pro Studio Series. A photoreal 1U rack unit for 808s, drums and the master: four clip circuits (DIODE, TAPE, TUBE, HARD) with a knee control, an 808 SPLIT that gives the low band its own harder clip, a sample-peak ceiling that holds after the oversampling, OUTPUT with auto gain, parallel MIX and DELTA to hear only what is cut. Needle meter (dB cut or output) and an LED chain that flashes with every clip, 16 factory programs, user presets and A/B.

<img src="docs/screenshot.webp" alt="KERF K-808 plugin window" width="960">

Free VST3 effect for Windows by [n-f.pro](https://n-f.pro/tools/kerf/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 support or the Standalone x64 executable. Built with C++20 & JUCE in double precision, clip curve at 8x the host rate with antiderivative anti-aliasing · release audit (`kerf_snapshot --audit`) and measurements (`kerf_snapshot --measure`) in the [source repository](https://github.com/niobiumface/nf-vst-plugins/tree/main/plugins/Kerf) · passes pluginval at strictness 10.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/kerf-vst/releases/tag/v0.1.0) (latest) | 2026-12-18 | [KERF-K-808-0.1.0-VST3.zip](https://github.com/niobiumface/kerf-vst/releases/download/v0.1.0/KERF-K-808-0.1.0-VST3.zip) · [KERF-K-808-0.1.0-Standalone.exe](https://github.com/niobiumface/kerf-vst/releases/download/v0.1.0/KERF-K-808-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/kerf/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\KERF-K-808-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\KERF K-808.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
