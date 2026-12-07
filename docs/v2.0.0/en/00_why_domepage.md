# Why Choose Domepage?

> **Domepage meets a fundamental requirement of modern organizations: combining the fluidity of an enterprise collaborative platform with absolute data sovereignty.**
>
> Thanks to its **Filesystem-as-a-Database** architecture, Domepage delivers a real-time web experience directly backed by genuine standard Markdown (`.md`) files stored on your own infrastructure.

![Real-time collaborative editing with live cursors and Mermaid diagram](images/collaboration_light_theme.png)

---

## Bridging Business and Technical Teams

In most organizations, two documentation cultures collide:

- **Technical teams** demand durable plain-text files versioned in Git, readable in an IDE or terminal, automatable, and free from any proprietary lock-in.
- **Business teams (Product, Leadership, HR, Quality, Project Management)** expect a visual (WYSIWYG), intuitive, real-time collaborative web interface free of technical complexity.

**Domepage unites both worlds:** every collaborator gets a modern, rich web editor continuously synchronized with a clean tree of open Markdown files that remain usable outside the application.

---

## 5 Core Pillars for Your Organization

### 1. Sovereignty & Document Durability (*Filesystem-as-a-Database*)

Every page is saved as a standard `.md` file on your disk or server volume:

- **Zero proprietary lock-in:** Your content remains immediately readable and usable by any Markdown- or Git-compatible tool (VS Code, Obsidian, CI/CD pipelines, system backups).
- **Long-term asset:** Your knowledge base stays intact and accessible over the long term, independent of any third-party cloud platform.

### 2. Real-Time Collaboration & Built-In Git Time Machine

Work together on the same document with no latency or risk of overwriting each other:

- **Conflict-free co-authoring (CRDT):** The real-time engine automatically merges simultaneous keystrokes, displays participant presence and live cursors, and saves continuously without a manual Save button.
- **Full traceability (Time Machine):** Freeze key milestones, browse complete history even after renames, compare two versions side by side in the visual *Diff Viewer*, and restore any revision in one click.

### 3. From Documentation to Operational Management

Domepage turns your documents into a true project tracking and governance system:

- **Structured properties & Mermaid Workflows:** Qualify pages with metadata governed by visual state diagrams.
- **Auto-numbered Tickets, Kanban, Tasks & Gantt:** Create sequential tickets, consolidate data into tabular reports, manage workflows on interactive Kanban boards, aggregate dated tasks, and visualize schedules on a Gantt timeline.
- **Live Markdown tables:** Sort and filter tables directly in view without altering the underlying source file.

### 4. Sovereign Artificial Intelligence & Ecosystem Openness

Leverage your knowledge capital while keeping full control over data confidentiality:

- **AI Copilot (GraphRAG) &** `/ai` **Assistant:** Query your knowledge base with clickable source citations or generate content directly in the editor, choosing between the deterministic engine, embedded local models, or your own LLM providers (Ollama, OpenAI-compatible APIs).
- **Native MCP Server, OpenAPI, Webhooks & Add-ons:** Connect your AI agents (Claude Desktop, Cursor, Windsurf, Copilot, Antigravity), automate processes via REST API or HMAC SHA-256 Webhooks, and extend the editor with dedicated modules.

### 5. Enterprise Governance & Industrial Deployment

Built for demanding environments, On-Premise or in private cloud:

- **Security & granular RBAC:** Public or strictly private workspaces, native and custom roles, integrated HTTPS/SSL encryption, session management, and comprehensive auditing.
- **Dual distribution model:** Deploy Domepage as a **single standalone executable (Single Binary SEA)** with no external dependencies (Linux, Windows, macOS) or via a non-root **All-In-One Docker image**.

---

## Reference Comparison Table

| Key Criteria | Proprietary Cloud Wikis (Confluence, Notion) | Local Editors (Obsidian, VS Code) | Domepage |
| --- | --- | --- | --- |
| **Data sovereignty** | Third-party cloud hosting, captive internal format | Local files isolated on each workstation | `.md` **files on your infrastructure, complete control** |
| **Real-time collaboration** | Co-authoring tied to costly cloud licenses | Not designed for multi-user web co-authoring | **Instant, conflict-free web CRDT co-authoring** |
| **Accessibility for business teams** | Accessible web interface | Geared toward technical profiles | **Intuitive WYSIWYG interface for 100% of teams** |
| **Operational management** | Paid add-ons or separate tools | Reliant on multiple third-party plugins | **Native Workflows, Tickets, Kanban, Tasks, Gantt & Graph** |
| **AI & Integrations** | Proprietary cloud AI, external data | Heterogeneous extensions | **Local/hybrid GraphRAG Copilot, MCP Server, OpenAPI & Webhooks** |
| **Traceability & History** | Opaque basic history | Manual Git command line | **Visual Git Time Machine and 1-click Diff Viewer** |
| **Installation & Infrastructure** | Heavy self-hosted stack (databases, cache, multiple services) or forced SaaS | Per-workstation setup, custom sync required | **Ultra-simple deployment: 1 standalone binary or 1 Docker container, zero external database** |

---

> [!TIP]
> **Get started with the platform:**\
> Continue to [Chapter 1 — Getting Started, Navigation & Tabs](01_getting_started.md) to explore the interface, manage your documents, and master navigation shortcuts.