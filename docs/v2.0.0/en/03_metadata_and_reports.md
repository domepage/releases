# Chapter 3 — Metadata, Workflows, Tickets, Kanban & Tasks

With **Domepage**, your documents are not just static pages: they are structured objects qualified by metadata, governed by visual lifecycles, and consolidated into management views (reports, Kanban boards, collaborative tasks, and Gantt timelines).

---

## 1. Metadata Cards (`Page Properties`)

The **Page Properties** block turns any document into a structured record composed of key/value pairs:

- **Insertion:** Type `/properties` or select *Page Properties* from the *Insert* menu.
- **Customization:** Assign a business identifier to the block (e.g. `project`, `incident`, `hiring`) and freely add your attributes (*Owner*, *Priority*, *Due Date*, *Version*, *Parent Link*).
- **Workflow attachment:** You can add a **workflow** directly inside the *Page Properties* block to drive the document's progress through controlled state transitions (detailed in the next section).
- **Links in properties:** Values can contain relative Markdown links to other documents, automatically reflected in backlinks and the knowledge graph.
- **Real-time indexing:** Domepage saves properties in a standardized Markdown block and indexes them instantly in SQLite to power reports and Kanban boards with zero latency.

---

## 2. Visual Workflows (Mermaid State Machines)

Rather than typing free-text statuses (prone to casing errors or inconsistent values), bind your records to **Mermaid workflows** (`stateDiagram-v2`) stored in `.workflows/`:

```mermaid
stateDiagram-v2
    [*] --> TO_DO
    TO_DO --> IN_PROGRESS
    IN_PROGRESS --> IN_REVIEW
    IN_REVIEW --> DONE
    IN_REVIEW --> IN_PROGRESS
    DONE --> [*]
```

### Linking and driving a workflow

1. Create or edit your state diagrams from the workflow manager (`Ctrl+K` &gt; *Manage Status Workflows*).
2. In your `Page Properties` block, attach the desired workflow.
3. The status field becomes an **interactive control** offering only transitions permitted from the current state.

On every state transition:

- The Mermaid graph is validated server-side.
- The Markdown file and indexes are updated atomically.
- An **audit Git commit** is recorded automatically and document watchers are notified.

---

## 3. Ticket Types & Automatic Numbering

For teams managing requests, incidents, decisions, or numbered records, Domepage includes a **configurable ticket generator**:

- **Generic configuration:** In the administration console, freely define your ticket types (business prefix, target folder, associated Markdown template, workflow, and status property).
- **Atomic collision-free numbering:** Every new ticket receives a unique sequential number guaranteed by SQLite, automatically skipping any number already present on disk.
- **Quick creation:** Create a ticket in an instant from the TopBar or directly via the Command Palette (`Ctrl+K` &gt; *Create a ticket...*).

### Dynamic variables in ticket templates

Inside the Markdown template associated with a ticket type, you can insert the following variables; they are automatically replaced upon creation:

| Variable | Value injected on creation |
| --- | --- |
| `{{ID}}` | Automatically generated sequential identifier (e.g. `INC-042`) |
| `{{TITLE}}` | Title entered when creating the ticket |
| `{{DATE}}` | Creation date in `YYYY-MM-DD` format |
| `{{STATUS}}` | Initial state defined by the associated Mermaid workflow |
| `{{UUID}}` | Universally unique identifier (UUID) of the document (e.g. for `id: {{UUID}}` in frontmatter) |

---

## 4. Consolidated Reports (`Properties Report`)

The **Properties Report** block aggregates metadata across your pages into a dynamic dashboard:

1. Insert the block via `/report` or the *Insert* menu.
2. Configure your criteria:
   - **Scope:** Entire workspace or a target subfolder.
   - **Filtering:** By label (`#tag`) and/or block identifier (`propId`).
   - **Columns & Sorting:** Explicitly pick the columns to display and the initial sort order, or let Domepage automatically discover available properties.
3. **RBAC isolation:** Each user only sees rows corresponding to documents they are authorized to access.

---

## 5. Interactive Kanban Boards (`Kanban Report`)

Visually manage your workflows directly from your Markdown files:

- **Dynamic columns:** Insert a block via `/kanban` and select the reference workflow; each state in the diagram generates a column.
- **Card customization:** Filter by folder or label and choose which metadata fields appear on each card (owner, priority, due date).
- **Terminal state retention:** Prevent clutter in the final column with a configurable retention window (*0 days*, *7 days*, *14 days*, *30 days*, or *unlimited*).
- **Live updates:** The Kanban board refreshes automatically whenever an underlying record changes state.

![Interactive Kanban Board in Dark Theme](images/kanban_dark_theme.png)

---

## 6. Collaborative Tasks & Tasks Report (`Tasks Report`)

Beyond full records, Domepage extracts and aggregates **Markdown task lists** (`- [ ]`) written inside your meeting notes and project pages:

- **Native enrichment:** Assign an owner with an `@user` mention and set a due date using date pills (`//` → `📅 YYYY-MM-DD`). Any task with a date is automatically added to the **Calendar**.
- **Tasks Report (**`/tasks`**):** Insert an interactive view (**List** or **Kanban** layout) consolidating tasks from the current document or an entire workspace.
- **Direct tracking:** Filter by status (*All*, *To Do*, *Completed*), owner, or keyword, check/uncheck tasks, update due dates, or jump to the source page in one click.

---

## 7. Dynamic Calendar & Gantt Timeline

To schedule milestones and dependencies over time, any **Calendar** block (`/calendar`) can be fed live by a **Page Properties table** as well as **dated tasks** (added automatically), and offers a **Month / Gantt** view switcher that projects your events, dated tasks, and records onto an interactive timeline:

- **Time scales:** Switch between **Day**, **Week**, and **Month** views, with a quick jump to **Today**.
- **Progress tracking:** View sub-task completion (`completed / total` and percentage) as well as the assignee (`@user`) directly on each bar and its tooltip.
- **Dependencies & navigation:** Dependency links between items are rendered as arrows on the timeline, and clicking any bar opens the source document directly.

![Dynamic Calendar and Gantt Timeline](images/03_calendar_gantt.png)

---

## Reference Source Markdown Syntax

### Page Properties block (`properties:project`)

Contents of a `properties:project` code block:

```yaml
Title: Client Portal Redesign
Workflow: project-cycle
Status: IN_PROGRESS
Owner: @alex
Priority: High
DueDate: 2026-12-15
```

### Kanban Board block (`kanban_report`)

Contents of a `kanban_report` code block:

```yaml
workflow: project-cycle
folder: projects/2026
fields: [Owner, Priority, DueDate]
retention: 7d
```

---

> [!NOTE]
> **Next step:**\
> Continue to [Chapter 4 — Link Network, Backlinks & Knowledge Graph](04_links_and_knowledge_graph.md) to interconnect your documents and explore their interactive map.