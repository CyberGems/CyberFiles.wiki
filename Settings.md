**English** · [Español](Settings-es)

# Settings

Open Settings from the app toolbar. Theme, language, view and layout preferences, display options, and navigation options are saved on the device.

The search field at the top filters every section at once. Matching settings stay visible with their category label, and the panel reports how many settings match the current text.

## Appearance

| Option | Default | Description |
| --- | --- | --- |
| CyberFiles theme | On | The current dark CyberFiles palette |
| Gray theme | Off | A grayscale theme |
| Light theme | Off | A light appearance |
| Language | Spanish | The interface supports Spanish and English |
| Toolbar labels | Bottom | Shows the name of each action next to its icon, on the right, left, top or bottom, or keeps icons only. Keyboard shortcuts stay in the button tooltips. |
| Lister text size | Normal | Scales the text of the file list, its rows and column headers together: Small, Normal, Large or Extra large |
| Toast duration | 3.2 s | How long notification toasts stay on screen, from 1.5 to 15 seconds. Hovering a toast pauses the countdown and a close button dismisses it. |
| Completed operations count | On | Shows on the status bar operations button how many operations finished since your last review; the count resets when you open the operations center |

## Navigation and views

| Option | Default | Description |
| --- | --- | --- |
| Open sidebar locations in a new tab | On | Opens a selected drive or frequent folder in a new tab |
| Insert new tabs next to the current tab | On | Places a new tab immediately to the right of the active tab |
| Folder tab position | Top | Places the tab bar above or below the list or on either side of both panes. Change it here or from the tab-bar menu. |
| Double-click empty space to go up | On | Double-clicking an unused area of a file pane navigates to its parent folder |
| Right-click mouse gestures | On | Holding the right mouse button in the file list and dragging left or right navigates back or forward; dragging up or down jumps to the start or end of the list |
| New tab content | Default folder | What a new tab opens: the default folder, the current folder, a duplicate of the tab, your home folder, an empty tab, or a specific location |
| Typing activates the filter | On | The first letter typed in a pane fills the filter bar instead of jumping to the first file starting with it. It works with a selection too: the filter is edited inside the action row. Turn it off to use the classic type-ahead jump. |
| Keep folder style between folders (Lock) | On | Preserves view, sort order, and Details column widths during navigation |

The Lock control is also available in the main file pane. The toolbar toggle and this Settings option control the same preference.

## File display and startup

| Option | Default | Description |
| --- | --- | --- |
| Highlight recent items | On | Adds bold text and a subtle amber accent to files and folders created or modified in the last 24 hours |
| Image thumbnails in tooltips | On | Shows a thumbnail when hovering over an image file |
| Thumbnails in the file views | On | Shows Explorer-style previews in the Grid and Tiles views: video frames, documents, audio album art and folder photo stacks, through the Windows Shell thumbnail pipeline |
| Allow multiple instances | Off | CyberFiles opens a single instance by default. The setting applies to future launches; already-open windows remain open |
| Startup behavior | Continue where I left off | What CyberFiles opens on launch: the last workspace or the last session and layout used, a fresh This PC view, or a saved folder session chosen below. Changing it here does not switch the session that is open right now. |
| Startup session | Starting session | Shown only when the startup behavior is a saved folder session. Choose the starting session or one of the saved session profiles to open on launch; sessions are managed in Layouts and sessions. |

Layout, column, and view preferences are always saved on the device and restored on the next launch independently of the startup behavior. See [How Do You Use CyberFiles](How-Do-You-Use#layouts-sessions-and-workspaces) for how layout and session profiles fit into this.

The file-list toolbar toggles whether hidden files and folders are included. Settings lets you customize their text color, optional highlight background, bold, and italic appearance.

Quick Access sorting is controlled from the sidebar. Choose Manual, A–Z, or Z–A there.

## Deletion

| Option | Default | Description |
| --- | --- | --- |
| Ask for confirmation before deleting | On | Turn it off to delete without a dialog. If it was unchecked from the delete dialog itself, turn it back on here. |
| Permanent deletion by default | Off | Deletions skip the Recycle Bin and cannot be undone |

The delete dialog has a **Don't ask again** check that remembers the mode ticked in that same dialog. The confirmation and that remembered answer are independent: turning the confirmation back on restores the dialog without losing the remembered mode.

## Global shortcut

The desktop app enables **Alt+Shift+F** by default to show or hide CyberFiles. You can record a different shortcut, disable it, or restore the default. The shortcut is desktop-only. Registration can fail if another application already uses the same combination.

## Windows integration

| Option | Default | Description |
| --- | --- | --- |
| Start with Windows | Off | Launches CyberFiles automatically when you sign in, through a per-user Windows Run entry. Turning it off removes the entry. |
| Start minimized | On | Shown only while Start with Windows is on. Sign-in launches stay in the system tray instead of showing the window; launches you make yourself always show the window. See [System Tray](System-Tray). |
| Add Open in CyberFiles to the Explorer context menu | Off | Adds an Open in CyberFiles entry to folder right-click menus that opens the folder in a new tab. Turning it off removes the entry, as does uninstalling the app. |

Both integrations write per-user registry data only and never need administrator approval. They are available in the Windows desktop app only, and Settings reports an error when the registry state cannot be read or updated.

## Reset

**Reset to factory settings** in the General section returns every preference to its initial value: settings, folder styles, Quick Access entries, the Recents history and saved layouts and sessions. It also rewrites the global shortcut and the instance behaviour stored outside the interface. Your files are not touched, and the app restarts to apply the defaults.

Some features, including the global shortcut and Windows Shell integration, are available only in the Windows desktop app.
