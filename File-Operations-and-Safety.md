# File Operations and Safety

This page distinguishes real filesystem changes from interface actions that are not connected to the disk yet. The distinction is important: do not rely on a session-only action to copy, move, rename, or create real files.

## Current behavior

| Action | What it does now |
| --- | --- |
| Browse a folder | The Windows desktop app reads the selected filesystem location and displays its entries. Symbolic-link entries are skipped during directory listing. |
| Copy to the opposite pane | Creates copies in CyberFiles' in-memory session model. It does not write files to disk. |
| Move to the opposite pane | Changes paths in the in-memory session model. It does not move files on disk. |
| Rename or batch rename | Updates names in the in-memory session model. It does not rename files on disk. |
| New Folder | Adds a folder to the in-memory session model. It does not create a directory on disk. |
| Copy Path | Copies the displayed path text to the clipboard. It does not copy the file. |
| Delete | In the Windows desktop app, asks for confirmation and then requests that Windows move supported items to the Recycle Bin. |
| Empty Recycle Bin | After a separate confirmation, permanently empties the Windows Recycle Bin. This cannot be undone. |

The in-memory operations are useful for exercising the interface, but their results are not durable filesystem changes. Refreshing or restarting can discard them.

## Delete and network locations

CyberFiles currently allows its native Recycle Bin delete operation only for canonicalized, absolute paths on local fixed or removable drives. It rejects UNC paths, mapped network drives, optical media, unsupported drive types, filesystem roots, and symbolic links. Failed paths are reported rather than silently falling back to permanent deletion.

This is an implementation safety boundary, not a general claim that Windows cannot delete network files. A network share can be browsable while CyberFiles still refuses to send a path from it to the Recycle Bin. Use Windows Explorer for network deletion until CyberFiles adds and documents a supported network workflow.

CyberFiles uses the Windows Shell `IFileOperation` interface with the recycle-on-delete flag for supported deletes. See Microsoft's [IFileOperation documentation](https://learn.microsoft.com/en-us/windows/win32/api/shobjidl_core/nn-shobjidl_core-ifileoperation).

## Recycle Bin status and emptying

The status indicator queries Windows Recycle Bin information for local fixed and removable drives. A query error, or having no eligible drives to query, can make the status unavailable. Network shares and optical drives are not included in this displayed total. See Microsoft's [SHQueryRecycleBinW documentation](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shqueryrecyclebinw).

The Empty Recycle Bin action passes a null drive path to the Windows Shell. Windows defines a null or empty path as emptying the Recycle Bins on all drives. As a result, the emptying scope can be broader than the local-drive-only status total. CyberFiles shows a confirmation first, but the action is permanent and Windows provides no undo for it. See Microsoft's [SHEmptyRecycleBinW documentation](https://learn.microsoft.com/en-us/windows/win32/api/shellapi/nf-shellapi-shemptyrecyclebinw).

## Safe-use guidance

- Treat Copy, Move, Rename, Batch Rename, and New Folder as interface-only actions until their filesystem implementation is completed and verified.
- Review the selected paths in the delete confirmation before proceeding.
- Do not use Empty Recycle Bin unless you intend to permanently remove its contents across drives.
- For network paths or unsupported drives, use Windows Explorer.
- If a delete fails, read the reported per-item error. CyberFiles does not promise to bypass Windows permissions or drive restrictions.
