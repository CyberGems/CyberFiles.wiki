**English** · [Español](Installation-and-Setup-es)

# Installation and Setup

CyberFiles is a Windows desktop application built with Tauri, Rust, and a web UI. Follow the official [Tauri Windows prerequisites](https://v2.tauri.app/start/prerequisites/) for the required Rust toolchain, Microsoft C++ build tools, and WebView2 environment.

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 or Windows 11, 64-bit |
| **Architecture** | x64 |
| **Processor** | Dual-core 2 GHz or equivalent |
| **Memory** | 4 GB |
| **Disk space** | ~150 MB |
| **Runtime** | WebView2 Evergreen Runtime |
| **Privileges** | Standard user (system-wide install may require Administrator) |

## Download and install a release

The Windows x64 prerelease is listed on [GitHub Releases](https://github.com/CyberGems/CyberFiles/releases/latest). Download the installer for the recommended setup or the portable ZIP from the latest release; the `SHA256SUMS.txt` asset contains checksums for both packages.

The NSIS installer offers current-user or system-wide installation. Choosing system-wide installation may require administrator approval.

- Setup uses the CyberFiles artwork and offers the six suite languages in a selection dialog that applies to the installer only; the app keeps its own language setting and follows Windows on first run.
- A localized Startup options page offers to start CyberFiles with Windows; it mirrors an existing entry on reinstall and is skipped by automatic updates.
- The final setup page offers to run CyberFiles as soon as setup finishes.
- If the WebView2 runtime is missing, setup downloads its bootstrapper, so an internet connection is needed during installation.

For a portable copy, extract the ZIP and run `CyberFiles.exe`. It stores settings and user data in the `CyberFiles_Data` folder beside the executable; keep that folder when moving or backing up the app. The portable profile is separate from the installed app and requires the WebView2 Evergreen Runtime.

## First run

On the first launch with a new profile, CyberFiles opens the three-step quick setup:

1. **Appearance**: choose the interface language, visual theme and accent tint
2. **Setup**: decide whether folders keep the same view, sorting and column widths, choose the startup behavior (continue where you left off, open This PC or load a saved tab session) and enable **Add Open in CyberFiles to the Explorer context menu**
3. **Ready**: review the summary of folder style, startup behavior and Explorer integration

Use **Skip**, `Esc` or the close button to finish. Your choices are saved, and the quick setup does not appear automatically again. To reopen it, use **Settings → General → Quick setup → Open quick setup**.

## Updates

CyberFiles checks the release manifest at startup and every six hours when **Update notifications** is on in Settings. **About** also checks on demand and reports the result. Reopen a pending update from the title bar.

1. The floating notice previews the release notes. Choose **View on GitHub**, **Skip version**, **Later**, or **Update now**.
2. After you choose **Update now**, the notice shows progress. You can continue in the background or cancel the download.
3. Once CyberFiles verifies the installer signature, choose **Later** or **Restart to update**. The installer preserves the existing installation type.

The portable edition downloads the ZIP to `Downloads\CyberFiles` and verifies its published SHA-256 checksum. Use **Open download folder** to find the archive and replace the application files manually. Keep the `CyberFiles_Data` folder beside the executable.

The manifest is published on the `updater` branch rather than as a `latest` release asset, because every 0.x release is marked as a pre-release and GitHub's `releases/latest` endpoint skips those.

## Windows integration

Settings › General has a **Windows integration** section with two optional integrations. Both write per-user registry data only, so neither needs administrator approval, and both are available in the Windows desktop app only.

**Open in CyberFiles context menu.** Adds an **Open in CyberFiles** entry to the right-click menu of every folder, including the folder background inside an Explorer window.

- Choosing it opens that folder in a new CyberFiles tab.
- Turning the option off removes the entry, and uninstalling CyberFiles removes it as well.
- If CyberFiles is already running, using the entry opens the folder in a new tab in the running window.

**Start with Windows.** Launches CyberFiles automatically when you sign in, registered through the per-user Windows Run entry.

- When this is on, a **Start minimized** option appears, on by default: sign-in launches stay in the system tray instead of showing the window, while any launch you make yourself always shows the window.
- Turning the option off removes the Run entry, and uninstalling CyberFiles removes it as well.

## Run from source

From the repository root:

```powershell
npm ci
npm run dev:desktop
```

The desktop app starts with the This PC view. Use the native app to test drive discovery, Windows properties, the global shortcut, file browsing, file operations, and Recycle Bin behavior.

## Build a debug executable

```powershell
npm run build:desktop
```

This creates a local debug executable without packaging an installer. It is useful for development, not distribution.

## Build the Windows installer

```powershell
npm run build:installer
```

This creates the x64 NSIS installer under `src-tauri/target/release/bundle/nsis`. The first release build may take several minutes while Rust dependencies compile.

## Build the portable package

```powershell
npm run build:portable
```

This builds the desktop executable and packages it as a portable ZIP under `src-tauri/target/release/bundle/portable`.

## Checks and tests

```powershell
npm run lint
npm test
npm run test:native
npm run version:check
npm run i18n:check
```

`npm test` runs the TypeScript unit tests and the checks for the maintenance scripts. `npm run test:native` runs Rust tests and should be run in the supported Windows build environment. `npm run check` runs the lint and frontend build checks.

Two guards cover release integrity. `npm run version:check` fails when the version differs between `package.json`, both fields of `package-lock.json`, `tauri.conf.json`, `Cargo.toml` and the `Cargo.lock` entry. `npm run i18n:check` fails when a translation key is missing from a catalog, or when a component carries text the catalogs do not know about.

`npm run window:state` is a diagnostic, not a check: it prints the saved window state with the size converted to what you see on screen. The [Troubleshooting](Troubleshooting#the-window-opens-on-the-wrong-monitor-or-at-an-odd-size) page explains when to use it.

## Browser preview for testing only

`npm run dev:vite-internal` starts Vite on `http://127.0.0.1:1421` for UI-only troubleshooting. The normal desktop command, `npm run dev:desktop`, starts Tauri and manages this server automatically. The browser preview is for development and testing only; it cannot enumerate Windows drives or use native Windows Shell, Recycle Bin, or global-shortcut features.

In a supporting browser, the preview can ask the user to select a folder using the File System Access API.

- Browser support is limited, the API requires a secure context and a user gesture, and access is governed by browser permissions.
- See MDN's [`showDirectoryPicker()` documentation](https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker).

These browser constraints do not define the capabilities of the Windows desktop app.

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberFiles → Click **Uninstall**

The confirm page offers a **Delete app data** checkbox, off by default. Tick it to also remove your settings and the WebView2 profile; leave it off to keep them for a future reinstall.

The portable edition has no uninstaller. Delete the extracted folder, including `CyberFiles_Data`, when you no longer need it.

### What Gets Removed
- Program files
- Start Menu and desktop shortcuts, if they were created
- The remembered install folder (kept in the registry so a reinstall can land in the same place)
- The Explorer **Open in CyberFiles** menu entry, if it was enabled
- The start-with-Windows Run entry, if it was enabled
- Settings and the WebView2 profile, only when **Delete app data** is ticked

### What Is Kept
- Settings (`%APPDATA%\com.cybergems.cyberfiles`) and the WebView2 profile (`%LOCALAPPDATA%\com.cybergems.cyberfiles`), kept by default
- Your files: uninstalling removes only what the installer added, never your documents or folders

> ⚠️ To remove all data, tick **Delete app data** while uninstalling, or delete both folders afterwards.

## Future releases

Pushing a `v*` tag whose version matches `package.json`, `src-tauri/tauri.conf.json` and `src-tauri/Cargo.toml` builds and publishes a release. Before tagging, fill in `.github/release-template.md` with the release notes; CI validates that template and uses it as the release body. The tag message is not used as the release summary.
