**English** · [Español](Troubleshooting-es)

# Troubleshooting

## The development server conflicts on port 1421

The desktop development helper and Vite use `127.0.0.1:1421`. Before starting Tauri, the helper checks whether that port already serves a CyberFiles Vite instance:

- If it does, the helper reuses it.
- If another application owns the port, the helper stops with an error instead of reusing an unrelated server.

Close the stale or unrelated process on port 1421, then restart CyberFiles with `npm run dev:desktop`.

## A folder or drive cannot be opened in the browser preview

The browser preview is only for UI testing. It cannot enumerate the computer like This PC in the desktop app. Folder selection depends on browser support for the File System Access API, a secure context, a user gesture, and browser permission. Use the Windows desktop app to test native drive and Shell behavior.

## Flat view is disabled or incomplete

Flat view is available in the desktop app when the current folder has visible subfolders. It respects hidden-item visibility. If some nested locations cannot be read, CyberFiles displays a warning and marks the list as incomplete.

## Delete is unavailable on a network share or mapped drive

This is an intentional current restriction. Native Recycle Bin deletion accepts only supported local fixed or removable drives. UNC paths and mapped network drives are rejected. See [File Operations and Safety](File-Operations-and-Safety).

## Delete did not ask for confirmation, or asked again after I turned it off

The dialog has a **Don't ask again** check that remembers both the answer and the mode ticked at the time, so a later **Shift+Delete** will not bring the dialog back.

Open Settings › General › Deletion and switch **Ask for confirmation before deleting** back on to restore it; the remembered mode stays as it was. Check the same section if deletions are skipping the Recycle Bin when you expected them to go there.

## Typing a letter opens the filter instead of jumping to a file

This is the default. Turn off **Typing activates the filter** in Settings › Navigation to bring back the type-ahead jump, where the first letter selects the first matching name and repeating it cycles through the matches.

## A file I opened is not listed in Recents

Recents records files opened or previewed inside CyberFiles, not files opened from Windows, and it keeps the most recent 500 entries. Removing an entry from the list removes it from that log, and clearing the history empties it. The location lists the current contents of the log; it does not read Windows recent-item data.

## A file operation fails or reports partial completion

CyberFiles reports per-item failures for copy, move, and batch rename. Check the reported paths and reason, then retry only the items that did not complete. Symbolic links and unsupported item types are not copied. A folder cannot be copied or moved inside itself. See [File Operations and Safety](File-Operations-and-Safety).

## My phone or camera appears in This PC, but shows no folders

Windows lists locked phones or USB devices set to Charge Only without exposing their storage partitions. Unlock the device and switch its USB connection mode to **File Transfer (MTP)** (or **PTP** for cameras).

- CyberFiles automatically refreshes an open device view when Windows detects the mode change, or you can click **Refresh** in the empty-state prompt.
- USB drives with standard drive letters appear only under drives so they are not duplicated.
- Portable device detection requires the Windows desktop app.

## Dragging files from or to Windows does not drop where expected

For inbound drops from the Desktop or Windows File Explorer, check the floating preview badge before releasing: drops are blocked on virtual views (This PC, Recycle Bin, Recents, Network), UNC server roots, portable device roots (`mtp:\<Device>`), open modal dialogs, or inside the same source folder. Hold **Ctrl** to force copy or **Shift** to force move.

For outbound drags from CyberFiles to the Desktop, File Explorer, or external apps, drag past the outer edge of the CyberFiles window to trigger native Windows drag-and-drop.

- Portable device (MTP) items support copy only.
- MTP folders and selections larger than 25 MiB total can be dropped into File Explorer or the Desktop.
- Smaller MTP file selections can also be dropped into browsers, editors, and chat apps.
- System drag-and-drop is available only in the Windows desktop app.

## The Recycle Bin status is unavailable or looks different from the emptying result

The status indicator queries supported local fixed and removable drives, and may show unavailable if those queries fail or no eligible drives are present. Empty Recycle Bin uses the Windows Shell's all-drives behavior. Its scope can therefore exceed the displayed status total.

## A protected archive will not open or extract

Check the password and try again. CyberFiles supports password prompts for ZIP and RAR preview and extraction. ZIP creation currently does not create encrypted archives.

## The global shortcut does not register

The shortcut is available only in the desktop app. Another application may already own the chosen key combination. Choose a different combination in Settings, or disable the shortcut.

## The window opens on the wrong monitor or at an odd size

CyberFiles saves its window state so the next launch opens on the same display. The file is `cyberfiles-window.json`, inside `%APPDATA%\com.cybergems.cyberfiles` for an installed copy, or inside `config` in the portable data folder for a portable one.

Only part of that file decides where the window appears:

- `monitorName` picks the display by name first; the saved monitor rectangle breaks a tie or covers a renamed display.
- `width` and `height` are reused only when they still fit that display.
- `scaleFactor` is the display scale (1.0 for 100%, 1.25 for 125%) the size was measured under.
- `maximized` reopens the window maximized.
- The window is always centered in the display's work area, so a stale position cannot hide it.

`width` and `height` are physical pixels. On a 125% display a 1200-unit window is stored as 1500, so divide by `scaleFactor` when comparing the file with what you see on screen.

Moving a window between displays at different scales keeps its apparent size: a size saved at 100% is converted to the new display, so it does not open twice as large on a 150% one.

Unplugging a display, changing its resolution or moving it in Windows Settings can leave a saved monitor that no longer matches. CyberFiles then falls back to the closest monitor by position and size, then to the primary one.

To reset it, close the app and delete `cyberfiles-window.json`. The next launch creates a fresh state on the primary display. Do not hand-edit the file while the app is running: it is rewritten on close.

If you have the source checkout, `npm run window:state` reads the file and prints both the stored and the on-screen size, plus a warning for any value the app would replace on the next launch.

## The build command did not create an installer

`npm run build:desktop` creates only a debug executable. Use `npm run build:installer` for the distributable NSIS package, and confirm the Tauri Windows prerequisites and NSIS are installed. Public builds are available on the [GitHub Releases page](https://github.com/CyberGems/CyberFiles/releases).
