<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>📸 Project Snapshots</span></h1><p><span>DevAid's snapshot feature helps developers track changes in their projects without copying or storing the actual contents of every file.</span></p><p><span>It creates structured JSON records containing file metadata and SHA-256 hashes, allowing developers to compare project states over time.</span></p><h2><span>1. Overview</span></h2><p><span>DevAid provides two snapshot commands:</span></p>
Command | Purpose
-- | --
devaid snapshot | Creates a project snapshot.
devaid snapshot-compare | Compares two snapshots.

<p><span>Use snapshots to understand changes and backups to preserve project files.</span></p><h2><span>8. Troubleshooting</span></h2><h3><span>Snapshot creation fails</span></h3><p><span>Check that:</span></p><ul><li><p><span>The project directory exists.</span></p></li><li><p><span>You have permission to read the files.</span></p></li><li><p><span>The output directory is writable.</span></p></li></ul><h3><span>Snapshot comparison fails</span></h3><p><span>Check that:</span></p><ul><li><p><span>Both snapshot files exist.</span></p></li><li><p><span>Both files contain valid snapshot data.</span></p></li><li><p><span>Neither snapshot has been manually corrupted.</span></p></li></ul><h3><span>No changes are detected</span></h3><p><span>If both snapshots report the same files and hashes, DevAid may have found no changes between the recorded project states.</span></p><h2><span>9. Related Documentation</span></h2><ul><li><p><a href="https://chatgpt.com/c/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://chatgpt.com/c/Commands-Reference"><span>Commands Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/Backup-and-Restore"><span>Backup and Restore</span></a></p></li><li><p><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a></p></li></ul><div><hr></div><p><strong><span>DevAid — Understand every change. Stay in control.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 📸 Project Snapshots

DevAid's snapshot feature helps developers track changes in their projects without copying or storing the actual contents of every file.

It creates structured JSON records containing file metadata and SHA-256 hashes, allowing developers to compare project states over time.

## 1. Overview

DevAid provides two snapshot commands:

| Command | Purpose |
|---|---|
| `devaid snapshot` | Creates a project snapshot. |
| `devaid snapshot-compare` | Compares two snapshots. |

Snapshots are useful for:
- Tracking project changes.
- Reviewing modifications.
- Identifying newly added files.
- Detecting deleted files.
- Comparing project states before and after development.

## 2. Creating a Snapshot

Run the following command from your project:

```bash
devaid snapshot .
```

Specify a custom output file:

```bash
devaid snapshot . --output before.json
```

DevAid generates a JSON file containing information about eligible project files.

## 3. What's Inside a Snapshot?

A snapshot records information such as:

- Relative file paths.
- File sizes.
- SHA-256 file hashes.

It does not store the contents of your project files.

This makes snapshots useful for tracking changes without creating full project copies.

## 4. Comparing Snapshots

After making changes to your project, create another snapshot:

```bash
devaid snapshot . --output after.json
```

Compare the two snapshots:

```bash
devaid snapshot-compare before.json after.json
```

DevAid identifies four types of changes:

| Change | Meaning |
|---|---|
| Added | A file exists in the newer snapshot but not the older one. |
| Modified | A file's recorded metadata or hash has changed. |
| Deleted | A file existed in the older snapshot but not the newer one. |
| Unchanged | A file remains the same. |

## 5. Recommended Workflow

Follow this simple workflow when working on a project.

**Step 1 — Capture the original state**

```bash
devaid snapshot . --output before.json
```

**Step 2 — Make your project changes**

Edit your source code, update dependencies, or modify configuration files.

**Step 3 — Capture the new state**

```bash
devaid snapshot . --output after.json
```

**Step 4 — Compare the results**

```bash
devaid snapshot-compare before.json after.json
```

Review the differences to understand what changed.

## 6. Snapshot Safety

DevAid uses several safeguards:

- Stores relative paths rather than absolute paths.
- Uses SHA-256 hashes to identify file changes.
- Excludes common sensitive and generated files.
- Skips symbolic links.
- Validates snapshot metadata and paths.

Snapshots are designed for project comparison, not as a replacement for backups or version control.

## 7. Snapshots vs Backups

| Feature | Snapshots | Backups |
|---|---|---|
| Stores file contents | No | Yes |
| Tracks file changes | Yes | No, not by themselves |
| Uses SHA-256 | Yes | Yes |
| Creates ZIP archives | No | Yes |
| Supports restoration | No | Yes |
| Main purpose | Change tracking | Project recovery |

Use snapshots to understand changes and backups to preserve project files.

## 8. Troubleshooting

### Snapshot creation fails

Check that:
- The project directory exists.
- You have permission to read the files.
- The output directory is writable.

### Snapshot comparison fails

Check that:
- Both snapshot files exist.
- Both files contain valid snapshot data.
- Neither snapshot has been manually corrupted.

### No changes are detected

If both snapshots report the same files and hashes, DevAid may have found no changes between the recorded project states.

## 9. Related Documentation

- [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)
- [[Commands Reference](https://chatgpt.com/c/Commands-Reference)](Commands-Reference)
- [[Backup and Restore](https://chatgpt.com/c/Backup-and-Restore)](Backup-and-Restore)
- [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide)

---

**DevAid — Understand every change. Stay in control.**