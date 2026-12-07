# Chapter 6 — Administration, Workspaces, Security & Monitoring

**Domepage** provides administrators with a centralized console (`/admin`) dedicated to user governance, workspace isolation, network and application security, and real-time infrastructure monitoring.

---

## 1. The Administration Console (`/admin`)

Accessible to accounts holding the global **Administrator** role via the user menu or the Command Palette (`Ctrl+K` &gt; *Administration Console*), the console is organized into **8 tabs**:

- **Overview:** Real-time system monitoring dashboard (document volumes, governance metrics, SQLite database, and service health).
- **Users:** Account creation, global role management (`Admin`, `User`), password resets, and user deletion. The last login date is displayed to audit inactive accounts. A built-in safeguard prevents deleting or demoting the last active administrator.
- **Workspaces:** Creation, visibility (public/private), member assignments, and access to templates and workflows.
- **Roles & Permissions:** Platform-wide policies, per-workspace RBAC matrix, and custom role creation.
- **System Settings:** Unified sidebar grouping **Security & Sessions**, **SSL / HTTPS Certificates**, **Logging & Logs**, **AI Assistance & Copilot**, and **Outbound Webhooks** (the last two sections are detailed in [Chapter 7](07_ai_integrations_and_extensibility.md)).
- **License Management:** Tracking of active license, quotas, and compliance status.
- **Extensions & Modules:** Import, re-scan, and activation of external add-ons.
- **Ticket Types:** Configuration of numbered sequences, target folders, templates, and associated workflows.

![Administration Console Overview and System Monitoring](images/06_admin_overview.png)

---

## 2. Workspaces & Data Isolation

Workspaces segment your documentation base by division, department, client, or sensitive project:

- **Public Workspace:** Accessible to authenticated collaborators according to the configured default role (read-only or collaborative). Ideal for cross-functional knowledge bases, internal guides, and shared procedures.
- **Private Workspace:** Strictly isolated. Only explicitly assigned members can see its existence or access its content. Data Loss Prevention (*DLP*) isolation applies uniformly across the file tree, full-text search, reports, Kanban boards, Knowledge Graph, AI Copilot, and MCP server.
- **Root protection:** The documentation root is protected against unstructured writes to ensure clean workspace-based organization.

---

## 3. Granular Access Control (RBAC) & Custom Roles

Within each workspace, permissions are controlled by local roles:

| Local Role | Key Permissions | Typical Profile |
| --- | --- | --- |
| **OWNER** | Full workspace administration: member and role management, renaming, ZIP export/import, and workspace deletion. | Team Lead, Project Manager |
| **EDITOR** | Creation, real-time editing, moving and renaming of documents, tag management, comments, and workflow transitions. | Contributor, Writer |
| **VIEWER** | Strict read-only access: the visual editor is locked and all network/WebSocket write attempts are rejected by the server. | Auditor, Observer, External Client |

### Custom roles

From the **Roles & Permissions** tab, administrators can create **custom roles** finely combining the exact permissions required by your internal security policy (including granular controls such as `doc.raw_edit`).

![Workspace Roles & Permissions (RBAC Matrix)](images/06_admin_rbac_matrix.png)

---

## 4. Security Policy & SSL / HTTPS Encryption

### Application hardening (System Settings &gt; Security & Sessions)

- **Idle session expiration (*Idle Timeout*):** Automatic sign-out after a configurable period of inactivity (15 min to 4 h, or disabled), preceded by a warning dialog allowing the user to extend their session.
- **Token lifetime (JWT):** Configurable from 4 hours to 30 days depending on your security requirements.
- **Brute-force protection (*Rate Limiting*):** Limits failed authentication attempts over a configurable sliding window (5 to 60 minutes).
- **CORS allowlist:** Restricts which web origins are allowed to query the API.
- **Notification retention:** Controls how long notification history is kept.

### SSL / HTTPS Encryption & Certificates

Domepage manages HTTPS encryption directly from the administration interface:

- **Enable / Disable HTTPS** with a restart-required notification.
- **One-click self-signed certificate generation** for intranet or testing deployments.
- **Custom PEM certificate import:** Upload your own certificate + private key pair (enterprise PKI or public Certificate Authority).

---

## 5. Monitoring, Observability & Logs

### Monitoring Dashboard

Track the health of your instance in real time:

- **Document volumes:** Total Markdown documents, files modified in the last 24 hours, disk usage, and image count.
- **Governance:** Counts of administrators, users, workspaces, and active subscriptions.
- **SQLite Database & Indexes:** Active WAL mode, indexed links, and indexed properties counts.
- **Service health:** Node.js engine, Yjs CRDT engine (RAM), and disk watcher (Chokidar).

### Log Management & Support

- Independently adjust console and log-file verbosity levels.
- Enable or disable file logging and configure automatic rotation size (e.g. 2 MB, 5 MB, etc.).
- Sensitive secrets and tokens are automatically redacted in server logs.

---

## 6. Backup, Export & Secure Import

- **Single-page export (**`.md`**):** Download any page as pure Markdown.
- **Workspace export (**`.zip`**):** Export an entire workspace including folder hierarchy, metadata, and `.images/`.
- **Archive import (**`.zip`**):** Reserved for administrators and workspace `OWNER`s. The server inspects every entry on the fly, blocks path traversal attempts (*anti-Zip-Slip protection*), filters allowed extensions, and automatically organizes media files.
- **Infrastructure backups:** Thanks to the *Filesystem-as-a-Database* architecture, your `.md` documents and `server_data/` directory can be backed up using your standard operations tools (`rsync`, SAN/ZFS snapshots, encrypted backups).

---

## 7. Licensing & Deployment Modes

### Ethical licensing model

Domepage offers a **Free Edition (T0)** as well as **Enterprise** editions scaled to your organization:

- **Grace period:** If a quota is exceeded or a license expires, an alert banner gives you time to adjust your license without interrupting operations.
- **Ethical soft-lock:** Even after the grace period ends, your data is never held hostage: reading, searching, and full exports remain 100% available.

### Dual distribution model

| Mode | Target | Key Benefits |
| --- | --- | --- |
| **Single Binary SEA** | On-Premise, dedicated servers, standalone workstations (Linux, Windows, macOS) | Single self-contained executable; no Node.js or Docker installation required |
| **All-In-One Docker Image** | Private cloud, Kubernetes, Docker Compose | Single non-root container serving frontend and backend on one port, with host-mounted volumes |

---

> [!NOTE]
> **Next step:**\
> Continue to [Chapter 7 — Artificial Intelligence, MCP Server, API & Extensions](07_ai_integrations_and_extensibility.md) to enable the AI Copilot, connect external agents via MCP, and extend the platform.