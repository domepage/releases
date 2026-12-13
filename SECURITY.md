# Security Policy

## Supported Versions

Security updates are delivered in the latest minor release track available on [GitHub Releases](https://github.com/domepage/releases/releases/latest) and `ghcr.io/domepage/domepage:latest`.

| Version | Supported |
| :--- | :---: |
| `2.3.x` (Latest) | Supported |
| `< 2.3.0` | End of life |

## Security Architecture Highlights

- **100% Self-Hosted & Air-Gap Ready:** All `.md` files, SQLite FTS5 indexes, and Ed25519 license verifications execute locally on your infrastructure with **zero outbound telemetry**.
- **Non-Root Container & Sandboxed Static Assets:** The official Docker image runs under an unprivileged UID/GID (`10001:10001`) with strict Content-Security-Policy (`CSP`), `X-Content-Type-Options: nosniff`, magic-byte upload validation, and canonical path-traversal confinement.
- **Granular RBAC & Scoped Tokens:** Workspace permissions are enforced across REST endpoints, WebSocket CRDT rooms, GraphRAG prompts, and revocable Personal Access Tokens (`dmp_pat_*`).

## Reporting a Vulnerability

Please **do not** disclose suspected security vulnerabilities in public GitHub issues.

- If GitHub **Private Vulnerability Reporting** is enabled on this repository, use the **Security → Report a vulnerability** button directly on GitHub (`https://github.com/domepage/releases/security/advisories/new`).
- Otherwise, open a minimal issue titled `[Security Contact Request]` without exploit details so a maintainer can establish a private channel immediately.

We aim to acknowledge vulnerability reports within **48 hours** and ship a verified patch release promptly.
