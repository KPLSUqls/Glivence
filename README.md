<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/wordmark-light.svg">
    <img src="assets/wordmark-light.svg" alt="Glivence" width="340">
  </picture>
  <h3>Glide with Ease.</h3>
  <p>A customizable Windows desktop workspace for your AI apps.</p>
  <p><b>Windows x64</b> · <b>v1.0.0</b> · English &amp; 한국어</p>
  <p>English | <a href="README.ko.md">한국어</a></p>
  <p><a href="https://github.com/KPLSUqls/Glivence/releases"><b>Download &amp; Release Notes</b></a></p>
</div>

![Glivence workspace with ChatGPT and Antigravity side by side](assets/screenshots/workspace.webp)

## Your apps. One workspace.

Glivence brings the desktop apps you already use into a shared workspace. Switch between AI assistants, work with coding agents side by side, or organize other desktop apps without replacing their native interfaces.

Rather than embedding a browser or providing its own AI service, Glivence manages the position, size, and visibility of existing application windows. Use your apps as usual, with a workspace that brings them together.

## Features

### Flexible workspace

- Switch between registered apps from the sidebar.
- Arrange up to four apps in a split layout and drag apps into available slots.
- Pause window management when you need manual control, then resume or realign the workspace.

![Three-slot layout with numbered placement overlays and an empty slot](assets/screenshots/split-layout.webp)

### Make it yours

Choose a light or dark theme and one of nine accent colors. Discover installed apps, register custom apps, and reorder the sidebar. Customize each app's display name, icon, and launch settings.

| Appearance | App management |
| :---: | :---: |
| <img src="assets/screenshots/appearance.webp" alt="Theme and accent colors" width="360"> | <img src="assets/screenshots/app-management.webp" alt="Registered apps and connection status" width="360"> |

<div align="center">
  <img src="assets/screenshots/app-customization.webp" alt="Per-app names, icons and launch settings" width="440">
  <p><i>Per-app customization</i></p>
</div>

### More tools for everyday use

- Quick app registration and manual window selection
- System tray support and optional hide-on-close
- Settings export, import, and reset
- Experimental Windows taskbar integration
- English and Korean interfaces
- Built-in update checks for installed and portable editions

## Download & get started

Visit [GitHub Releases](https://github.com/KPLSUqls/Glivence/releases) for the official packages and SHA-256 checksums.

| Edition | Package | Getting started |
| --- | --- | --- |
| Installer | `Glivence-Setup.exe` | Run the installer and follow the setup wizard. |
| Portable | `Glivence-Portable.zip` | Extract the entire archive into a writable folder, then run `Glivence.exe`. Keep `portable.flag` next to the executable. |

1. Launch Glivence and select **+** in the sidebar to register an app.
2. Select an app to switch to it. Use the split controls and drag apps into slots to arrange your workspace.
3. Open **Preferences** to personalize the workspace.

Portable settings are saved in the local `Data` folder beside the executable. For external-window recovery, the portable edition can also use a recovery journal in Windows local app data.

## Requirements & compatibility

- Windows 11, x64 (verified environment).
- The .NET desktop runtime is bundled; a separate .NET installation is not required.
- Target applications must be installed or otherwise available on your PC. Glivence does not bundle AI services or subscriptions.
- Available layouts depend on display space and each app's minimum window size. Compatibility varies by application; taskbar integration is experimental.

The initial release is not digitally signed, so Windows SmartScreen may display a warning. Obtain packages from the official Releases page and compare their SHA-256 hashes with `SHA256SUMS.txt`.

## Updates

Glivence can check for new versions automatically every 24 hours or manually from **Preferences → About**. Downloading and applying an update requires your approval. Updates are distributed through this repository's official GitHub Releases.

## Feedback & notices

Report bugs or suggest improvements through [GitHub Issues](https://github.com/KPLSUqls/Glivence/issues). When reporting a problem, include the Glivence version, Windows version, affected app, and steps to reproduce it. Please remove private information from screenshots and logs.

Third-party open-source notices are included with the application and are available in **Preferences → About**.

Glivence is an independent application and is not affiliated with or endorsed by the third-party apps or services shown here. Their names and logos belong to their respective owners.

## License

Glivence is free to use for personal, educational and commercial purposes. It is proprietary software; unauthorized modification, resale and redistribution are not permitted, subject to applicable law and third-party licenses. See the [software license](LICENSE) for the terms of use.
