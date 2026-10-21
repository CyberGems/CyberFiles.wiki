# How Do You Use CyberFiles

## Start from This PC

The desktop app opens to a This PC view instead of choosing a folder for you. It shows available drives and shortcuts to common Windows folders such as Desktop, Documents, Downloads, Pictures, Music, and Videos. Select a drive or folder to begin browsing. Niche locations such as 3D Objects are intentionally not included.

The sidebar also provides locations and recent items. Opening a sidebar location in a new tab is enabled by default and can be changed in [Settings](Settings). Large directories load progressively: scrolling near the end adds more rows automatically while the status bar keeps the full file, folder, and item counts.

## Quick Access

Add a folder from the sidebar's **+** button or right-click a folder in the file list and choose **Add to Quick Access**. Custom shortcuts can be renamed or removed from the sidebar.

Choose **Manual** to arrange shortcuts by dragging their grip. With a grip focused, **Alt+Up** and **Alt+Down** also move it. Choose **A–Z** or **Z–A** to sort by name. CyberFiles remembers the selected sort mode and manual order on this device.

## Navigate folders

- Double-click a folder or press **Enter** to open it.
- Use the address bar to move around: each segment is clickable, a parent segment navigates back, and clicking the current segment refreshes the listing. The chevron at the right edge opens recent folders.
- Press **Backspace** to go to the parent folder.
- When enabled, double-clicking an empty area of the file pane also goes to the parent folder. This behavior can be turned off in Settings.
- Use the folder tabs to keep locations open. Each pane has its own tabs and navigation state. Right-click a tab for options to duplicate, rename, color, lock, reopen, or close tabs. Right-click the tab bar to move it above or below the list or to either side of the pane.
- Use the layout controls to switch between a single pane, vertical split, or horizontal split.

With mouse gestures enabled, hold the right mouse button in the file list and drag left to go back, right to go forward, up to reach the start of the list, or down to reach the end. Changing direction sharply or holding for two seconds cancels the gesture, and a plain right-click still opens the context menu.

After entering a folder, the sidebar shows that folder's context instead of returning to the location launcher. Use its Home button to return to the launcher, copy the folder path, or create a ZIP of the current folder when available.

## Choose a view

The available views include Details, Compact, and icon-based views. In Details view, the columns show extension, name, size, and modified date. Drag a column divider to resize it, and use the headers to sort.

The Lock control keeps the current view style, sort order, and Details column widths while navigating to another folder. Lock is on by default. With Lock off, folders use their default style instead. Media folders can choose an icon or thumbnail-oriented default.

Use Flat view in the desktop app to list items from all visible subfolders in one recursive list. The control is available when the open folder has visible subfolders. Turn it off to return to direct contents only.

## Select and inspect items

Click an item to select it. Use **Ctrl+A** to select all visible items. Hold **Shift** while clicking or pressing an arrow key to select a range. With the file list focused, type a filename to jump to a matching item. Selecting an item reveals contextual actions and can populate the right-side preview and properties pane. In the desktop app, the Windows properties button opens the original Windows properties dialog for a supported filesystem item. Folder tooltips and the Properties pane show direct child counts and a content-type summary.

When the selection is cleared, the right-side pane can show the folder currently being browsed. Clicking an unused area of the file pane clears the current selection. If the right-side pane is closed, use the preview or Properties action to open it. The status bar summarizes folder contents, selection size, and the active drive capacity. Hover over its storage or clock details to see larger breakdowns, including the full date and time.

## Archive files

Select a ZIP or RAR file to preview its entries in the right-side pane. Password-protected archives prompt for a password when needed. Use the contextual actions to extract the archive here or into a folder named after the archive. CyberFiles can create ZIP files from selected items or the current folder; ZIP creation does not currently add a password.

## Commands and navigation

Press **Ctrl+K** to search commands and locations in the command palette.

## Search

Press **Ctrl+F** to search by name, path, and content that CyberFiles can read. Available content depends on the file type and the current search implementation. Search is not a promise that every format is indexed. Use the search-history control to reuse or remove recent queries, or clear the history.

## Important before changing files

In the Windows desktop app, Copy, Move, Rename, Batch Rename, New Folder, and archive operations change the real filesystem. Review the source and destination before confirming an operation. Name conflicts are given a distinct name instead of overwriting the existing item. Some operations can report partial completion when individual paths fail. See [File Operations and Safety](File-Operations-and-Safety) for current limits. Recent supported operations can be undone from the toolbar history. The browser preview is for UI testing and does not perform these native disk operations.
