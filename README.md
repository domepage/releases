<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/Domepage_dark_theme.jpg">
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/Domepage_light_theme.jpg">
    <img alt="Domepage — Sovereign Collaborative Markdown Workspace" src="assets/branding/Domepage_light_theme.jpg" width="560">
  </picture>
</p>

<h3 align="center">The Sovereign Collaborative Workspace Built on Plain Markdown Files</h3>

<p align="center">
  Real-time collaborative editing, Kanban workflows, Knowledge Graph, Git version history, and Native MCP Server.<br>
  <strong>100% self-hosted in a single binary or Docker container. Zero external database. Zero vendor lock-in.</strong>
</p>

<p align="center">
  <a href="https://github.com/domepage/releases/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/domepage/releases?color=2563eb&label=release"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Docker%20%7C%20Linux%20%7C%20Windows%20%7C%20macOS-0284c7">
  <img alt="Storage" src="https://img.shields.io/badge/SSOT-Plain%20Markdown%20(.md)-111827">
  <img alt="Dependencies" src="https://img.shields.io/badge/external%20DB-None%20(Zero--Config)-0d9488">
  <img alt="MCP Server" src="https://img.shields.io/badge/AI-MCP%20%26%20GraphRAG%20Ready-7c3aed">
  <img alt="Solo Edition" src="https://img.shields.io/badge/solo%20edition-Free%20Forever-059669">
</p>

<p align="center">
  <a href="#quick-start-30-seconds">Quick Start</a> ·
  <a href="#why-domepage">Why Domepage?</a> ·
  <a href="#how-it-compares">Comparison</a> ·
  <a href="#downloads-latest-release">Downloads</a> ·
  <a href="#editions--licensing">Free Solo &amp; Licensing</a> ·
  <a href="#documentation--user-guide">User Guide</a> ·
  <a href="#ai--mcp-integration">MCP &amp; AI</a>
</p>

---

<p align="center">
  <img alt="Domepage 36-Second Product Tour — Real-Time CRDT Collaboration, Command Palette, Dynamic Kanban & Git Time Machine" src="assets/demo/domepage_demo.gif" width="100%">
</p>

<details>
<summary><strong>View High-Resolution Feature Screenshots (Light &amp; Dark Themes)</strong></summary>
<br>

| Real-Time CRDT Co-Authoring & Diagrams (Light) | Mermaid-Governed Kanban from Flat `.md` Files (Dark) |
| :---: | :---: |
| ![Collaborative Editing](docs/v2.0.0/en/images/collaboration_light_theme.png) | ![Dynamic Kanban Board](docs/v2.0.0/en/images/kanban_dark_theme.png) |
| *Live multi-user cursors, callouts, embedded Mermaid diagrams & outline* | *Interactive Kanban boards aggregated directly from local `.md` files* |

| Interactive Knowledge Graph (D3 Force-Directed) | Built-In Git Time Machine (Line-by-Line Diff) |
| :---: | :---: |
| ![Knowledge Graph](docs/v2.0.0/en/images/04_knowledge_graph.png) | ![Git Time Machine Diff](docs/v2.0.0/en/images/05_time_machine_diff.png) |
| *Local & global relational graph with bidirectional backlinks* | *Visual `+`/`-` version comparison and 1-click rollback* |

</details>

---

## Quick Start (30 Seconds)

### Docker (Recommended for Servers)

Launch Domepage in a single command. No `.env` file, external Postgres, or Redis container needed:

```bash
docker run -d --name domepage -p 4000:4000 \
  -v ./docs:/docs \
  -v ./domepage_data:/data \
  ghcr.io/domepage/domepage:latest
```

Or deploy with **Docker Compose**:

```bash
curl -fsSLO https://github.com/domepage/releases/releases/latest/download/docker-compose.yml
docker compose up -d
```

Open **`http://localhost:4000`** to create your initial administrator account (`/setup`). Your Markdown files live directly as plain `.md` files inside `./docs` on your host disk.

<details>
<summary><strong>Standalone Single-Binary Quick Start (Linux, Windows, macOS)</strong></summary>
<br>

#### Linux (x64)
```bash
curl -fLO https://github.com/domepage/releases/releases/latest/download/domepage-linux
chmod +x domepage-linux
./domepage-linux
```

#### Windows (x64)
1. Download [`domepage-win.exe`](https://github.com/domepage/releases/releases/latest/download/domepage-win.exe) into a dedicated folder.
2. Double-click `domepage-win.exe` (or run `.\domepage-win.exe` in PowerShell).
3. Open `http://localhost:4000` to complete the initial setup.
   *(If Windows SmartScreen warns about a new standalone binary on first launch, click **More info** → **Run anyway**).*

#### macOS (x64)
```bash
curl -fLO https://github.com/domepage/releases/releases/latest/download/domepage-macos
chmod +x domepage-macos
xattr -d com.apple.quarantine domepage-macos
./domepage-macos
```

#### Custom Port or Storage Paths (`--init`)
To customize the listening port (default `4000`), SSL/TLS settings, or storage folders before first launch:
```bash
./domepage-linux --init   # Generates a clean config.json template and exits
```
Edit `config.json`, then start Domepage normally.

</details>

---

## Why Domepage?

Most organizations are forced to choose between **cloud-hosted team wikis** that trap knowledge inside proprietary databases and **desktop Markdown editors** that non-technical teams struggle to adopt collaboratively. **Domepage bridges both worlds:**

- **Filesystem-as-a-Database (Zero Lock-In):** Every page and ticket is a standard `.md` file on your disk. Edit from the web UI, your favorite IDE, Git workflows, or automation scripts; bidirectional file watching keeps everything synchronized in real time.
- **Conflict-Free Real-Time Collaboration (CRDT):** Co-author documents simultaneously with live presence cursors, inline and sidebar comment threads, `@mentions`, read/edit lazy mode, and instant auto-save.
- **Agile Workflows, Kanban, Reports & Gantt:** Define state machines visually with standard **Mermaid `stateDiagram-v2`** diagrams. Automatically aggregate `.md` tickets into interactive **Kanban boards**, **Property Reports**, **Calendar/Gantt timelines**, and distributed **`@user` task lists**.
- **Built-In Git Time Machine:** Every workflow transition and milestone creates an immutable Git audit commit. Compare revisions line-by-line in the visual **Diff Viewer** and restore any version in one click.
- **Instant Command Palette (`Ctrl+K` / `Cmd+K`) & Knowledge Graph:** Sub-millisecond SQLite FTS5 full-text search, keyboard-first actions, automatic backlinks, broken-link detection, and interactive D3 force-directed graph visualization.
- **Sovereign AI Copilot & Native MCP Server:** Built-in **Model Context Protocol (MCP)** server so Claude Desktop, Cursor, Windsurf, GitHub Copilot, or Antigravity can search, read, author, and transition documents within strict RBAC boundaries, alongside local or BYO-LLM GraphRAG, 160+ OpenAPI REST endpoints (`/api/docs`), and HMAC-signed Webhooks.
- **Enterprise Governance & Offline Privacy:** Public and private workspaces, granular custom RBAC roles, Personal Access Tokens (`dmp_pat_*`), built-in HTTPS/TLS, and **zero outbound telemetry**.

---

## How It Compares

| Capability | Cloud-Hosted Team Wikis | Desktop Markdown Editors | **Domepage** |
| :--- | :--- | :--- | :--- |
| **Source of Truth** | Proprietary database / cloud lock-in | Local `.md` files per workstation | **Plain `.md` files on your server or disk** |
| **Real-Time Co-Authoring** | Yes (cloud-hosted) | Single-user or external sync add-ons | **Native multi-user WebSocket CRDT** |
| **Business Team UX** | Friendly WYSIWYG web UI | Technical curve for non-developers | **Clean WYSIWYG + Slash `/` blocks + 4 languages (EN/FR/DE/ES)** |
| **Workflows, Kanban & Gantt** | Separate issue tracker or proprietary DB | Third-party community plugins | **Native Mermaid state machines, Kanban, Gantt & Git audit** |
| **Version History** | Opaque internal snapshots | Manual Git CLI | **Visual Git Time Machine with `+`/`-` Diff Viewer** |
| **AI Agents & Automation** | Cloud vendor AI | Local files / external plugins | **Native MCP Server + RBAC-scoped GraphRAG + OpenAPI** |
| **Self-Hosted Footprint** | Heavy multi-service stack or SaaS-only | Desktop install per user | **1 binary or 1 non-root Docker container (0 external DB)** |

---

## Downloads (Latest Release)

| Platform | Architecture | Artifact | Checksum |
| :--- | :--- | :--- | :--- |
| **Docker (GHCR)** | `linux/amd64` | [`ghcr.io/domepage/domepage:latest`](https://github.com/orgs/domepage/packages/container/package/domepage) · [`docker-compose.yml`](https://github.com/domepage/releases/releases/latest/download/docker-compose.yml) | [`.sha256`](https://github.com/domepage/releases/releases/latest/download/docker-compose.yml.sha256) |
| **Linux (Standalone SEA)** | `x64` | [`domepage-linux`](https://github.com/domepage/releases/releases/latest/download/domepage-linux) | [`.sha256`](https://github.com/domepage/releases/releases/latest/download/domepage-linux.sha256) |
| **Windows (Standalone SEA)** | `x64` | [`domepage-win.exe`](https://github.com/domepage/releases/releases/latest/download/domepage-win.exe) | [`.sha256`](https://github.com/domepage/releases/releases/latest/download/domepage-win.exe.sha256) |
| **macOS (Standalone SEA)** | `Intel (x64)` | [`domepage-macos`](https://github.com/domepage/releases/releases/latest/download/domepage-macos) | [`.sha256`](https://github.com/domepage/releases/releases/latest/download/domepage-macos.sha256) |

- **Verify binary integrity (Linux / macOS):** `sha256sum -c domepage-linux.sha256`
- **Changelogs & all releases:** [Releases page](https://github.com/domepage/releases/releases)

---

## Editions & Licensing

Domepage is distributed as proprietary, self-hosted software with **zero telemetry or phone-home**:

- **Solo Edition (Free Forever, 1 Active User):** Full access to Domepage features with no page limit, no storage limit, no workspace limit, and no registration required. Ideal for personal knowledge bases, solo founders, consultants, and local AI-assisted documentation.
- **Small Teams & Families (Generous Free Tier, up to 3–4 Users):** Multi-user workspaces stay free within the built-in free tier (for example, up to **4 users + 1,000 pages** or **3 users + 5,000 pages** at zero cost).
- **Growing Teams & Enterprise:** Includes an automatic 14-day evaluation grace period if you grow beyond the free tier, followed by **offline signed license keys (100% air-gap compatible, zero phone-home)**. Even if a paid license ever expires, your workspace gracefully switches to read-only mode and every `.md` file remains untouched in plain text on your disk.

---

## Documentation & User Guide

Explore the complete [Domepage User Guide](./docs/v2.0.0/en/Readme_User_guide.md):

1. [Why Choose Domepage? Architecture & Core Pillars](./docs/v2.0.0/en/00_why_domepage.md)
2. [Getting Started, Navigation, Command Palette & Tabs](./docs/v2.0.0/en/01_getting_started.md)
3. [Rich Editing, Slash Menu (`/`), Tables, Mermaid & KaTeX](./docs/v2.0.0/en/02_editing_and_formatting.md)
4. [Structured Properties, Mermaid Workflows, Kanban & Calendar/Gantt](./docs/v2.0.0/en/03_metadata_and_reports.md)
5. [Bidirectional Backlinks & Interactive Knowledge Graph](./docs/v2.0.0/en/04_links_and_knowledge_graph.md)
6. [Real-Time CRDT Collaboration, Comments & Git Time Machine](./docs/v2.0.0/en/05_collaboration_and_history.md)
7. [Administration, Private Workspaces, Custom RBAC & Licensing](./docs/v2.0.0/en/06_administration_and_permissions.md)
8. [AI Copilot, Native MCP Server, REST OpenAPI, Webhooks & Add-ons](./docs/v2.0.0/en/07_ai_integrations_and_extensibility.md)

---

## AI & MCP Integration

Domepage natively exposes a **Model Context Protocol (MCP)** endpoint authenticated via revocable Personal Access Tokens (`dmp_pat_*`), allowing AI assistants (**Claude Desktop**, **Cursor**, **Windsurf**, **VS Code Copilot**, **Antigravity**) to search, read, write, comment, create sequential tickets, and execute validated Mermaid workflow transitions while strictly enforcing each user's RBAC permissions.

See [Chapter 7 — AI Integrations & Extensibility](./docs/v2.0.0/en/07_ai_integrations_and_extensibility.md) for ready-to-paste client configurations.

---

## Support, Feedback & Security

- **Bug Reports & Feature Requests:** Open an issue in the [Issues tab](https://github.com/domepage/releases/issues/new/choose).
- **Security Advisories:** Please review [SECURITY.md](./SECURITY.md) for responsible disclosure instructions.
