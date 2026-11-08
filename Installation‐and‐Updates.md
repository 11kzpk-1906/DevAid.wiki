<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>📦 Installation and Updates</span></h1><p><span>This guide explains how to install DevAid, verify your installation, and keep it up to date.</span></p><h2><span>1. System Requirements</span></h2><p><span>Before installing DevAid, make sure you have:</span></p><ul><li><p><span>A supported operating system.</span></p></li><li><p><span>Python 3.11 or newer if installing from source.</span></p></li><li><p><code><span>uv</span></code><span> or </span><code><span>pip</span></code><span> for Python package installation.</span></p></li><li><p><span>Internet access for downloading DevAid and checking releases.</span></p></li></ul><p><span>Standalone binaries may have different requirements.</span></p><h2><span>2. Get DevAid</span></h2><p><span>Visit the official repository:</span></p><p><a href="https://github.com/11kzpk-1906/DevAid"><span>https://github.com/11kzpk-1906/DevAid</span></a></p><p><span>For the latest published version, visit:</span></p><p><a href="https://github.com/11kzpk-1906/DevAid/releases"><span>https://github.com/11kzpk-1906/DevAid/releases</span></a></p><p><span>Always download software from the official repository.</span></p><h2><span>3. Install from Source</span></h2><p><span>Clone the repository:</span></p><pre><code><span>git clone https://github.com/11kzpk-1906/DevAid.git</span></code></pre><p><span>Enter the project directory:</span></p><pre><code><span>cd DevAid</span></code></pre><p><span>Install the project in editable mode:</span></p><pre><code><span>uv sync</span></code></pre><p><span>Run DevAid:</span></p><pre><code><span>uv run devaid version</span></code></pre><h2><span>4. Verify Installation</span></h2><p><span>After installation, check whether DevAid is working:</span></p><pre><code><span>devaid version</span></code></pre><p><span>If you installed it through the project environment, use:</span></p><pre><code><span>uv run devaid version</span></code></pre><p><span>The installed version should be displayed.</span></p><h2><span>5. Check for Updates</span></h2><p><span>DevAid includes an update-check command:</span></p><pre><code><span>devaid update-check</span></code></pre><p><span>This checks GitHub for the latest stable release.</span></p><p><span>The command checks for updates; it does not automatically install them.</span></p><h2><span>6. Updating DevAid</span></h2><h3><span>Source installation</span></h3><p><span>Navigate to your DevAid repository:</span></p><pre><code><span>cd DevAid</span></code></pre><p><span>Pull the latest changes:</span></p><pre><code><span>git pull</span></code></pre><p><span>Synchronise the environment:</span></p><pre><code><span>uv sync</span></code></pre><p><span>Run the version command again:</span></p><pre><code><span>uv run devaid version</span></code></pre><p><span>If you have local modifications, review them before pulling updates.</span></p><h3><span>Standalone installation</span></h3><p><span>If you installed a standalone executable, download the appropriate newer release from the official GitHub Releases page and follow its installation instructions.</span></p><h2><span>7. Troubleshooting</span></h2>
Problem | What to check
-- | --
devaid is not recognised | Check whether the installation directory is on PATH.
Python is not found | Verify your Python installation.
uv is not recognised | Check whether uv is installed and available on PATH.
Update check fails | Check your internet connection and GitHub availability.
Installation fails | Review the error output and verify the requirements.

<h2><span>8. Installation Safety</span></h2><p><span>A few recommendations:</span></p><ul><li><p><span>Download releases only from the official repository.</span></p></li><li><p><span>Review changes before updating source installations.</span></p></li><li><p><span>Keep backups of important project data.</span></p></li><li><p><span>Avoid running commands you do not understand.</span></p></li><li><p><span>Never share API keys, passwords, or private credentials in issue reports.</span></p></li></ul><h2><span>9. Useful Resources</span></h2><ul><li><p><a href="https://github.com/11kzpk-1906/DevAid"><span>DevAid Repository</span></a></p></li><li><p><a href="https://github.com/11kzpk-1906/DevAid/releases"><span>GitHub Releases</span></a></p></li><li><p><a href="https://chatgpt.com/c/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://chatgpt.com/c/Commands-Reference"><span>Commands Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/FAQ"><span>FAQ</span></a></p></li></ul><div><hr></div><p><strong><span>DevAid — Simple installation. Transparent updates. Developer freedom.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 📦 Installation and Updates

This guide explains how to install DevAid, verify your installation, and keep it up to date.

## 1. System Requirements

Before installing DevAid, make sure you have:

- A supported operating system.
- Python 3.11 or newer if installing from source.
- `uv` or `pip` for Python package installation.
- Internet access for downloading DevAid and checking releases.

Standalone binaries may have different requirements.

## 2. Get DevAid

Visit the official repository:

https://github.com/11kzpk-1906/DevAid

For the latest published version, visit:

https://github.com/11kzpk-1906/DevAid/releases

Always download software from the official repository.

## 3. Install from Source

Clone the repository:

```powershell
git clone https://github.com/11kzpk-1906/DevAid.git
```

Enter the project directory:

```powershell
cd DevAid
```

Install the project in editable mode:

```powershell
uv sync
```

Run DevAid:

```powershell
uv run devaid version
```

## 4. Verify Installation

After installation, check whether DevAid is working:

```powershell
devaid version
```

If you installed it through the project environment, use:

```powershell
uv run devaid version
```

The installed version should be displayed.

## 5. Check for Updates

DevAid includes an update-check command:

```powershell
devaid update-check
```

This checks GitHub for the latest stable release.

The command checks for updates; it does not automatically install them.

## 6. Updating DevAid

### Source installation

Navigate to your DevAid repository:

```powershell
cd DevAid
```

Pull the latest changes:

```powershell
git pull
```

Synchronise the environment:

```powershell
uv sync
```

Run the version command again:

```powershell
uv run devaid version
```

If you have local modifications, review them before pulling updates.

### Standalone installation

If you installed a standalone executable, download the appropriate newer release from the official GitHub Releases page and follow its installation instructions.

## 7. Troubleshooting

| Problem | What to check |
|---|---|
| `devaid` is not recognised | Check whether the installation directory is on PATH. |
| Python is not found | Verify your Python installation. |
| `uv` is not recognised | Check whether uv is installed and available on PATH. |
| Update check fails | Check your internet connection and GitHub availability. |
| Installation fails | Review the error output and verify the requirements. |

## 8. Installation Safety

A few recommendations:

- Download releases only from the official repository.
- Review changes before updating source installations.
- Keep backups of important project data.
- Avoid running commands you do not understand.
- Never share API keys, passwords, or private credentials in issue reports.

## 9. Useful Resources

- [[DevAid Repository](https://github.com/11kzpk-1906/DevAid)](https://github.com/11kzpk-1906/DevAid)
- [[GitHub Releases](https://github.com/11kzpk-1906/DevAid/releases)](https://github.com/11kzpk-1906/DevAid/releases)
- [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)
- [[Commands Reference](https://chatgpt.com/c/Commands-Reference)](Commands-Reference)
- [[FAQ](https://chatgpt.com/c/FAQ)](FAQ)

---

**DevAid — Simple installation. Transparent updates. Developer freedom.**