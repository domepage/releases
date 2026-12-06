<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/branding/Domepage_dark_theme.jpg">
    <source media="(prefers-color-scheme: light)" srcset="assets/branding/Domepage_light_theme.jpg">
    <img alt="Domepage Logo" src="assets/branding/Domepage_light_theme.jpg" width="600">
  </picture>
</p>

# Domepage — Official Releases
[![Release](https://img.shields.io/github/v/release/domepage/releases)](https://github.com/domepage/releases/releases/latest)
![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows-blue)
![Deployment](https://img.shields.io/badge/deployment-Self--Hosted%20%7C%20Local--First-059669)
![Dependencies](https://img.shields.io/badge/dependencies-Zero%20Runtime-0d9488)
![Storage](https://img.shields.io/badge/storage-Plain%20Markdown%20(.md)-111827)
![MCP](https://img.shields.io/badge/MCP-Ready-7c3aed)


**Domepage** is a sovereign, self-hosted Markdown workspace with real-time collaboration. Your files stay on your disk as plain `.md` files — zero vendor lock-in.

This repository hosts the official standalone binaries (Single Executable Applications) and installation instructions.

| Real-Time Collaborative Editing (Light) | Dynamic Kanban from Flat `.md` Files (Dark) |
| :---: | :---: |
| ![Collaborative Editing](docs/v2.0.0/en/images/collaboration_light_theme.png) | ![Dynamic Kanban Board](docs/v2.0.0/en/images/kanban_dark_theme.png) |
| *Live multi-user cursors, embedded architecture diagrams & outline* | *Real-time Kanban views generated directly from local Markdown files* |
---

## Download (Latest Version)

| Platform | Architecture | Binary |
| :--- | :--- | :--- |
| **Windows** | x64 | [domepage-win.exe](https://github.com/domepage/releases/releases/latest/download/domepage-win.exe) |
| **Linux** | x64 | [domepage-linux](https://github.com/domepage/releases/releases/latest/download/domepage-linux) |
| **macOS** | Intel (x64) | [domepage-macos](https://github.com/domepage/releases/releases/latest/download/domepage-macos) |

* **Checksums (SHA-256):** [link](https://github.com/domepage/releases/releases/latest/)
* **All versions & changelogs:** [Releases page](https://github.com/domepage/releases/releases)

---

## User Guide
Read the complete [Domepage User Guide](./docs/v2.0.0/en/Readme_User_guide.md).

---

## AI & Extensibility (MCP)

Domepage includes native AI integrations and extensibility features.  
Read the full guide: [AI Integrations & Extensibility](./docs/v2.0.0/en/07_ai_integrations_and_extensibility.md).

---

## Quick Start

### Windows
1. Download `domepage-win-x64.exe` into a dedicated folder.
2. Double-click the executable (or run `.\domepage-win-x64.exe` from PowerShell).
3. Open your browser at `http://localhost:4000` to complete the initial setup.

> **Note:** On first launch, Windows SmartScreen may display a warning for unsigned binaries. Click **More info** → **Run anyway**.

### Linux
```bash
curl -LO https://github.com/domepage/releases/releases/latest/download/domepage-linux-x64
chmod +x domepage-linux-x64
./domepage-linux-x64
```

### macOS
```bash
curl -LO https://github.com/domepage/releases/releases/latest/download/domepage-macos-arm64
chmod +x domepage-macos-arm64
xattr -d com.apple.quarantine domepage-macos-arm64
```
(Replace arm64 with x64 if you are on an Intel Mac.)

## Custom Configuration (Before First Launch)

If you want to customize the default port (`4000`) or storage paths before starting Domepage for the very first time:

1. Open a terminal in the folder containing your Domepage binary.
2. Run the binary with the `--init` flag
   This generates a template config.json file in the current directory and exits immediately — without starting the server or creating any orphan folders.
3. Edit config.json in your preferred editor (for example, change the port from 4000 to 8080).
4. Launch Domepage normally: your custom settings will be applied automatically.

## Support & Feedback
Found a bug or have a feature request? Open an issue in the Issues tab.


