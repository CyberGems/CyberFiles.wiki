# Troubleshooting

## The development server says port 3000 is already in use

The browser command uses port 3000 with strict port selection and will fail if that port is occupied. The desktop development helper reuses a server it finds at `127.0.0.1:3000`. If that server is an old or unrelated Vite process, stop it and restart CyberFiles so the desktop app connects to the intended frontend.

## A folder or drive cannot be opened in the browser preview

The browser preview is only for UI testing. It cannot enumerate the computer like This PC in the desktop app. Folder selection depends on browser support for the File System Access API, a secure context, a user gesture, and browser permission. Use the Windows desktop app to test native drive and Shell behavior.

## Delete is unavailable on a network share or mapped drive

This is an intentional current restriction. Native Recycle Bin deletion accepts only supported local fixed or removable drives. UNC paths and mapped network drives are rejected. See [File Operations and Safety](File-Operations-and-Safety).

## Copy, Move, Rename, or New Folder does not change the real files

Those actions currently update only CyberFiles' in-memory session model. They do not alter the disk. Do not use them as real file operations. See [File Operations and Safety](File-Operations-and-Safety).

## The Recycle Bin status is unavailable or looks different from the emptying result

The status indicator queries supported local fixed and removable drives, and may show unavailable if those queries fail or no eligible drives are present. Empty Recycle Bin uses the Windows Shell's all-drives behavior. Its scope can therefore exceed the displayed status total.

## The global shortcut does not register

The shortcut is available only in the desktop app. Another application may already own the chosen key combination. Choose a different combination in Settings, or disable the shortcut.

## The build command did not create an installer

`npm run build:desktop` intentionally requests a debug build without bundling. The current configuration does not create an installer. Use the desktop development command for local testing.
