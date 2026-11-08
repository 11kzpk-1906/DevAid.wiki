<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>🛠️ Troubleshooting</span></h1><p><span>This page helps you identify and resolve common problems when using DevAid.</span></p><p><span>Before reporting an issue, try the checks below.</span></p><h2><span>1. Installation Problems</span></h2><h3><code><span>devaid</span></code><span> is not recognised</span></h3><p><strong><span>Possible cause:</span></strong><span> DevAid is not installed correctly or its executable directory is missing from PATH.</span></p><p><strong><span>What to try:</span></strong></p><ul><li><p><span>Verify that the installation completed successfully.</span></p></li><li><p><span>Check your PATH configuration.</span></p></li><li><p><span>If using the project environment, try:</span></p></li></ul><pre><code><span>uv run devaid version</span></code></pre><h3><span>Python is not recognised</span></h3><p><strong><span>Possible cause:</span></strong><span> Python is missing or unavailable through PATH.</span></p><p><strong><span>What to try:</span></strong></p><ul><li><p><span>Verify your Python installation.</span></p></li><li><p><span>Check that Python 3.11 or newer is available.</span></p></li><li><p><span>Restart your terminal after changing environment variables.</span></p></li></ul><h3><span>uv is not recognised</span></h3><p><strong><span>Possible cause:</span></strong><span> uv is not installed or is unavailable through PATH.</span></p><p><strong><span>What to try:</span></strong></p><ul><li><p><span>Verify the uv installation.</span></p></li><li><p><span>Check your PATH configuration.</span></p></li><li><p><span>Open a new terminal and try again.</span></p></li></ul><h2><span>2. Update Problems</span></h2><h3><span>Update check fails</span></h3><p><span>The update-check command needs network access to check GitHub.</span></p><p><span>Check:</span></p><ul><li><p><span>Your internet connection.</span></p></li><li><p><span>GitHub availability.</span></p></li><li><p><span>Firewall or proxy restrictions.</span></p></li><li><p><span>Whether the latest release information is accessible.</span></p></li></ul><p><span>Remember: </span><code><span>devaid update-check</span></code><span> checks for updates but does not install them.</span></p><h2><span>3. Backup and Restore Problems</span></h2><h3><span>Backup verification fails</span></h3><p><span>Possible reasons include:</span></p><ul><li><p><span>The archive has been modified.</span></p></li><li><p><span>The archive is incomplete.</span></p></li><li><p><span>Its contents do not match the recorded integrity information.</span></p></li></ul><p><span>Keep an unchanged copy of important backups.</span></p><h3><span>Restore does not work</span></h3><p><span>Before trying again:</span></p><ol start="1"><li><p><span>Check that the backup archive exists.</span></p></li><li><p><span>Verify the archive.</span></p></li><li><p><span>Review the error message.</span></p></li><li><p><span>Make sure the destination is accessible.</span></p></li></ol><p><span>Do not overwrite important project data without checking the destination first.</span></p><h2><span>4. Project Snapshot Problems</span></h2><h3><span>Snapshot comparison produces unexpected results</span></h3><p><span>Check that:</span></p><ul><li><p><span>Both snapshots are available.</span></p></li><li><p><span>They were created successfully.</span></p></li><li><p><span>You are comparing the intended project states.</span></p></li><li><p><span>The project has not changed unexpectedly between snapshots.</span></p></li></ul><p><span>Snapshots are useful for understanding changes, but their output should still be reviewed.</span></p><h2><span>5. Diagnostic Checks</span></h2><p><span>Use the available DevAid diagnostic commands to investigate problems.</span></p><p><span>For example:</span></p><pre><code><span>devaid version
devaid doctor
devaid health
devaid report</span></code></pre><p><span>These commands can help identify installation, environment, and project-health problems.</span></p><p><span>Use </span><code><span>devaid --help</span></code><span> to check available commands and options for your installed version.</span></p><h2><span>6. Windows-Specific Checks</span></h2><p><span>If you are using Windows:</span></p><ul><li><p><span>Try opening a fresh PowerShell session.</span></p></li><li><p><span>Verify Python and uv availability.</span></p></li><li><p><span>Check file and folder permissions.</span></p></li><li><p><span>Confirm that the project directory is accessible.</span></p></li><li><p><span>Review antivirus or security software alerts before changing security settings.</span></p></li></ul><p><span>Avoid disabling security protections just to make a command work.</span></p><h2><span>7. Reporting an Unresolved Problem</span></h2><p><span>If the problem continues, open a GitHub issue.</span></p><p><span>Include:</span></p>
Information | Example
-- | --
DevAid version | v0.2.0
Operating system | Windows 11
Command | devaid doctor
Expected result | Diagnostic completes
Actual result | Error message appears
Reproduction steps | Steps to reproduce the problem

<p><span>Include relevant logs, but remove passwords, API keys, tokens, and private information.</span></p><p><strong><span>Report an issue:</span></strong><br><a href="https://github.com/11kzpk-1906/DevAid/issues"><span>https://github.com/11kzpk-1906/DevAid/issues</span></a></p><h2><span>8. Related Documentation</span></h2><ul><li><p><a href="https://chatgpt.com/c/Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="https://chatgpt.com/c/Installation-and-Updates"><span>Installation and Updates</span></a></p></li><li><p><a href="https://chatgpt.com/c/Commands-Reference"><span>Commands Reference</span></a></p></li><li><p><a href="https://chatgpt.com/c/Backup-and-Restore"><span>Backup and Restore</span></a></p></li><li><p><a href="https://chatgpt.com/c/Project-Snapshots"><span>Project Snapshots</span></a></p></li><li><p><a href="https://chatgpt.com/c/FAQ"><span>FAQ</span></a></p></li><li><p><a href="https://chatgpt.com/c/Support-and-Community"><span>Support and Community</span></a></p></li></ul><div><hr></div><h2><span>💜 Still Having Trouble?</span></h2><p><span>Every useful bug report helps make DevAid more reliable.</span></p><p><strong><span>DevAid — Diagnose clearly. Develop confidently.</span></strong></p></body></html><!--EndFragment-->
</body>
</html># 🛠️ Troubleshooting

This page helps you identify and resolve common problems when using DevAid.

Before reporting an issue, try the checks below.

## 1. Installation Problems

### `devaid` is not recognised

**Possible cause:** DevAid is not installed correctly or its executable directory is missing from PATH.

**What to try:**
- Verify that the installation completed successfully.
- Check your PATH configuration.
- If using the project environment, try:

```powershell
uv run devaid version
```

### Python is not recognised

**Possible cause:** Python is missing or unavailable through PATH.

**What to try:**
- Verify your Python installation.
- Check that Python 3.11 or newer is available.
- Restart your terminal after changing environment variables.

### uv is not recognised

**Possible cause:** uv is not installed or is unavailable through PATH.

**What to try:**
- Verify the uv installation.
- Check your PATH configuration.
- Open a new terminal and try again.

## 2. Update Problems

### Update check fails

The update-check command needs network access to check GitHub.

Check:

- Your internet connection.
- GitHub availability.
- Firewall or proxy restrictions.
- Whether the latest release information is accessible.

Remember: `devaid update-check` checks for updates but does not install them.

## 3. Backup and Restore Problems

### Backup verification fails

Possible reasons include:

- The archive has been modified.
- The archive is incomplete.
- Its contents do not match the recorded integrity information.

Keep an unchanged copy of important backups.

### Restore does not work

Before trying again:

1. Check that the backup archive exists.
2. Verify the archive.
3. Review the error message.
4. Make sure the destination is accessible.

Do not overwrite important project data without checking the destination first.

## 4. Project Snapshot Problems

### Snapshot comparison produces unexpected results

Check that:

- Both snapshots are available.
- They were created successfully.
- You are comparing the intended project states.
- The project has not changed unexpectedly between snapshots.

Snapshots are useful for understanding changes, but their output should still be reviewed.

## 5. Diagnostic Checks

Use the available DevAid diagnostic commands to investigate problems.

For example:

```powershell
devaid version
devaid doctor
devaid health
devaid report
```

These commands can help identify installation, environment, and project-health problems.

Use `devaid --help` to check available commands and options for your installed version.

## 6. Windows-Specific Checks

If you are using Windows:

- Try opening a fresh PowerShell session.
- Verify Python and uv availability.
- Check file and folder permissions.
- Confirm that the project directory is accessible.
- Review antivirus or security software alerts before changing security settings.

Avoid disabling security protections just to make a command work.

## 7. Reporting an Unresolved Problem

If the problem continues, open a GitHub issue.

Include:

| Information | Example |
|---|---|
| DevAid version | v0.2.0 |
| Operating system | Windows 11 |
| Command | `devaid doctor` |
| Expected result | Diagnostic completes |
| Actual result | Error message appears |
| Reproduction steps | Steps to reproduce the problem |

Include relevant logs, but remove passwords, API keys, tokens, and private information.

**Report an issue:**  
https://github.com/11kzpk-1906/DevAid/issues

## 8. Related Documentation

- [[Getting Started](https://chatgpt.com/c/Getting-Started)](Getting-Started)
- [[Installation and Updates](https://chatgpt.com/c/Installation-and-Updates)](Installation-and-Updates)
- [[Commands Reference](https://chatgpt.com/c/Commands-Reference)](Commands-Reference)
- [[Backup and Restore](https://chatgpt.com/c/Backup-and-Restore)](Backup-and-Restore)
- [[Project Snapshots](https://chatgpt.com/c/Project-Snapshots)](Project-Snapshots)
- [[FAQ](https://chatgpt.com/c/FAQ)](FAQ)
- [[Support and Community](https://chatgpt.com/c/Support-and-Community)](Support-and-Community)

---

## 💜 Still Having Trouble?

Every useful bug report helps make DevAid more reliable.

**DevAid — Diagnose clearly. Develop confidently.**