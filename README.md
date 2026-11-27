# Domepage — Official Releases

**Domepage** is a sovereign, self-hosted Markdown workspace with real-time collaboration. Your files stay on your disk as plain `.md` files — zero vendor lock-in.

This repository hosts the official standalone binaries (Single Executable Applications) and installation instructions.

---

## Download (Latest Version)

| Platform | Architecture | Binary |
| :--- | :--- | :--- |
| **Windows** | x64 | [domepage-win-x64.exe](https://github.com/domepage/releases/releases/latest/download/domepage-win-x64.exe) |
| **Linux** | x64 | [domepage-linux-x64](https://github.com/domepage/releases/releases/latest/download/domepage-linux-x64) |
| **macOS** | Apple Silicon (arm64) | [domepage-macos-arm64](https://github.com/domepage/releases/releases/latest/download/domepage-macos-arm64) |
| **macOS** | Intel (x64) | [domepage-macos-x64](https://github.com/domepage/releases/releases/latest/download/domepage-macos-x64) |

* **Checksums (SHA-256):** [SHA256SUMS.txt](https://github.com/domepage/releases/releases/latest/download/SHA256SUMS.txt)
* **All versions & changelogs:** [Releases page](https://github.com/domepage/releases/releases)

---

## Quick Start

### Windows
1. Download `domepage-win-x64.exe` into a dedicated folder.
2. Double-click the executable (or run `.\domepage-win-x64.exe` from PowerShell).
3. Open your browser at `http://localhost:4000` to complete the initial setup.

> **Note:** On first launch, Windows SmartScreen may display a warning for unsigned binaries. Click **More info** → **Run anyway**.

### Linux
```bash
curl -LO [https://github.com/domepage/releases/releases/latest/download/domepage-linux-x64](https://github.com/domepage/releases/releases/latest/download/domepage-linux-x64)
chmod +x domepage-linux-x64
./domepage-linux-x64
```

### macOS
```bash
curl -LO [https://github.com/domepage/releases/releases/latest/download/domepage-macos-arm64](https://github.com/domepage/releases/releases/latest/download/domepage-macos-arm64)
chmod +x domepage-macos-arm64
xattr -d com.apple.quarantine domepage-macos-arm64
```
(Replace arm64 with x64 if you are on an Intel Mac.)

## Support & Feedback
Found a bug or have a feature request? Open an issue in the Issues tab.


