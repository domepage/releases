# Chapter 2 — Editing, Rich Blocks & Productivity

The **Domepage** editor combines the writing speed of Markdown with the visual comfort of a modern word processor. Every rich block is persisted as standard Markdown on disk to preserve full portability of your documents.

---

## 1. Hybrid Editing: Visual Mode (WYSIWYG) & Raw Mode

Two editing modes are available and can be toggled at any time from the toolbar:

- **Visual Mode (WYSIWYG by default):** Live formatting with faithful typography, interactive tables, colored callouts, vector diagrams, and dynamic components.
- **Raw Markdown Mode:** Direct view of the source Markdown text to inspect structure, perform technical copy-paste, or check a metadata block.

> [!NOTE]
> **Permission enforcement:**\
> When you open a document in a workspace where your role is `VIEWER`, a status banner indicates read-only mode and all editing controls are automatically locked.

---

## 2. The Slash Contextual Menu (`/`)

Type `/` on an empty line (or after a space) to open the floating insertion menu without leaving the keyboard. You can then **type the first letters of a command directly** (e.g. `/tab`, `/merm`, `/kan`, `/ai`) to filter the list in real time and immediately surface the item you want. Commands are organized by thematic category:

| Category | Available Blocks & Commands |
| --- | --- |
| **AI Assistance** | AI Assistant (`/ai`) to draft, rephrase, or transform content |
| **Headings & Structure** | Heading 1, Heading 2, Heading 3 |
| **Lists** | Bullet list, Numbered list, Interactive task checklist |
| **Formatting & Quotes** | Blockquote, Horizontal rule, Syntax-highlighted code block |
| **Tables & Data** | 3×3 Markdown table with header row |
| **Semantic Callouts** | Note, Tip, Important, Warning, Caution |
| **Rich Content & Diagrams** | Mermaid diagram, KaTeX formula, Calendar, Weekly schedule, Date & Time, Date pill (`📅`) |
| **Collaboration & Governance** | Discussion thread, Page Properties, Properties Report, Kanban Board, Tasks Report |
| **Extensions & Add-ons** | Blocks provided by extensions enabled on your instance |

Use `↑` / `↓` to browse the list, `Enter` to insert, and `Esc` to cancel.

![Slash Contextual Menu (/)](images/02_slash_menu.png)

---

## 3. Sticky Toolbar, "Insert" Menu & Block Reordering

### Sticky toolbar

The toolbar stays visible as you scroll down the page and provides:

- **Typographic formatting:** Bold (`Ctrl+B` / `Cmd+B`), Italic (`Ctrl+I` / `Cmd+I`), Strikethrough, Inline code, Headings, Lists, Quotes, Code blocks, and Links.
- **"Insert" menu:** Table of Contents (TOC), Date & Time (`YYYY-MM-DD HH:mm`), Image (gallery or upload), Table, Calendar, Weekly schedule, Mermaid diagram, KaTeX formula, governance blocks, and extensions.

### Quick block reordering (*Drag Handle*)

Hover over the left margin of a paragraph, heading, list, or structured block to reveal its **drag handle**. Drag and drop the block to its new position to reorganize your page without cut-and-paste.

---

## 4. Semantic Callouts (GFM Callouts)

Highlight critical information, tips, and alerts using the five GitHub Flavored Markdown callouts:

```markdown
> [!NOTE]
> Useful background context for the reader.

> [!TIP]
> Practical advice or methodological recommendation.

> [!IMPORTANT]
> Essential directive that must be followed.

> [!WARNING]
> Warning about a risk or point of caution.

> [!CAUTION]
> Critical alert or irreversible operation.
```

They can be inserted either via the `/` menu or typed directly using the standard `> [!TYPE]` syntax.

---

## 5. Live & Interactive Markdown Tables

Domepage tables offer built-in analysis capabilities right on screen:

### Sorting and filtering without altering the source

- **One-click sorting:** Click a column header to sort rows in ascending or descending order (alphabetical, numeric, or chronological).
- **Instant filtering:** Type a keyword in the filter field above the table to isolate matching rows, with a live match counter.
- **Reset:** Click `↺` to restore the original order and view.

### Contextual structure sub-toolbar

When your cursor is inside a table, a dedicated sub-toolbar lets you:

- Align a column's content (left, center, right).
- Insert or delete a column (before / after).
- Insert or delete a row (above / below).
- Delete the entire table.

---

## 6. Date Pills (`//`), Calendar & Weekly Schedule

### Interactive date pills (`📅 YYYY-MM-DD`)

To quickly insert a deadline or milestone date inside a paragraph or task list:

- Type `//` directly in the text (or `/date` from the Slash menu).
- Pick the date in the visual selector. It renders as an interactive pill `📅 2026-11-28`, automatically usable by collaborative task tracking.

### Monthly calendar (`calendar`)

Ideal for visualizing project milestones, releases, tasks, or time off directly inside a page:

- Insert the block via `/calendar` or the *Insert* menu.
- Navigate month by month and click any day to add or edit an event (title, date range, color, and description).
- **Dynamic data feeds:** You can link a **Page Properties table** to the calendar to automatically project dated records, and **any task with a date (**`📅 YYYY-MM-DD`**) is automatically added to it**.

Contents of a `calendar` code block:

```text
[2026-11-15]
Project Kickoff #blue : Kickoff committee
[2026-11-22 -> 2026-11-24]
Security Audit #red : Architecture review and penetration testing
```

### Weekly time-slot schedule (`agenda`)

Designed for timetables, on-call rotations, or training schedules:

- Insert the block via `/agenda` or the *Insert* menu.
- Fill in your Monday-to-Sunday slots with start/end times and color tags (`#blue`, `#green`, `#red`, `#orange`).

Contents of an `agenda` code block:

```text
[Monday]
09:00 - 10:30 : Team Sync #blue
14:00 - 16:00 : Architecture Workshop #green
[Thursday]
11:00 - 12:00 : Sprint Review #orange
```

---

## 7. Mermaid Diagrams & KaTeX Math Formulas

### Mermaid diagrams

Insert flowcharts, sequence diagrams, state diagrams, or architecture schemas via `/mermaid`:

- The editor opens in **Split-View**: source code on the left, live vector preview on the right.
- Built-in syntax assistance provides ready-to-use templates.

![Mermaid Split-View Diagram Editor](images/02_mermaid_view.png)

### KaTeX (LaTeX) formulas

- **Inline:** Wrap an expression in single dollar signs (e.g. `$E = mc^2$`).
- **Block:** Use `/katex` or `/math` to author complex equations with instant vector rendering.

---

## 8. Image Management & Workspace Gallery

Media insertion is seamlessly integrated into your writing flow:

- **Direct copy-paste (**`Ctrl+V` **/** `Cmd+V`**):** Paste a screenshot from your clipboard; the file is automatically uploaded and referenced at your cursor.
- **Drag & Drop:** Drop an image file (`.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.webp`) directly onto the page.
- **Image gallery:** Open the image picker from the toolbar to reuse an image already stored in the workspace or delete an obsolete one.
- **Shared storage:** Media files are saved in the workspace's hidden `.images/` folder and referenced via portable relative paths.

---

## 9. Page Templates

Standardize meeting notes, specifications, incident reports, or procedures using templates:

- Templates are stored as Markdown files in `.templates/` and managed from the visual template manager (accessible via `Ctrl+K` &gt; *Open Document Templates*).
- When creating a new document or ticket, select a template to instantly pre-populate the structure, callouts, and page properties.

---

## Key Editing Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl + B` / `Cmd + B` | Bold |
| `Ctrl + I` / `Cmd + I` | Italic |
| `/` | Open the contextual block insertion menu |
| `//` | Insert an interactive date pill (`📅`) |
| `@` | Mention a collaborator |
| `Ctrl + V` / `Cmd + V` | Paste an image from the clipboard |
| `Shift + Enter` | Soft line break within the same paragraph |

---

> [!NOTE]
> **Next step:**\
> Continue to [Chapter 3 — Metadata, Workflows, Tickets, Kanban & Tasks](03_metadata_and_reports.md) to turn your documents into a full operational management system.