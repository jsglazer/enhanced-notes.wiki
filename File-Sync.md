# File Sync

Better Notes allows you to synchronize your Zotero notes directly with Markdown (`.md`) files on your local disk. This makes it easy to edit your notes using external markdown editors (like Obsidian) and have the changes flow bidirectionally.

---

## Core Features

### 1. Bidirectional Background Sync
- **Local File Writing**: Notes are exported to `.md` files on your local drive.
- **Background Monitor**: Better Notes runs a background file watcher that monitors the exported files on a timer (default: every 30 seconds). 
- **Automatic Imports**: Even while Zotero is unfocused, modifications made in your external markdown editor are detected and synced back into Zotero.

### 2. Automatic 3-Way Merge
When edits occur simultaneously in both Zotero and the local file:
- **Non-Conflicting Edits**: Better Notes executes an automatic **3-way merge** to integrate changes from both sides seamlessly without user intervention.
- **Conflict Handling**: If conflicting edits occur on the exact same line/section, a **diff view** is surfaced to let you review and resolve the conflict manually.

### 3. Keystroke Protection (Focus Guard)
To prevent incoming syncs from overwriting text while you are actively typing inside Zotero:
- If a note is currently open and focused in the Zotero editor, sync updates are temporarily paused.
- The note will only refresh once Zotero detects that you have stopped typing for a few seconds, ensuring that your active edits are never overridden by external disk changes.

---

## Managing Sync

You can access the Sync Manager by pressing the **`⌃⌥M`** keyboard shortcut or selecting it from the Tools menu. In the Sync Manager, you can:
- Configure the sync folder path.
- Change the sync interval (default 30 s).
- Track which files are synced and view active merge conflicts.
- Force an immediate synchronization using **`⌃⌥S`**.
