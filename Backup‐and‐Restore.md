<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>💾 Backup and Restore</span></h1><p><span>DevAid provides local project backup and restoration functionality to help developers protect their work and recover projects when needed.</span></p><p><span>The backup system uses ZIP archives and a SHA-256 integrity manifest to verify archived files.</span></p><h2><span>1. Overview</span></h2><p><span>DevAid supports three backup operations:</span></p>
Command | Purpose
-- | --
devaid backup | Creates a project backup.
devaid backup-verify | Verifies backup integrity.
devaid restore | Restores a verified backup into a new directory.

<p><span>All operations are performed locally.</span></p><h2><span>2. Creating a Backup</span></h2><p><span>To back up the current project:</span></p><pre><code><span>devaid backup .</span></code></pre><p><span>Specify a custom output location:</span></p><pre><code><span>devaid backup . --output project-backup.zip</span></code></pre><p><span>DevAid creates a ZIP archive containing eligible project files.</span></p><h3><span>What gets excluded?</span></h3><p><span>DevAid excludes common sensitive and generated content, including:</span></p><ul><li><p><span>Environment files such as </span><code><span>.env</span></code></p></li><li><p><span>Private keys and credential files</span></p></li><li><p><span>Version-control directories</span></p></li><li><p><span>Virtual environments</span></p></li><li><p><span>Common caches</span></p></li><li><p><span>Dependency directories</span></p></li></ul><p><span>Exclusions help reduce unnecessary archive contents and avoid including common secrets.</span></p><p><strong><span>Important:</span></strong><span> Exclusions are not a guarantee that every sensitive file will be detected. Review your archive before sharing it.</span></p><h2><span>3. Verifying a Backup</span></h2><p><span>Before restoring an archive, verify its integrity.</span></p><p><span>Run:</span></p><pre><code><span>devaid backup-verify project-backup.zip</span></code></pre><p><span>DevAid checks:</span></p><ul><li><p><span>Backup archive validity</span></p></li><li><p><span>Manifest availability</span></p></li><li><p><span>Archived file metadata</span></p></li><li><p><span>SHA-256 checksums</span></p></li></ul><p><span>A successful verification confirms that the archived files match the integrity information recorded in the manifest.</span></p><p><span>Example successful output:</span></p><pre><code><span>Backup verified. 25 files passed integrity checks.</span></code></pre><p><span>The number above is illustrative.</span></p><h2><span>4. Restoring a Backup</span></h2><p><span>Restore a verified archive into a new directory:</span></p><pre><code><span>devaid restore project-backup.zip --destination ./restored-project</span></code></pre><p><span>DevAid verifies the backup before restoration.</span></p><h3><span>Important restoration rules</span></h3><ul><li><p><span>The destination directory must not already exist.</span></p></li><li><p><span>Existing project files are never intentionally overwritten.</span></p></li><li><p><span>Invalid or corrupted archives are rejected.</span></p></li><li><p><span>Restoration errors are reported to the terminal.</span></p></li></ul><p><span>Choose a separate destination to preserve your current project.</span></p><h2><span>5. Recommended Workflow</span></h2><p><span>For safer project recovery, follow this sequence:</span></p><p><strong><span>Step 1 — Create a backup</span></strong></p><pre><code><span>devaid backup . --output project-backup.zip</span></code></pre><p><strong><span>Step 2 — Verify the archive</span></strong></p><pre><code><span>devaid backup-verify project-backup.zip</span></code></pre><p><strong><span>Step 3 — Restore when needed</span></strong></p><pre><code><span>devaid restore project-backup.zip --destination ./project-restored</span></code></pre><p><strong><span>Step 4 — Inspect the restored project</span></strong></p><p><span>Open the restored directory and check that the required files are present.</span></p><h2><span>6. Troubleshooting</span></h2><h3><span>Backup creation fails</span></h3><p><span>Check that:</span></p><ul><li><p><span>The source directory exists.</span></p></li><li><p><span>You have permission to read the project files.</span></p></li><li><p><span>The output location is writable.</span></p></li><li><p><span>The output archive is not inside an inaccessible location.</span></p></li></ul><h3><span>Backup verification fails</span></h3><p><span>Possible causes include:</span></p><ul><li><p><span>An invalid ZIP archive.</span></p></li><li><p><span>Missing manifest information.</span></p></li><li><p><span>Modified archived files.</span></p></li><li><p><span>Incorrect archive contents.</span></p></li></ul><p><span>Try creating a fresh backup if the original archive is damaged.</span></p><h3><span>Restoration fails</span></h3><p><span>Check that:</span></p><ul><li><p><span>The archive exists.</span></p></li><li><p><span>The archive passes verification.</span></p></li><li><p><span>The destination directory does not already exist.</span></p></li><li><p><span>You have permission to create files in the destination's parent directory.</span></p></li></ul><h2><span>7. Best Practices</span></h2><ul><li><p><span>Create backups before significant project changes.</span></p></li><li><p><span>Verify important backups.</span></p></li><li><p><span>Keep backups separate from the original project.</span></p></li><li><p><span>Do not share archives without reviewing their contents.</span></p></li><li><p><span>Keep more than one backup of important projects.</span></p></li><li><p><span>Test restoration periodically.</span></p></li></ul><h2><span>8. Related Documentation</span></h2><ul><li><p><a href="https://chatgpt.com/c/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://chatgpt.com/c/Commands-Reference"><span>Commands Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/Project-Snapshots"><span>Project Snapshots</span></a></p></li><li><p><a href="https://chatgpt.com/c/Development-Guide"><span>Development Guide</span></a></p></li></ul><div><hr></div><p><strong><span>DevAid — Your projects. Your data. Your control.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 💾 Backup and Restore

DevAid provides local project backup and restoration functionality to help developers protect their work and recover projects when needed.

The backup system uses ZIP archives and a SHA-256 integrity manifest to verify archived files.

## 1. Overview

DevAid supports three backup operations:

| Command | Purpose |
|---|---|
| `devaid backup` | Creates a project backup. |
| `devaid backup-verify` | Verifies backup integrity. |
| `devaid restore` | Restores a verified backup into a new directory. |

All operations are performed locally.

## 2. Creating a Backup

To back up the current project:

```bash
devaid backup .
```

Specify a custom output location:

```bash
devaid backup . --output project-backup.zip
```

DevAid creates a ZIP archive containing eligible project files.

### What gets excluded?

DevAid excludes common sensitive and generated content, including:

- Environment files such as `.env`
- Private keys and credential files
- Version-control directories
- Virtual environments
- Common caches
- Dependency directories

Exclusions help reduce unnecessary archive contents and avoid including common secrets.

**Important:** Exclusions are not a guarantee that every sensitive file will be detected. Review your archive before sharing it.

## 3. Verifying a Backup

Before restoring an archive, verify its integrity.

Run:

```bash
devaid backup-verify project-backup.zip
```

DevAid checks:

- Backup archive validity
- Manifest availability
- Archived file metadata
- SHA-256 checksums

A successful verification confirms that the archived files match the integrity information recorded in the manifest.

Example successful output:

```text
Backup verified. 25 files passed integrity checks.
```

The number above is illustrative.

## 4. Restoring a Backup

Restore a verified archive into a new directory:

```bash
devaid restore project-backup.zip --destination ./restored-project
```

DevAid verifies the backup before restoration.

### Important restoration rules

- The destination directory must not already exist.
- Existing project files are never intentionally overwritten.
- Invalid or corrupted archives are rejected.
- Restoration errors are reported to the terminal.

Choose a separate destination to preserve your current project.

## 5. Recommended Workflow

For safer project recovery, follow this sequence:

**Step 1 — Create a backup**

```bash
devaid backup . --output project-backup.zip
```

**Step 2 — Verify the archive**

```bash
devaid backup-verify project-backup.zip
```

**Step 3 — Restore when needed**

```bash
devaid restore project-backup.zip --destination ./project-restored
```

**Step 4 — Inspect the restored project**

Open the restored directory and check that the required files are present.

## 6. Troubleshooting

### Backup creation fails

Check that:

- The source directory exists.
- You have permission to read the project files.
- The output location is writable.
- The output archive is not inside an inaccessible location.

### Backup verification fails

Possible causes include:

- An invalid ZIP archive.
- Missing manifest information.
- Modified archived files.
- Incorrect archive contents.

Try creating a fresh backup if the original archive is damaged.

### Restoration fails

Check that:

- The archive exists.
- The archive passes verification.
- The destination directory does not already exist.
- You have permission to create files in the destination's parent directory.

## 7. Best Practices

- Create backups before significant project changes.
- Verify important backups.
- Keep backups separate from the original project.
- Do not share archives without reviewing their contents.
- Keep more than one backup of important projects.
- Test restoration periodically.

## 8. Related Documentation

- [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)
- [[Commands Reference](https://chatgpt.com/c/Commands-Reference)](Commands-Reference)
- [[Project Snapshots](https://chatgpt.com/c/Project-Snapshots)](Project-Snapshots)
- [[Development Guide](https://chatgpt.com/c/Development-Guide)](Development-Guide)

---

**DevAid — Your projects. Your data. Your control.**