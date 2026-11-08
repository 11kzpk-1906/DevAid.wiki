<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🏗️ DevAid Architecture</span></h1><p><span>This page describes the internal architecture of DevAid, its major components, and how they work together.</span></p><p><span>DevAid follows a modular, command-oriented architecture built around Python and Typer.</span></p><h2><span>1. Architecture Overview</span></h2><p><span>DevAid is designed around five main layers:</span></p><ol start="1"><li><p><span>CLI Interface</span></p></li><li><p><span>Command Modules</span></p></li><li><p><span>Core Logic</span></p></li><li><p><span>Supporting Utilities</span></p></li><li><p><span>Output and Reporting</span></p></li></ol><p><span>Each layer has a specific responsibility, helping keep the application modular and maintainable.</span></p><h2><span>2. Technology Stack</span></h2>
Technology | Responsibility
-- | --
Python | Application logic
Typer | CLI interface and command registration
Rich | Terminal output
pytest | Automated testing
Ruff | Code quality
uv | Dependency management
Hatchling | Package building

<h2><span>13. Future Architecture Goals</span></h2><p><span>Potential areas for improvement include:</span></p><ul><li><p><span>More reusable diagnostic interfaces.</span></p></li><li><p><span>Consistent structured diagnostic results.</span></p></li><li><p><span>Improved plugin isolation.</span></p></li><li><p><span>Better performance for large projects.</span></p></li><li><p><span>Expanded integration testing.</span></p></li><li><p><span>More detailed machine-readable reports.</span></p></li></ul><p><span>These are development goals, not necessarily existing features.</span></p><h2><span>14. Related Documentation</span></h2><ul><li><p><a href="https://chatgpt.com/c/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://chatgpt.com/c/Commands-Reference"><span>Commands Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a></p></li><li><p><a href="https://chatgpt.com/c/Backup-and-Restore"><span>Backup and Restore</span></a></p></li><li><p><a href="https://chatgpt.com/c/Project-Snapshots"><span>Project Snapshots</span></a></p></li></ul><div><hr></div><p><strong><span>DevAid — Modular by design. Local by default.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 🏗️ DevAid Architecture

This page describes the internal architecture of DevAid, its major components, and how they work together.

DevAid follows a modular, command-oriented architecture built around Python and Typer.

## 1. Architecture Overview

DevAid is designed around five main layers:

1. CLI Interface
2. Command Modules
3. Core Logic
4. Supporting Utilities
5. Output and Reporting

Each layer has a specific responsibility, helping keep the application modular and maintainable.

## 2. Technology Stack

| Technology | Responsibility |
|---|---|
| Python | Application logic |
| Typer | CLI interface and command registration |
| Rich | Terminal output |
| pytest | Automated testing |
| Ruff | Code quality |
| uv | Dependency management |
| Hatchling | Package building |

## 3. Project Structure

The main application is located inside `apps/cli/src/devaid/`.

Important components include:

| Component | Responsibility |
|---|---|
| `main.py` | CLI application entry point |
| `commands/` | Individual command implementations |
| `tests/` | Automated test suite |
| `pyproject.toml` | Project metadata and configuration |
| `uv.lock` | Dependency lockfile |

The exact module structure may evolve as DevAid grows.

## 4. CLI Execution Flow

A typical DevAid command follows this sequence:

```text
User
  |
  v
Terminal
  |
  v
Typer CLI
  |
  v
Command Registration
  |
  v
Command Handler
  |
  v
Core Logic
  |
  v
Result Processing
  |
  v
Rich Terminal Output
```

### Explanation

**1. User input**

The developer enters a command in the terminal.

**2. CLI interface**

Typer parses the command and its arguments.

**3. Command handler**

The appropriate command function is executed.

**4. Core logic**

The command performs its analysis or operation.

**5. Result processing**

Results are prepared for display or export.

**6. Output**

Rich formats the results for the terminal.

## 5. Command Architecture

DevAid keeps individual commands modular.

For example:

```text
devaid/
│
├── main.py
│
└── commands/
    ├── backup.py
    ├── snapshot.py
    ├── doctor.py
    ├── analyze.py
    └── security.py
```

This is an illustrative selection, not the complete command inventory.

Each command should focus on a clearly defined responsibility.

## 6. Diagnostics Architecture

Diagnostic commands inspect project files and configuration.

A typical diagnostic process:

```text
Project Directory
       |
       v
File Discovery
       |
       v
Configuration Inspection
       |
       v
Diagnostic Checks
       |
       v
Finding Collection
       |
       v
Result Summary
```

Diagnostic checks should be:

- Predictable.
- Read-only by default.
- Safe when encountering invalid files.
- Clear about warnings and errors.

## 7. Backup Architecture

The backup system uses ZIP archives and integrity information.

Conceptual workflow:

```text
Project Files
     |
     v
File Selection
     |
     v
Exclusion Rules
     |
     v
ZIP Archive
     |
     v
SHA-256 Manifest
     |
     v
Backup Verification
     |
     v
Safe Restoration
```

The backup module is responsible for archive creation, integrity verification, and restoration.

## 8. Snapshot Architecture

The snapshot system records project file metadata.

Conceptual workflow:

```text
Project Directory
       |
       v
File Discovery
       |
       v
Metadata Collection
       |
       v
SHA-256 Hashing
       |
       v
JSON Snapshot
       |
       v
Snapshot Comparison
```

Snapshot comparison identifies added, modified, deleted, and unchanged files.

## 9. Configuration Architecture

DevAid supports project-level configuration through `.devaid.toml`.

Configuration allows developers to customize supported diagnostic behaviour.

Configuration should be:

- Easy to understand.
- Explicit.
- Validated before use.
- Safe when missing or invalid.

## 10. Plugin Architecture

DevAid supports optional analyzer plugins.

The plugin system allows external analyzers to extend the toolkit.

Important design principles:

- Plugins should remain optional.
- Plugin execution should be explicit.
- Untrusted plugins should not be treated as safe.
- Plugin failures should be handled clearly.

## 11. Testing Architecture

DevAid uses pytest to verify individual components and command behaviour.

Tests should cover:

- Normal execution.
- Invalid inputs.
- Missing files.
- Permission errors.
- Unexpected data.
- Cross-platform behaviour.
- Safety-related edge cases.

Temporary directories should be preferred for tests that create or modify files.

## 12. Architecture Principles

DevAid aims to maintain the following principles:

| Principle | Meaning |
|---|---|
| Modularity | Components have clear responsibilities. |
| Simplicity | Avoid unnecessary complexity. |
| Privacy | Keep project data local wherever possible. |
| Reliability | Handle errors predictably. |
| Extensibility | Allow new commands and analyzers. |
| Portability | Support multiple operating systems. |
| Safety | Avoid unexpected changes to user projects. |

## 13. Future Architecture Goals

Potential areas for improvement include:

- More reusable diagnostic interfaces.
- Consistent structured diagnostic results.
- Improved plugin isolation.
- Better performance for large projects.
- Expanded integration testing.
- More detailed machine-readable reports.

These are development goals, not necessarily existing features.

## 14. Related Documentation

- [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)
- [[Commands Reference](https://chatgpt.com/c/Commands-Reference)](Commands-Reference)
- [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide)
- [[Backup and Restore](https://chatgpt.com/c/Backup-and-Restore)](Backup-and-Restore)
- [[Project Snapshots](https://chatgpt.com/c/Project-Snapshots)](Project-Snapshots)

---

**DevAid — Modular by design. Local by default.**