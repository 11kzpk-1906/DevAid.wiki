<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>📚 DevAid Commands Reference</span></h1><p><span>This page documents the commands available in </span><strong><span>DevAid v0.2.0</span></strong><span>.</span></p><p><span>DevAid is a local-first developer toolkit designed to help inspect, diagnose, understand, and improve software projects.</span></p><h2><span>1. Getting Help</span></h2><p><span>To display all available commands:</span></p><pre><code><span>devaid --help</span></code></pre><p><span>To view options for a particular command:</span></p><pre><code><span>devaid COMMAND --help</span></code></pre><p><span>To check your installed version:</span></p><pre><code><span>devaid version</span></code></pre><p><span>Commands that accept a project path generally operate on the current directory when you pass </span><code><span>.</span></code><span>.</span></p><div><hr></div><h2><span>2. 🚀 Getting Started Commands</span></h2>
Command | Description
-- | --
devaid version | Displays the installed DevAid version.
devaid welcome | Opens the guided first-run menu.
devaid dashboard | Opens the interactive diagnostics dashboard.
devaid update-check | Checks GitHub for the latest stable release.

<div><hr></div><h2><span>11. ❓ Need More Help?</span></h2><p><span>If you are unsure about a command, use:</span></p><pre><code><span>devaid COMMAND --help</span></code></pre><p><span>You can also explore the project:</span></p><ul><li><p><a href="https://chatgpt.com/c/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://chatgpt.com/c/Backup-and-Restore"><span>Backup and Restore</span></a></p></li><li><p><a href="https://chatgpt.com/c/Project-Snapshots"><span>Project Snapshots</span></a></p></li><li><p><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a></p></li></ul><p><span>Report bugs or suggest improvements through the </span><a href="https://github.com/11kzpk-1906/DevAid/issues"><span>GitHub Issues</span></a><span> page.</span></p><div><hr></div><p><strong><span>DevAid v0.2.0 — Build better. Debug smarter. Ship confidently.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 📚 DevAid Commands Reference

This page documents the commands available in **DevAid v0.2.0**.

DevAid is a local-first developer toolkit designed to help inspect, diagnose, understand, and improve software projects.

## 1. Getting Help

To display all available commands:

```bash
devaid --help
```

To view options for a particular command:

```bash
devaid COMMAND --help
```

To check your installed version:

```bash
devaid version
```

Commands that accept a project path generally operate on the current directory when you pass `.`.

---

## 2. 🚀 Getting Started Commands

| Command | Description |
|---|---|
| `devaid version` | Displays the installed DevAid version. |
| `devaid welcome` | Opens the guided first-run menu. |
| `devaid dashboard` | Opens the interactive diagnostics dashboard. |
| `devaid update-check` | Checks GitHub for the latest stable release. |

### Examples

```bash
devaid version
devaid welcome
devaid dashboard
devaid update-check
```

**Note:** `update-check` only checks for updates. It does not automatically download or install them.

---

## 3. 🔍 Project Analysis

| Command | Description |
|---|---|
| `devaid analyze PATH` | Identifies project languages, frameworks, and package managers. |
| `devaid deps PATH` | Inspects dependency manifests offline. |
| `devaid suggest PATH` | Recommends practical project improvements. |
| `devaid health PATH` | Generates a project health report. |

### Examples

```bash
devaid analyze .
devaid deps .
devaid suggest .
devaid health .
```

These commands help you understand your project's structure and identify potential improvements.

---

## 4. 🩺 Diagnostics

DevAid provides several specialized diagnostic commands.

| Command | Description |
|---|---|
| `devaid doctor PATH` | Runs the full set of local project diagnostics. |
| `devaid test-doctor PATH` | Checks test and CI readiness without running the test suite. |
| `devaid git PATH` | Reviews Git repository state without changing it. |
| `devaid release PATH` | Checks release metadata and readiness. |
| `devaid performance PATH` | Runs static performance-hygiene checks. |
| `devaid accessibility PATH` | Checks HTML for common accessibility issues. |
| `devaid deploy PATH` | Reviews common deployment configuration files offline. |
| `devaid config PATH` | Checks configuration and ignore-file hygiene. |
| `devaid env` | Reports local development environment information. |
| `devaid api URL` | Sends a read-only HTTP GET request and inspects the response. |
| `devaid docs PATH` | Checks documentation completeness. |
| `devaid security PATH` | Scans local project files for common security hygiene issues. |

### Examples

```bash
devaid doctor .
devaid test-doctor .
devaid git .
devaid security .
devaid accessibility .
devaid docs .
```

### Specialized diagnostics

| Command | Description |
|---|---|
| `devaid workflow-doctor PATH` | Reviews GitHub Actions permissions, action pinning, and checkout credential settings. |
| `devaid docker-doctor PATH` | Reviews Dockerfiles and Compose files for common security and reliability issues. |
| `devaid package-doctor PATH` | Checks Python and Node.js manifests and lockfile consistency. |
| `devaid python-doctor PATH` | Reviews Python project structure and requirements hygiene. |
| `devaid javascript-doctor PATH` | Reviews Node.js metadata and project hygiene. |

### Examples

```bash
devaid workflow-doctor .
devaid docker-doctor .
devaid package-doctor .
devaid python-doctor .
devaid javascript-doctor .
```

---

## 5. 💾 Backup and Restore

DevAid includes local project backup and restoration tools.

| Command | Description |
|---|---|
| `devaid backup` | Creates a local ZIP backup of a project. |
| `devaid backup-verify ARCHIVE` | Verifies a backup manifest and archived file checksums. |
| `devaid restore ARCHIVE --destination PATH` | Restores a verified backup into a new directory. |

### Create a backup

```bash
devaid backup .
```

Specify an output file:

```bash
devaid backup . --output project-backup.zip
```

### Verify a backup

```bash
devaid backup-verify project-backup.zip
```

### Restore a backup

```bash
devaid restore project-backup.zip --destination ./restored-project
```

**Important:**
- Backups exclude common secrets and generated folders.
- Always review an archive before sharing it.
- Restore requires a destination that does not already exist.
- DevAid does not overwrite an existing project directory.

---

## 6. 📸 Project Snapshots

Snapshots let you record and compare project file states.

| Command | Description |
|---|---|
| `devaid snapshot` | Creates a project snapshot. |
| `devaid snapshot-compare BEFORE AFTER` | Compares two snapshots. |

### Create a snapshot

```bash
devaid snapshot .
```

Specify an output file:

```bash
devaid snapshot . --output before.json
```

### Compare snapshots

```bash
devaid snapshot-compare before.json after.json
```

The comparison identifies:

- Added files
- Modified files
- Deleted files
- Unchanged files

Snapshots contain relative paths, file sizes, and SHA-256 hashes. They do not contain the contents of project files.

---

## 7. ⚙️ Configuration

DevAid supports a local diagnostic configuration profile.

| Command | Description |
|---|---|
| `devaid config-init PATH` | Creates a starter `.devaid.toml` configuration file. |

### Initialize configuration

```bash
devaid config-init .
```

This creates a starter configuration file without overwriting an existing one.

Example:

```toml
[doctor]
skip = ["accessibility", "performance"]
```

You can edit the configuration to skip selected checks during a full doctor run.

---

## 8. 📊 Reports

| Command | Description |
|---|---|
| `devaid report PATH` | Exports supported diagnostic findings as Markdown or JSON. |

Example:

```bash
devaid report .
```

Use the command-specific help to see available report options:

```bash
devaid report --help
```

---

## 9. 🧩 Plugins

DevAid supports optional third-party analyzer plugins.

| Command | Description |
|---|---|
| `devaid plugins` | Lists installed analyzer plugins without importing them. |
| `devaid plugin-run NAME PATH` | Explicitly loads and runs one installed analyzer plugin. |

Examples:

```bash
devaid plugins
```

Run a specific plugin:

```bash
devaid plugin-run PLUGIN_NAME .
```

Only run plugins you trust, because explicitly running a plugin loads its code.

---

## 10. 💡 Command Quick Reference

| Category | Commands |
|---|---|
| [Getting Started](https://chatgpt.com/c/Getting-Started) | `version`, `welcome`, `dashboard`, `update-check` |
| Analysis | `analyze`, `deps`, `suggest`, `health` |
| Diagnostics | `doctor`, `test-doctor`, `git`, `release`, `performance` |
| Quality | `accessibility`, `deploy`, `config`, `env`, `api`, `docs`, `security` |
| Specialized Checks | `workflow-doctor`, `docker-doctor`, `package-doctor`, `python-doctor`, `javascript-doctor` |
| Backup | `backup`, `backup-verify`, `restore` |
| Snapshots | `snapshot`, `snapshot-compare` |
| Configuration | `config-init` |
| Reports | `report` |
| Plugins | `plugins`, `plugin-run` |

---

## 11. ❓ Need More Help?

If you are unsure about a command, use:

```bash
devaid COMMAND --help
```

You can also explore the project:

- [Getting Started](Getting-Started)
- [[Backup and Restore](https://chatgpt.com/c/Backup-and-Restore)](Backup-and-Restore)
- [[Project Snapshots](https://chatgpt.com/c/Project-Snapshots)](Project-Snapshots)
- [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide)

Report bugs or suggest improvements through the [[GitHub Issues](https://github.com/11kzpk-1906/DevAid/issues)](https://github.com/11kzpk-1906/DevAid/issues) page.

---

**DevAid v0.2.0 — Build better. Debug smarter. Ship confidently.**