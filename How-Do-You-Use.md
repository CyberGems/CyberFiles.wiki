**English** · [Español](How-Do-You-Use-es)

# How Do You Use CyberFiles

## Start from This PC

The desktop app opens to a This PC view instead of choosing a folder for you. It shows:

- Available drives.
- Connected portable devices (phones, tablets, and cameras over MTP/PTP).
- Shortcuts to common Windows folders: Desktop, Documents, Downloads, Pictures, Music, and Videos.

Select a drive, device, or folder to begin browsing. Niche locations such as 3D Objects are intentionally not included.

The sidebar holds locations only: Quick Access, drives, connected portable devices, advanced Windows folders, the Recycle Bin and Recents.

- Opening a sidebar location in a new tab is enabled by default and can be changed in [Settings](Settings).
- Hide the panel with **Ctrl+L**, the button next to the properties toggle, or the command palette. Both panes then take the full width, and the choice is saved on this device automatically.
- Large directories load progressively: scrolling near the end adds more rows automatically while the status bar keeps the full file, folder, and item counts.

## Portable devices (MTP/PTP)

Connected phones, tablets, and cameras appear automatically in **This PC**, the sidebar, and the command palette (**Ctrl+K**) with device icons and storage capacity bars. USB storage devices that already have a standard drive letter appear only as drives so nothing is duplicated.

Opening a device navigates through virtual `mtp:\` paths (for example, `mtp:\Device Name\Internal storage\DCIM`). Inside a storage folder you can:

- Browse subfolders and view thumbnails and file previews (text, images, PDFs, audio, and video).
- Create folders or text files and paste images from the clipboard.
- Rename items.
- Run queued copy or move transfers with progress.
- Open the folder in Windows File Explorer or inspect Windows properties.

CyberFiles notifies you when a portable device connects or disconnects.

If a phone is locked or set to Charge Only, it still appears so you can open it and see guidance to unlock the screen and choose **File Transfer (MTP)**, with a **Refresh** button. CyberFiles also refreshes an open device view automatically once Windows detects the USB mode change.

See [File Operations and Safety](File-Operations-and-Safety#portable-devices-mtpptp) for permanent deletion and current MTP limits.

## Quick Access

Add a folder from the sidebar's **+** button or right-click a folder in the file list and choose **Add to Quick Access**. Custom shortcuts can be renamed or removed from the sidebar.

Choose **Manual** to arrange shortcuts by dragging their grip. With a grip focused, **Alt+Up** and **Alt+Down** also move it. Choose **A–Z** or **Z–A** to sort by name. CyberFiles remembers the selected sort mode and manual order on this device.

## Recents

**Recents** is a virtual location in the sidebar that lists the files you opened or previewed in CyberFiles, newest first. It is fed by the app's own access log, not by Windows. In Details view the modified column becomes **Last opened**, so you can sort by it.

Right-click an entry to remove it from the list, or clear the whole history from the pane menu.

Paste, drop, create and compress actions are unavailable there, as in the Recycle Bin, because the location has no folder of its own.

## Navigate folders

- Double-click a folder or press **Enter** to open it.
- Use the address bar to move around: each segment is clickable, a parent segment navigates back, and clicking the current segment refreshes the listing. The chevron at the right edge opens recent folders. Typing or pasting a file path opens the file with its Windows default app.
- Press **Backspace** to go to the parent folder.
- When enabled, double-clicking an empty area of the file pane also goes to the parent folder. This behavior can be turned off in Settings.
- Use the folder tabs to keep locations open. Each pane has its own tabs and navigation state. Right-click a tab for options to duplicate, rename, color, lock, reopen, or close tabs. Right-click the tab bar to move it above or below the list or to either side of the pane. When the bar overflows, partially clipped tabs reveal on hover.
- The **tabs list** button on the tab bar opens every open tab with a search by name or path.

  - Click an entry to jump to that tab, use its X to close it, or close everything except the active tab from the footer.
  - When the tab bar fills up, scroll arrows (press and hold to glide) keep every tab reachable, and the add button sits next to the last tab while there is room.
- Use the layout controls to switch between a single pane, vertical split, or horizontal split.

With mouse gestures enabled, hold the right mouse button in the file list and drag left to go back, right to go forward, up to reach the start of the list, or down to reach the end. Changing direction sharply or holding for two seconds cancels the gesture, and a plain right-click still opens the context menu.

The sidebar never switches away from the locations tree when you navigate or select something, so the tree stays available while you work. Copy the current folder path, create a ZIP of it, or open the Windows properties dialog from the pane's action bar and context menu.

## Choose a view

Four views are available: Details, List, Grid, and Tiles. **Ctrl+1** through **Ctrl+4** switch between them, and the view menus in the pane, the context menu, and the header offer the same choices.

In Details view, columns show name, type, size, created date, and modified date. Right-click any column header to show extension or Windows attributes (`R`, `H`, `S`) columns, drag a divider to resize, and click headers to sort.

Grid and Tiles draw the same previews as Windows File Explorer, through the Shell's own thumbnail pipeline:

- Video frames and audio album art.
- PDF and Office first pages.
- Photo stacks for folders that contain images.
- HEIC or AVIF when Windows has a codec for them.

Formats without a preview provider fall back to the file icon, and the **Thumbnails in the file views** toggle in [Settings](Settings) turns item thumbnails off.

**Ctrl+mouse wheel** or **Ctrl+=** / **Ctrl+-** steps the Grid and Tiles preview cells through four sizes, remembered per folder; the view menus offer the same sizes.

The Lock control keeps the current view style, sort order, and Details column widths while navigating to another folder. Lock is off by default, so folders use their saved style or open with an automatic default view (pictures, music, video, or Explorer icon-mode folders use Grid automatically).

Use Flat view in the desktop app to list items from all visible subfolders in one recursive list. The control is available when the open folder has visible subfolders. Turn it off to return to direct contents only.

## Layouts, sessions, and workspaces

Daily panel preferences persist by themselves. The pane arrangement (single pane, vertical or horizontal split), the sidebar and preview visibility, the split sizes, the folder tab position, and the Details column order and widths are saved on this device after every change, and CyberFiles reopens with the same arrangement.

The **Layouts and sessions** manager (toolbar button in the header, also reachable from the command palette) stores named snapshots on top of that:

- A **layout profile** keeps the arrangement, split sizes, columns, and tab position at the time it is saved. Loading a profile applies its snapshot immediately; this is expected, because restoring a profile must reproduce exactly what it stored. The manager marks the profile in use as **Active** and shows **Saved** or **Unsaved** depending on whether the current arrangement matches its snapshot.
- A **session profile** keeps the tabs, folders, and navigation history of both panes.
- A **workspace** pairs one layout profile and one session profile into a single switch that you can load at any time.

Closing CyberFiles with unsaved layout or session changes asks what to do before quitting: **Save and continue** writes the current state into the active profiles, and **Discard changes** leaves the profiles as they were. Loading a different profile, workspace, or session prompts the same question first.

If CyberFiles is force-closed, crashes, or the power cuts, the tabs in use (including their history and active filters) are continuously snapshotted to disk through atomic writes.

The next launch opens a **Session recovery** dialog comparing what was in flight against the session that would boot normally:

- Tab counts.
- Per-tab status.
- The active tab of each pane.

Choose to recover or discard. A clean quit clears the snapshot, so the dialog only appears after a real failure. With multiple instances allowed, the snapshot is shared between instances and the last writer wins.

The first time a version of CyberFiles with this profile system runs, the appearance in use at that moment is kept in profiles named **Previous layout** and **Previous session** (in the Spanish interface, **Diseño anterior** and **Sesión anterior**), as long as it differs from the built-in default. You can load, rename, or delete them like any other profile.

## Select and inspect items

Click an item to select it. Use **Ctrl+A** to select all visible items. Hold **Shift** while clicking or pressing an arrow key to select a range. With the file list focused, typing fills the pane's filter; turn off **Typing activates the filter** in [Settings](Settings) to jump to a matching filename instead.

Each pane has a single action row:

- With nothing selected it holds the filter, the item count and the menu.
- With a selection it swaps to the count chip, the pane actions (copy, move, rename, copy path, delete) and the same menu.

Clicking the name of an already selected item starts an inline rename.

Selecting an item also populates the right-side preview and properties pane:

- Audio and video files play in place with player controls, streaming from disk.
- Formats the player cannot handle offer to open the file with its application.
- In the desktop app, the Windows properties button (**Alt+Enter**) opens the original Windows properties dialog, while **Ctrl+Enter** opens the built-in **Timestamps & attributes** editor.
- The Properties panel shows `R` (Read-only), `H` (Hidden), and `S` (System) attribute badges and full file or folder metadata.
- Folder tooltips, Size-column calculations, Properties folder scans, and archive previews cancel immediately if you move the pointer away or change selection.
- Focusing the filter bar opens persistent filter history with pinned queries, and context menus include Explorer's integrated **Show more options** flyout with native icons.

When the selection is cleared, the right-side pane can show the folder currently being browsed. Clicking an unused area of the file pane clears the current selection. If the right-side pane is closed, use the preview or Properties action to open it.

The status bar summarizes folder contents, selection size, and the active drive capacity. Its counters are buttons:

- The item count opens the selection shortcuts (all, files only, folders only).
- The selected count clears the selection.
- The folder size explains what it adds up.

Hover over its storage or clock details to see larger breakdowns, including the full date and time.

## Drag and drop

Inside CyberFiles, drag items between panes or onto folders, breadcrumbs, tabs, and sidebar locations to copy or move them, with a floating badge showing the target and action before you drop.

- **Onto the address bar**: drop a folder on the empty part of the bar to open it, or drop a file to show the folder that holds it with the file selected. Dropping several items at once works only when they all live in the same folder; otherwise CyberFiles explains why nothing happened. Breadcrumb segments inside the bar keep their copy or move behaviour.

  - The badge changes to **Go to** with an arrow, so it is clear the drop navigates instead of copying.
  - This works for items dragged from a pane and for items dragged from Windows.
- **From Windows into CyberFiles**: drag files or folders from the Desktop or Windows File Explorer onto any file pane, folder row or tile, breadcrumb segment, inactive tab (hovering activates the tab according to your tab-hover setting), This PC folder or drive card, or sidebar location (Quick Access, folder tree, or drives).

  - Moving near the edges of a scrollable file list scrolls it automatically.
  - Hold **Ctrl** to copy or **Shift** to move; the floating badge updates live while you drag.
- **From CyberFiles to Windows**: drag selected items past the outer edge of the CyberFiles window to hand off seamlessly to native Windows drag-and-drop onto the Desktop, File Explorer, or other desktop apps.

  - Local and network paths allow copy, move, and link, refreshing the source pane when done.
  - Portable device (MTP) items allow copy only.
  - See [File Operations and Safety](File-Operations-and-Safety#system-drag-and-drop-rules) for full rules and limits.

## Archive files

Select a ZIP or RAR file to preview its entries in the right-side pane. Password-protected archives prompt for a password when needed. Use the contextual actions to extract the archive here or into a folder named after the archive. CyberFiles can create ZIP files from selected items or the current folder; ZIP creation does not currently add a password.

## Commands and navigation

Press **Ctrl+K** to search commands and locations in the command palette.

## Search

Press **Ctrl+F** to search by name, path, and content that CyberFiles can read. Available content depends on the file type and the current search implementation. Search is not a promise that every format is indexed. Use the search-history control to reuse or remove recent queries, or clear the history.

## Important before changing files

In the Windows desktop app, Copy, Move, Rename, Batch Rename, New Folder, and archive operations change the real filesystem.

- Review the source and destination before confirming an operation.
- Name conflicts are given a distinct name instead of overwriting the existing item.
- Some operations can report partial completion when individual paths fail.
- Recent supported operations can be undone from the toolbar history or from the pane context menu.

See [File Operations and Safety](File-Operations-and-Safety) for current limits. The browser preview is for UI testing and does not perform these native disk operations.
