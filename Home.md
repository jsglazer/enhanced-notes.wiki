# Enhanced Notes Wiki

Welcome to the **Enhanced Notes** wiki! Enhanced Notes is a Zotero plugin designed to expand the capabilities of native Zotero notes and sync them seamlessly to external applications (like Obsidian).

This is an independently maintained fork of windingwind's original `zotero-better-notes` plugin, reusing substantial portions of that codebase — full credit to windingwind for the original plugin. Enhanced Notes introduces a sandboxed Liquid template engine, native annotation color labels, multiple notes per item, automatic 3-way sync merge, and cleaner Obsidian exports.

Enhanced Notes is not affiliated with or endorsed by windingwind — please file Enhanced Notes-specific issues and questions on [this repo's issue tracker](https://github.com/jsglazer/enhanced-notes/issues), not upstream.

If you are upgrading from windingwind's legacy plugin, please read the **[[Migration]]** guide first.

---

## Features Reference

Use the links below to explore the detailed documentation for each of the core features in Enhanced Notes:

- **[[Templates]]** — Sandboxed Liquid template engine, data models, filters, and legacy JS migration.
- **[[File Sync]]** — Syncing notes to Markdown, background watching, 3-way merge, and conflict handling.
- **[[Multiple Notes per Item]]** — Handling multiple export files per item and resolving name clashes.
- **[[Annotation Color Labels]]** — Labeling highlight colors and grouping annotations.
- **[[Note Linking]]** — Inbound/outbound bidirectional links between notes.
- **[[Export]]** — Exporting to Markdown, PDF, DOCX, LaTeX, and FreeMind.
- **[[Import]]** — Importing external Markdown files as Zotero notes.
- **[[Math]]** — KaTeX math rendering in notes.
- **[[Command Palette]]** — Note editor command shortcuts (`/` menu).
- **[[Workspace]]** — The dedicated notes workspace layout.
- **[[Relation Graph]]** — Visualizing note link connections.

---

## Installation

1. Download the latest `enhanced-notes.xpi` from the [releases page](https://github.com/jsglazer/enhanced-notes/releases).
2. In Zotero, go to **Tools → Plugins**.
3. Click the gear icon in the top right and select **Install Plugin From File**.
4. Select the downloaded `.xpi` file and restart Zotero.

## Global Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌃⌥L` | Open the Link Creator |
| `⌃⌥S` | Run sync (syncs all notes immediately) |
| `⌃⌥M` | Open Sync Manager |
| `⌃⌥T` | Open Template Editor |
| `⌃⌥P` | Open Zotero Plugins window |

---

*Wiki compiled by Claude.*
