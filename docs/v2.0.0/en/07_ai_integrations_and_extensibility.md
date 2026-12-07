# Chapter 7 — Artificial Intelligence, MCP Server, API & Extensions

**Domepage** is designed as an open, extensible platform. This chapter covers the **sovereign AI Copilot (GraphRAG)**, the `/ai` inline assistant, the **MCP Server** for external AI agents, the **OpenAPI REST API**, **Outbound Webhooks**, and the **Add-ons** system.

---

## 1. AI Copilot (GraphRAG) & Inline Editing Assistant (`/ai`)

Domepage integrates an artificial intelligence layer built to respect document confidentiality and your access rules (RBAC).

### The Knowledge Base AI Copilot

Accessible from the TopBar, the Copilot lets you ask natural-language questions across your entire documentation:

- **Sourced answers (GraphRAG / FTS5):** The engine combines FTS5 full-text search with the document link graph to deliver accurate answers backed by **clickable citations** to source documents.
- **Engine and model selection:**
  - **Deterministic FTS5 / GraphRAG engine:** Works without any external generative model.
  - **Embedded local models:** *Nano*, *Standard*, and *Advanced* profiles for 100% local execution.
  - **Configurable external LLM providers:** Connect your local **Ollama** server, an enterprise GPU gateway, or an OpenAI-compatible API (Mistral, OpenAI, etc.) from the administration console, with **use-case routing** (semantic search, synthesis, diagrams, inline assistant).
- **RBAC isolation:** The Copilot never indexes or cites a document from a private workspace that the signed-in user is not authorized to access.

![AI Copilot (GraphRAG) Cited Response](images/07_AI_copilot.png)

### The Inline Editing Assistant (`/ai`)

Directly inside the editor, type `/ai` to invoke AI within your writing context: draft an initial outline, summarize a section, rephrase a paragraph, or structure a list of key takeaways.

---

## 2. MCP Server (Model Context Protocol)

Domepage embeds a **native MCP server** allowing your AI agents (**Claude Desktop**, **Cursor**, **Windsurf**, **GitHub Copilot**, **Antigravity**) to interact directly and securely with your knowledge base: read and search documents, create numbered tickets, query Kanban reports, or trigger validated workflow transitions.

### Supported transports

| Transport | Recommended Use | Endpoint |
| --- | --- | --- |
| **Streamable HTTP (Recommended)** | Direct network connection with no local process or bridge | `POST /api/mcp` / `GET /api/mcp` |
| **SSE / HTTP** | MCP clients supporting Server-Sent Events | `GET /api/mcp/sse` / `POST /api/mcp/messages` |

The JSON catalog of exposed tools is available at `GET /api/mcp/tools`.

### MCP security

- **Mandatory PAT authentication (**`dmp_pat_*`**):** Passed via the `Authorization: Bearer <PAT>` header.
- **Strict RBAC inheritance:** The agent operates with the exact permissions of the user who owns the token.
- **Filesystem confinement & Git audit:** Every write remains confined to the documentation directory and produces a traceable audit Git commit.

---

## 3. REST API, OpenAPI / Swagger Documentation & PAT

Domepage exposes a **comprehensive REST API** covering documents, workspaces, search, metadata, workflows, tickets, tasks, comments, history, and exports:

- **Dynamic OpenAPI / Swagger specification:** Browse the interactive **Swagger UI** at `/api/docs`, or download the raw specification in JSON (`/api/openapi.json`) or YAML (`/api/openapi.yaml`).
- **Personal Access Token (PAT) authentication:** Generate personal `dmp_pat_*` tokens from *My Account* (see [Chapter 1](01_getting_started.md)) and send them in the HTTP header:

```http
Authorization: Bearer dmp_pat_your_personal_token
```

PATs are independent of your password, track their last-used timestamp, and can be revoked individually at any time.

---

## 4. Outbound Webhooks

Synchronize Domepage in real time with your application ecosystem (**Slack**, **Microsoft Teams**, **Jira**, **CI/CD** pipelines, audit systems) from **System Settings &gt; Outbound Webhooks** in the administration console:

- **Targeted events:** Subscribe each webhook to all events (`*`) or only to specific business events.
- **HMAC SHA-256 cryptographic signature:** Every outbound request includes the `X-Domepage-Signature: sha256=<signature>` header computed with your shared secret so the receiver can verify call authenticity.
- **Live testing & delivery history:** Verify connectivity in one click (HTTP status code and latency in ms) and review detailed delivery logs.
- **Automatic resilience:** A persistently failing webhook (10 consecutive failures) is automatically suspended to protect platform performance.
- **Anti-SSRF protection (On-Premise):** Sensitive internal addresses are blocked by default; a dedicated allowlist lets you explicitly authorize trusted intranet hosts.

![Outbound Webhooks Configuration](images/07_webhooks.png)

---

## 5. Extensions & Add-ons (`./addons/`)

Extend Domepage's capabilities through its external module architecture:

- **Simple installation:** Upload a `.zip` archive directly from the **Extensions & Modules** tab of the administration console, or place a folder containing a valid `manifest.json` in `./addons/` and click **Re-scan**.
- **Governance & security:** Each extension displays its author, description, and entry-point validity, and requires explicit consent before activation.
- **Hot activation:** Enable or disable an extension at any time; its blocks appear immediately in the dedicated section of the Slash menu (`/`) and the *Insert* menu.

---

> [!TIP]
> **Back to table of contents:**\
> Return to the [Reference Manual Table of Contents](Readme_User_guide.md) to jump quickly to any chapter.