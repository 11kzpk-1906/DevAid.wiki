<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🚀 Getting Started with DevAid</span></h1><p><span>Welcome to DevAid! This guide will help you download, install, configure, and run DevAid for the first time.</span></p><h2><span>1. 📋 System Requirements</span></h2><p><span>DevAid supports the following environments:</span></p>
Requirement | Details
-- | --
Operating System | Windows, Linux, macOS
Python | Python 3.11+ (for Python installation)
Architecture | x64 / ARM64, depending on the build
Internet | Required for update checking and downloading
Storage | Depends on installation method

<p><span>Run commands from the appropriate project directory when they operate on a project.</span></p><h2><span>6. 🧭 Interactive Mode</span></h2><p><span>Launch:</span></p><pre><code><span>devaid welcome</span></code></pre><p><span>The interactive menu provides quick access to:</span></p><ul><li><p><span>Doctor</span></p></li><li><p><span>Analyze</span></p></li><li><p><span>Dashboard</span></p></li><li><p><span>Configuration</span></p></li><li><p><span>Help</span></p></li><li><p><span>Quit</span></p></li></ul><h2><span>7. 🔄 Updating DevAid</span></h2><p><span>Check whether a newer release is available:</span></p><pre><code><span>devaid update-check</span></code></pre><p><span>This command checks the latest stable GitHub release. It does not automatically install updates.</span></p><p><span>Download newer versions from the official Releases page.</span></p><h2><span>8. 🛠️ Troubleshooting</span></h2><h3><span>Command not recognised</span></h3><p><span>Ensure you're running the executable from its extracted directory or have configured its location in your system PATH.</span></p><h3><span>Permission denied on Linux/macOS</span></h3><p><span>Check the executable's permissions and allow execution if necessary.</span></p><h3><span>Update check fails</span></h3><p><span>Check your internet connection and try again later.</span></p><h3><span>Unsure which command to use?</span></h3><p><span>Run:</span></p><pre><code><span>devaid --help</span></code></pre><h2><span>9. 📚 What's Next?</span></h2><p><span>Continue exploring the documentation:</span></p><ul><li><p><a href="https://chatgpt.com/c/Commands-Reference"><span>Commands Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/Diagnostics"><span>Diagnostics</span></a></p></li><li><p><a href="https://chatgpt.com/c/Backup-and-Restore"><span>Backup &amp; Restore</span></a></p></li><li><p><a href="https://chatgpt.com/c/Project-Snapshots"><span>Project Snapshots</span></a></p></li><li><p><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a></p></li></ul><div><hr></div><p><strong><span>DevAid — Built for developers. Open to everyone.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 🚀 Getting Started with DevAid

Welcome to DevAid! This guide will help you download, install, configure, and run DevAid for the first time.

## 1. 📋 System Requirements

DevAid supports the following environments:

| Requirement | Details |
|---|---|
| Operating System | Windows, Linux, macOS |
| Python | Python 3.11+ (for Python installation) |
| Architecture | x64 / ARM64, depending on the build |
| Internet | Required for update checking and downloading |
| Storage | Depends on installation method |

Prebuilt binaries do not require a separate Python installation.

## 2. 📥 Download DevAid

Visit the official repository:

**[[DevAid on GitHub](https://github.com/11kzpk-1906/DevAid)](https://github.com/11kzpk-1906/DevAid)**

For prebuilt binaries, visit:

**[[DevAid Releases](https://github.com/11kzpk-1906/DevAid/releases)](https://github.com/11kzpk-1906/DevAid/releases)**

Choose the archive matching your system:

| Platform | Download |
|---|---|
| Windows x64 | `devaid-windows-x64.zip` |
| Linux x64 | `devaid-linux-x64.zip` |
| macOS ARM64 | `devaid-macos-arm64.zip` |

Only download releases from the official repository.

## 3. 💻 Installation

### Windows

1. Download `devaid-windows-x64.zip`.
2. Extract the archive.
3. Open the extracted folder.
4. Run the DevAid executable.
5. Open PowerShell in the executable's directory to run commands.

### Linux

1. Download `devaid-linux-x64.zip`.
2. Extract the archive.
3. Open a terminal in the extracted directory.
4. Make the executable permission-enabled if necessary.
5. Run the executable.

### macOS

1. Download `devaid-macos-arm64.zip`.
2. Extract the archive.
3. Open the extracted directory.
4. Run the executable.

Note: This build targets Apple Silicon Macs.

## 4. 🐍 Alternative: Install Using Python

If you prefer running DevAid through Python tooling, clone the repository:

```bash
git clone https://github.com/11kzpk-1906/DevAid.git
cd DevAid
```

Install the project using uv:

```bash
uv sync
```

Run DevAid:

```bash
uv run devaid --help
```

## 5. ⚡ Your First Commands

Start by exploring these commands:

| Command | Purpose |
|---|---|
| `devaid --help` | Display available commands |
| `devaid version` | Display installed version |
| `devaid welcome` | Open the interactive menu |
| `devaid doctor` | Run project diagnostics |
| `devaid health` | Check project health |
| `devaid analyze` | Analyse a project |
| `devaid update-check` | Check for newer releases |

Run commands from the appropriate project directory when they operate on a project.

## 6. 🧭 Interactive Mode

Launch:

```bash
devaid welcome
```

The interactive menu provides quick access to:

- Doctor
- Analyze
- Dashboard
- Configuration
- Help
- Quit

## 7. 🔄 Updating DevAid

Check whether a newer release is available:

```bash
devaid update-check
```

This command checks the latest stable GitHub release. It does not automatically install updates.

Download newer versions from the official Releases page.

## 8. 🛠️ Troubleshooting

### Command not recognised

Ensure you're running the executable from its extracted directory or have configured its location in your system PATH.

### Permission denied on Linux/macOS

Check the executable's permissions and allow execution if necessary.

### Update check fails

Check your internet connection and try again later.

### Unsure which command to use?

Run:

```bash
devaid --help
```

## 9. 📚 What's Next?

Continue exploring the documentation:

- [[Commands Reference](https://chatgpt.com/c/Commands-Reference)](Commands-Reference)
- [[Diagnostics](https://chatgpt.com/c/Diagnostics)](Diagnostics)
- [[Backup & Restore](https://chatgpt.com/c/Backup-and-Restore)](Backup-and-Restore)
- [[Project Snapshots](https://chatgpt.com/c/Project-Snapshots)](Project-Snapshots)
- [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide)

---

**DevAid — Built for developers. Open to everyone.**