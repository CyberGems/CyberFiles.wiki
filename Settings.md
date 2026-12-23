**English** · [Español](Settings-es)

# Settings

Open Settings from the app toolbar, by pressing **Ctrl+,**, or from the command palette (**Ctrl+K**). Preferences are stored locally on the device.

The search field at the top (**Ctrl+F** to focus, **Esc** to clear) filters all five tabs at once: **General**, **Appearance**, **Navigation**, **Folders**, and **Shortcuts**.

Matching entries stay visible with their category label and a live result count. The **Close** button sits at the bottom of the tab rail, under a brief **Saved** confirmation that flashes after each preference write. The panel footer opens **About** and shows the app version.

## General

| Option | Default | Description |
| --- | --- | --- |
| Language | English | The interface ships English, Spanish, German, French, Italian and Portuguese. |
| Date and time format | System | Choose how creation and modification dates are shown: **Application** (uses CyberFiles language with relative labels for recent dates), **System** (OS regional locale), or **Universal (ISO)** (sortable year-month-day and local time), with live date previews. |
| When closing file search (Ctrl+F) | Always ask | Choose whether closing the search window with an active query prompts (**Always ask**), keeps the query (**Keep search**), or clears it automatically (**Discard search**). |
| On startup | Continue where I left off | Choose what opens at launch: **Continue where I left off** (restores the last workspace or the last used session and layout), **Open This PC**, or **Open a saved folder session**. Changing it here does not switch the session currently open. |
| Tab session | Starting session | Shown only when startup is set to **Open a saved folder session**. Picks the starting session or any saved session profile managed in Layouts and sessions. |
| Allow multiple instances | Off | Desktop-only. CyberFiles allows a single instance by default. Turning this on opens a new window on future launches while already-open windows remain open. |

Pane layout, column, and view preferences are saved automatically on this device independently of the startup behavior. See [How Do You Use CyberFiles](How-Do-You-Use#layouts-sessions-and-workspaces) for how layout and session profiles work together.

### Windows integration

| Option | Default | Description |
| --- | --- | --- |
| Start with Windows | Off | Launches CyberFiles automatically when you sign in, through a per-user Windows Run entry. Turning it off removes the entry. |
| Start minimized | On | Shown only while **Start with Windows** is on. Sign-in launches stay quietly in the system tray instead of showing the window; launches you make yourself always show the window. See [System Tray](System-Tray). |
| Add Open in CyberFiles to the Explorer context menu | Off | Adds an **Open in CyberFiles** entry to folder right-click menus (and inside folders) that opens the folder in CyberFiles. Turning it off removes the entry, as does uninstalling the app. |
| Open folders and drives in CyberFiles by default | Off | Available in the installed Windows edition only. Applies to your Windows account for standard filesystem folders and drives; turning it off restores the previous association. Windows still handles `Win+E`, virtual folders, and system dialogs. Shows a restore button if another app or Windows alters the registration. |
| Per-folder exceptions (open in Windows Explorer) | None | Available when the default folder handler is supported. Add absolute or environment-variable paths (such as `%USERPROFILE%\Folder`) or pick folders, toggle **Include subfolders** per entry, open an entry in Explorer, remove entries, or use **Import JSON** and **Export JSON**. Exceptions can also be toggled from folder or pane context menus and show a badge. |
| Open CyberFiles when pressing Win+E | Off | Available in the installed Windows edition only, independently of the default folder handler. Assigns the system `Win+E` shortcut to CyberFiles for your user account and restores Windows File Explorer when turned off (or offers restore if externally modified). |
| When pressing Win+E while CyberFiles is already open | Bring the window to the front only | Shown only while **Open CyberFiles when pressing Win+E** is on. Choose **Bring the window to the front only**, **Open a new tab in This PC**, or **Open a new tab in the default folder**. |

All Windows integration options write per-user registry data only (never requiring administrator approval) and read back live registry state. They are available only in the Windows desktop app, and Settings reports an error if the registry state cannot be read or updated.

### Deletion

| Option | Default | Description |
| --- | --- | --- |
| Ask for confirmation before deleting | On | Turn off to delete without a dialog. If it was unchecked from the delete dialog itself, turn it back on here. |
| Permanent deletion by default | Off | Shown while confirmation is turned off. Deletions skip the Recycle Bin and cannot be undone. |

The delete dialog has a **Don't ask again** check that remembers the mode ticked in that same dialog.

- Confirmation and that remembered answer are independent: turning confirmation back on restores the dialog without losing the remembered mode.
- Deleting items on portable devices (MTP/PTP) always prompts for permanent deletion regardless of this setting; see [File Operations and Safety](File-Operations-and-Safety#portable-devices-mtpptp).

### Reset

**Reset to factory settings** returns local preferences to their initial value:

- Settings, saved folder styles, Quick Access entries, Recents history, and saved layouts and sessions.
- Native desktop preferences stored outside the UI: global shortcut, multiple-instance preference, Windows default folder handler, `Win+E` association, and saved folder exceptions.

Your files are not touched, and the app reloads to apply the defaults.

## Appearance

| Option | Default | Description |
| --- | --- | --- |
| Theme | CyberFiles | Choose between **CyberFiles** (dark), **Gray** (neutral gray) and **Light** (soft-contrast light surface). Each card previews the theme with the live accent tint, which you choose in the next row. |
| Accent tint | Cyan | Choose from ten accent tints: **Cyan**, **Blue**, **Violet**, **Pink**, **Rose**, **Red**, **Coral**, **Amber**, **Green**, and **Silver**. |
| Lister text size | Normal | Scales file-list rows and column headers together: **Small**, **Normal**, **Large**, or **Extra large**. |
| Show notification banners | On | Shows brief confirmations and alerts that close automatically. |
| Completed operations count | On | Shows on the status-bar operations center button how many operations finished since your last review; the count resets when you open the panel. |
| Notification duration | 3.2 s | Shown while notification banners are on. Sets how long notification banners stay on screen, from 1.5 to 15 seconds (in 0.5 s steps). Hovering over a banner pauses the countdown and a close button dismisses it. |
| Calculate folder sizes automatically | On | Calculates total folder size after holding the pointer over a folder for 2 seconds; pauses when you leave and cancels if you do not return soon. |
| Show tooltips | On | Shows contextual help when hovering over or focusing a control. |
| Toolbar labels | Bottom | Shows the name of each action next to its icon (**No label**, **Right**, **Left**, **Bottom**, or **Top**). Keyboard shortcuts remain available in each button tooltip. |
| Recent item style | On | Styles files and folders created or modified in the last 24 hours (bold with theme auto text color by default). Customize text color, bold, italic, optional highlight background color, preview the sample, or reset the style. |
| Hidden item style | On | Styles files and folders marked as hidden by the system when hidden items are toggled on in the file-list toolbar (italic with theme auto text color by default). Customize text color, bold, italic, optional highlight background color, preview the sample, or reset the style. |
| Image thumbnails in tooltips | On | Shows a thumbnail when hovering over an image file. |
| Thumbnails in the file views | On | Shows Explorer-style previews in Grid and Tiles (video frames, PDF and Office documents, audio album art, folder photo stacks, and HEIC or AVIF when codecs are installed) through the Windows Shell thumbnail pipeline. Turning this off can improve speed in network folders. |

## Navigation

| Option | Default | Description |
| --- | --- | --- |
| Folder tab position | Above the file list | Places the tab bar above or below the list or on the left or right of both panes. Change it here or from the tab-bar menu. |
| Drag over tabs | On (640 ms) | Activates an inactive tab when holding dragged files over it (both internal drags and drops from Windows). The delay before activation is configurable from 100 to 3000 ms. |
| Tab sizing | Automatic width | Configures horizontal tabs (**Automatic width** with optional equal width [Off] and shrink-to-fit [On, minimum 100 px, maximum 220 px], or **Fixed width** [160 px]) and vertical tabs (**Automatic width** or **Fixed width** [160 px]) in logical interface pixels that follow display scaling. |
| Tab close button (X) | Only on hover | Choose when to show the close button on horizontal and vertical tabs: **Only on hover**, **Active tab and on hover**, or **Always visible**. |
| Tab title marquee | On | Smoothly scrolls tab titles that do not fit when hovered or focused, then returns to the start; turn off to always keep the ellipsis. |
| Show new tab button | On (Default folder) | Controls visibility of the `+` tab button and configures what a new tab opens (**Current folder**, **Duplicate tab**, **Default folder**, **Home folder**, **Empty tab**, or a chosen **Location**). **Ctrl+T** and New tab use the chosen action even when the button is hidden. |
| Double-click the tab bar to open a tab | On (Default folder) | Opens a tab when double-clicking empty space on the tab bar, with its own configurable tab-contents action. |
| Default folder for new tabs | This PC | Sets the default folder used whenever a new-tab action (or `Win+E`) is set to **Default folder**, with a folder picker and a **Use This PC** reset button. |
| Open sidebar locations in a new tab | On | Opens a selected drive, portable device, or frequent folder from the sidebar in a new tab. |
| Insert new tabs next to the current tab | On | Places new tabs immediately to the right of the active tab; when off, adds them at the end. |
| Open files and folders with a single click | Off | When off, one click selects and double-click opens. When on, one click opens items (Recycle Bin items still require a double-click). |
| Double-click empty space to go up one level | On | Double-clicking unused space in a file pane navigates to its parent folder. |
| Typing activates the filter | On | The first letter typed in a pane fills the filter bar (including when items are selected) instead of jumping to the first matching name. Turn off to use the classic type-ahead jump. |

Quick Access sorting (**Manual**, **A–Z**, or **Z–A**) is controlled directly from the sidebar.

## Folders

| Option | Default | Description |
| --- | --- | --- |
| Keep style between folders (Lock) | Off | Preserves view, sorting, and Details column widths while navigating when enabled. When off, each folder uses its defaults. Synced with the Lock toggle in the file-pane toolbar. |
| Saved folder styles | None | Lists per-folder styles saved with **Save style for this folder** in the context menu. Edit each path's View, Sort by, Direction, and Group by settings, or remove saved styles here. |

## Shortcuts

| Option | Default | Description |
| --- | --- | --- |
| Global shortcut | On (Alt+Shift+F) | Desktop-only. Shows or hides CyberFiles even while it is in the system tray. Toggle it on or off, record a new combination (must include at least one modifier key: Alt, Ctrl, Shift, or Windows; **Esc** cancels), or restore `Alt+Shift+F`. Reports an error if another app owns the combination. |
| Right-click mouse gestures | On | Hold the right mouse button in the file list and drag left or right to go back or forward, or up or down to jump to the start or end of the list. Changing direction sharply or holding for 2 seconds cancels; a normal right-click opens the context menu. |

Desktop-only options, including the global shortcut, multiple-instance control, and Windows integration, are available only in the Windows desktop app.
