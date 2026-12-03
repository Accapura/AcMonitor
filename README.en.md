<div align="center">
  <img src="https://acmonitorpro.ru/a/logo256.png" width="80" height="80" alt="AcMonitor logo">
  <h1>AcMonitor</h1>
  <p><strong>In-game overlay for Windows</strong><br>Real-time FPS, frame pacing, and PC sensor readings</p>
  <p>
    <a href="https://acmonitorpro.ru/download?lang=en"><img src="https://img.shields.io/badge/Download%20for%20Windows-A84500?style=for-the-badge" alt="Download for Windows" height="30"></a>
    &nbsp;
    <a href="https://github.com/Accapura/AcMonitor/releases/latest"><img src="https://img.shields.io/badge/GitHub%20Releases-30363D?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub releases" height="30"></a>
    &nbsp;
    <a href="https://acmonitorpro.ru/?lang=en"><img src="https://img.shields.io/badge/AcMonitor%20Website-30363D?style=for-the-badge" alt="AcMonitor website" height="30"></a>
  </p>
  <p><sub>Windows 10 / 11 · x64 &nbsp;|&nbsp; <a href="README.md">Русский</a> · <strong>English</strong></sub></p>
</div>

## What’s new in 1.0.2

- **Account.** Register by email directly in the app. The redesigned About section shows how many PCs are connected.
- **Free and Pro.** Search history by game title, add benchmark notes, and see when a warning first appeared on the FPS chart.
- **Pro.** Compare runs with notes and stutters per minute for each benchmark.

[Windows x64 installer](https://github.com/Accapura/AcMonitor/releases/download/v1.0.2/AcMonitor_1.0.2_Setup.exe) · [SHA‑256](https://github.com/Accapura/AcMonitor/releases/download/v1.0.2/AcMonitor_1.0.2_Setup.exe.sha256) · [Full changelog](https://acmonitorpro.ru/changelog?lang=en)

## What AcMonitor shows

| Area | Metrics and tools |
| --- | --- |
| **FPS and frame pacing** | Current and average FPS, 1% and 0.1% lows, a frametime chart, and stutter tracking. |
| **PC sensors** | Utilization, temperatures, clocks, power, RAM, and VRAM. Available readings depend on your hardware. |
| **Overlay** | Standard and compact line layouts, presets, and overheating alerts. |
| **Benchmarks and history** | Quick runs, search by game title, benchmark notes, and FPS and temperature charts. |

AcMonitor reads FPS from Windows events (ETW). It runs as a separate process and does not inject code into the game.

## Screenshots

![AcMonitor overlay in a game, with FPS, sensor readings, and the frametime chart in the upper left](screenshots/gameplay-en.webp)

<p>
  <img src="screenshots/overlay-en.png" width="245" alt="AcMonitor overlay with FPS, sensor readings, and a frametime chart">
  <img src="screenshots/updater-en.png" width="385" alt="AcMonitor update window showing download progress">
</p>

The overlay and update window in AcMonitor 1.0.1, shown with sample readings and download progress.

## Installation

1. Download `AcMonitor_<version>_Setup.exe` from the [website](https://acmonitorpro.ru/download?lang=en) or [GitHub releases](https://github.com/Accapura/AcMonitor/releases/latest).
2. Run the installer and follow the setup wizard. For CPU sensor readings, leave **PawnIO sensor driver** enabled if the wizard offers to install it.
3. Start a game. Press **Ctrl + Shift + O** to show or hide the overlay, or **Ctrl + Shift + B** to start a benchmark.

The installer includes .NET. You can verify the SHA‑256 checksum on the download page or with the checksum file from the release.

## Free and Pro

| Free | Pro |
| --- | --- |
| Overlay, core sensor readings, frametime chart, and benchmarks. | Custom colors, font, presets, game profiles, and an adjustable photo background. |
| The last 5 sessions and 5 benchmarks, search by game title, and benchmark notes. | Full history, comparisons with notes and stutters per minute, TXT and CSV reports, and a results card for Discord. |
| Default hotkeys. | Custom hotkeys and the option to hide the overlay from supported capture methods. |

See [AcMonitor pricing](https://acmonitorpro.ru/tariffs?lang=en) for available plans. Sign in by email or in your browser with Telegram, VK ID, or Google. You can enable history sync in the app.

## Versions

| Version | Highlights |
| --- | --- |
| [**1.0.2**](https://github.com/Accapura/AcMonitor/releases/tag/v1.0.2) | In-app email registration, redesigned About section, history search, benchmark notes, warning markers on FPS charts, and stutters per minute in Pro comparisons. |
| **1.0.1** | Browser sign-in, session history sync and deletion, adjustable Pro photo backgrounds, the AcM mark, a redesigned About page, and SHA‑256 verification in the updater. Added support for short Pro keys. |
| **1.0.0** | Initial release with an FPS and sensor overlay, benchmarks, history, presets, and Pro. |

[Full changelog](https://acmonitorpro.ru/changelog?lang=en)

---

Developed by **Accapura** · [Support](https://acmonitorpro.ru/support?lang=en) · [Discord](https://discord.com/users/256419758369538048)
