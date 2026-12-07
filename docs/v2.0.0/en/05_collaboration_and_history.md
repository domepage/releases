# Chapter 5 — Real-Time Collaboration, Discussions & Git Time Machine

**Domepage** enables multiple teams to draft, review, approve, and audit the same documents simultaneously, with no blocking locks and no risk of overwriting work.

---

## 1. Conflict-Free Real-Time Co-Authoring (CRDT)

When multiple collaborators open the same page:

- **Live presence:** An indicator shows participants currently connected to the document.
- **Multi-user cursors:** Each contributor is identified by their display name and a distinct color as they type.
- **Automatic conflict-free merging:** The in-memory CRDT engine (Yjs) synchronizes edits in real time, even when multiple people edit the same paragraph.
- **Continuous persistence & conflict protection:** Changes are automatically saved to disk on a debounced schedule with single-leader election. Status banners immediately alert you to read-only transitions, concurrent session limits, external disk edits, or document renames/deletions.

---

## 2. Mentions (`@user`), Subscriptions & Notifications

### Mentioning a collaborator

- Type `@` followed by the first letters of a username in the document body, a task, or a comment.
- Select the person from the autocomplete menu to insert a collaborative badge (`@alex`).

### Watching a document (*Subscribe / Watch*)

Enable watching on a key page to be notified automatically of important updates (workflow status transitions, new discussions, or edits).

### Notification Center (The Bell)

- A badge on the bell icon in the TopBar shows your unread notification count.
- Click a notification to open the corresponding document directly.
- Mark notifications as read individually or in one click (**Mark all as read**).
- Smart delta filtering prevents duplicates: only a new mention or new event triggers an alert.

---

## 3. Two Complementary Discussion Levels

Domepage separates temporary review feedback from permanent decisions:

### A. Contextual Inline Comments

Ideal for reviewing and refining specific wording:

1. Select a word, sentence, or paragraph.
2. Click the comment icon to open a thread anchored to that passage in the **Right Inspector Panel**.
3. Exchange replies with your team, then click **Resolve** once the point is settled to clear the highlight.

Inline threads are stored in the hidden `.comments/` directory so they never clutter the primary Markdown content.

### B. Append-Only Discussion Thread (*Append-Only Footer*)

Ideal for recording approvals, steering committee decisions, or architecture reviews:

- Type `/discussion` to insert a **Discussion thread** in the page footer.
- In the **visual (WYSIWYG)** editor, every added entry is **timestamped, signed, and locked** (non-editable and non-deletable), forming an *Audit Trail* directly embedded in the Markdown file.
- **Enforcing immutability in Raw mode via RBAC:** Because the content remains standard Markdown on disk, you can revoke the `doc.raw_edit` (*Edit in Raw Markdown*) permission from a role in the **Roles & Permissions** matrix (`/admin`) to prevent any alteration of the thread via Raw mode.

---

## 4. Right Inspector Panel

The Inspector panel centralizes all contextual information for the open document:

- **Page Outline:** Dynamic table of contents generated from headings (`H1` to `H3`) to jump rapidly through long documents.
- **Tags:** Visual addition and removal of document labels.
- **Backlinks:** List of referencing pages and direct access to the Knowledge Graph.
- **Comments:** Feed of open and resolved inline comments.
- **Collaboration & History:** Active participants overview and quick access to previous versions.

---

## 5. Git Time Machine & Visual Diff Viewer

Every document benefits from full Git-backed version history, usable without any command-line knowledge:

### Freezing a manual milestone

Beyond automatic commits triggered by workflow transitions and renames, you can record a named version at any time:

1. Open the document history and click **Freeze a version**.
2. Enter an explicit label (e.g. *Leadership Review v1.0*, *Pre-publication freeze*).
3. Domepage creates a timestamped Git commit attributed to your account.

### Comparing and restoring (*Diff Viewer*)

1. Browse the revision timeline with author, date, and commit message (history remains continuous even if the file was renamed or moved).
2. Select a version to open the side-by-side **Visual Diff Viewer**: additions appear in **green** and deletions in **red**.
3. Click **Restore** to immediately roll back to that revision; the update is instantly propagated to disk and to the editors of all connected users.

![Git Time Machine Visual Diff Viewer](images/05_time_machine_diff.png)

---

## Which Collaboration Tool Should You Choose?

| Need | Recommended Tool | Location |
| --- | --- | --- |
| **Ask a colleague for input** | `@user` mention | Document body, task, or comment |
| **Stay informed of page changes** | Subscription (*Watch*) | TopBar / Notifications |
| **Discuss wording to revise** | Inline Comment | Right Inspector panel |
| **Archive a decision or approval** | Append-Only Discussion Thread | Document footer |
| **Audit or revert a change** | Time Machine & Diff Viewer | Document history |

---

> [!NOTE]
> **Next step:**\
> Continue to [Chapter 6 — Administration, Workspaces, Security & Monitoring](06_administration_and_permissions.md) to configure users, RBAC permissions, HTTPS encryption, and platform monitoring.