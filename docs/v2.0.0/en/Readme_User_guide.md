# Reference Manual — Domepage

Welcome to the official documentation for **Domepage** (v2.0.0), the collaborative platform for document authoring, structuring, and governance built on a *Filesystem-as-a-Database* architecture.

This reference manual guides all of your teams — writers, project managers, analysts, administrators, and integrators — from day-to-day onboarding to advanced deployment and integration with your enterprise tools and AI agents.

---

## General Table of Contents

| No. | Guide | Functional Scope Covered | Key Profile |
| :---: | :--- | :--- | :---: |
| **00** | [**Why Choose Domepage?**](00_why_domepage.md) | Product vision, the 5 enterprise pillars, uniting business and technical teams, and the reference comparison table. | Everyone |
| **01** | [**Getting Started, Navigation & Tabs**](01_getting_started.md) | 4-zone interface, multi-tab navigation, file tree, labels, FTS5 full-text search, universal `Ctrl+K` command palette, favorites, personal account, PATs, and preferences. | Everyone |
| **02** | [**Editing, Rich Blocks & Productivity**](02_editing_and_formatting.md) | Hybrid WYSIWYG / Raw editing, Slash menu (`/`), block reordering, GFM Callouts, sortable & filterable tables, date pills (`//`), native calendar and weekly schedule, Mermaid diagrams, KaTeX formulas, images, and templates. | Writer |
| **03** | [**Metadata, Workflows, Tickets, Kanban & Tasks**](03_metadata_and_reports.md) | Page Properties blocks, Mermaid lifecycles, auto-numbered ticket types & template variables, consolidated reports, interactive Kanban boards, collaborative task tracking, dynamic calendar, and Gantt view. | Project Manager |
| **04** | [**Link Network, Backlinks & Knowledge Graph**](04_links_and_knowledge_graph.md) | Universal relative links, broken link detection and ghost notes, bidirectional backlinks, local graph (Mind Map), and interactive global graph. | Analyst / Everyone |
| **05** | [**Real-Time Collaboration, Discussions & Git Time Machine**](05_collaboration_and_history.md) | Conflict-free simultaneous co-authoring (CRDT), `@user` mentions, document subscriptions, notifications, inline comments, append-only discussion thread, and Git Time Machine with visual Diff Viewer. | Team |
| **06** | [**Administration, Workspaces, Security & Monitoring**](06_administration_and_permissions.md) | `/admin` console, users and custom roles (RBAC), public and private workspaces, security and session policies, SSL/HTTPS encryption, system monitoring, logs, ZIP exports/imports, licensing, and deployment. | Administrator |
| **07** | [**Artificial Intelligence, MCP Server, API & Extensions**](07_ai_integrations_and_extensibility.md) | AI Copilot (GraphRAG) and `/ai` inline assistant, multi-provider LLM connectors, MCP server for AI agents, OpenAPI/Swagger REST API, HMAC SHA-256 outbound Webhooks, and Add-ons management. | Administrator / Integrator |

---

## Recommended Reading Paths

```mermaid
flowchart TD
    Start(["Welcome to Domepage"]) --> Pitch["00. Discover the vision (2 min)"]
    Pitch --> Role{"Your primary goal:"}

    Role -->|"Write and collaborate"| Basics["01. Getting started & Tabs"]
    Basics --> Editor["02. Rich blocks & Slash menu (/)"]
    Editor --> Collab["05. Collaboration & Time Machine"]

    Role -->|"Organize and manage"| Links["04. Links & Knowledge Graph"]
    Links --> Dashboards["03. Properties, Workflows, Kanban & Tasks"]
    Dashboards --> Collab

    Role -->|"Administer the platform"| Admin["06. Administration, RBAC, SSL & Monitoring"]
    Admin --> Dashboards

    Role -->|"Connect AI and tools"| Integrations["07. AI, MCP Server, API, Webhooks & Add-ons"]
    Integrations --> Admin
```

---

## Reading Conventions

- **Keyboard shortcuts:** When two shortcuts are shown (e.g. `Ctrl+K` / `Cmd+K`), the first applies to Windows and Linux, and the second to macOS.
- **Semantic callouts:** This manual uses `Note`, `Tip`, `Important`, and `Warning` blocks to highlight best practices and critical points of attention.
- **Open formats:** The Markdown syntax examples shown in this guide match the exact text stored on disk by Domepage.
