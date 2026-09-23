# Installation and Setup

CyberFiles is a Windows desktop application built with Tauri, Rust, and a web UI. Follow the official [Tauri Windows prerequisites](https://v2.tauri.app/start/prerequisites/) for the required Rust toolchain, Microsoft C++ build tools, and WebView2 environment.

## Run from source

From the repository root:

```powershell
npm ci
npm run dev:desktop
```

The desktop app starts with the This PC view. Use the native app to test drive discovery, Windows properties, the global shortcut, file browsing, and Recycle Bin behavior.

## Build a debug executable

```powershell
npm run build:desktop
```

This runs a debug desktop build without creating an installer or bundle. The current Tauri configuration has bundling disabled, so this command is for producing a local debug executable, not a distributable installer.

## Checks and tests

```powershell
npm run lint
npm test
npm run test:native
```

`npm test` runs the TypeScript unit tests. `npm run test:native` runs Rust tests and should be run in the supported Windows build environment. `npm run check` runs the lint and frontend build checks.

## Browser preview for testing only

`npm run dev` starts the frontend on port 3000 for UI development and testing. It is not a browser edition of CyberFiles. The browser preview cannot enumerate Windows drives or use native Windows Shell, Recycle Bin, or global-shortcut features.

In a supporting browser, the preview can ask the user to select a folder using the File System Access API. Browser support is limited, the API requires a secure context and a user gesture, and access is governed by browser permissions. See MDN's [`showDirectoryPicker()` documentation](https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker). These browser constraints do not define the capabilities of the Windows desktop app.
